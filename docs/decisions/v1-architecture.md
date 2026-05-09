# videoDB-poc v1 — Locked Architecture
_Output of grill-me interview on 2026-05-09. This is the source of truth for v1; revisions go through ADRs._

## Project framing

**One-line pitch**: An AI-native video database with multimodal indexing and agentic retrieval, designed as a senior-engineer (SDE2/SDE3) portfolio piece for AI-infra / platform-team hiring panels.

**Audience**: AI infra / platform team (Anthropic, OpenAI, AWS Bedrock, Vertex, Databricks, Snowflake AI). The bar is distributed systems, multi-tenant pipelines, observability, cost engineering, and SLOs. ML quality must be defensible but does not need to be novel.

**Differentiation vs videodb.io**: The dossier (`docs/research/videodb-dossier.md`) identified 6 gaps. We attack 3 directly:
- **A. Diarization as first-class index** — speaker_id propagates through every transcript shot; speaker filtering at retrieval.
- **B. True multimodal embedding (frame-level)** — SigLIP 2 dual-encoder retrieval over frame embeddings replaces VLM-caption text-on-text similarity (videodb's gap). Captions generated **lazily** at query time on top-k retrieved frames.
- **D. Cross-video temporal graph** — pgvector graph edges across videos enable "how did topic X evolve" queries that videodb cannot answer.

Eager-captioning ~1 keyframe per shot for thumbnails + UI. Headline architectural claim:

> *"videodb's RAG is text-on-text similarity over frozen VLM captions. Mine indexes frames directly via SigLIP, generates captions lazily and query-aware via Gemini Flash on the top-k retrieved frames only, propagates speaker identity as a first-class index dimension, and supports cross-video graph traversal — none of which their architecture allows."*

## Decision log

The 16 locked decisions (with Context / Decision / Alternatives / Consequences for each) live in [`/design-decisions.md`](../../design-decisions.md). That doc is the single source of truth for *what* was picked and *why*. This doc is the system spec — *how* the picks fit together.

The component defaults table (ASR, diarization, frame embedder, reranker, agent LLM, storage, CDN, deps, testing) also lives in `design-decisions.md` under DD-016.

## Multi-modal index architecture (the headline)

Three parallel indexes per video, all in pgvector:

```
videos
  ├── shots_speech     (text embedding of transcript chunk; speaker_id; start, end; tenant_id)
  ├── shots_visual     (SigLIP-2 frame embedding; start, end; keyframe_caption nullable; tenant_id)
  └── shots_speaker    (speaker_id, embedding of voice fingerprint; appearances over time)

cross_video_edges      (src_shot_id, dst_shot_id, edge_type, score, tenant_id)
  edge_types: semantic_sim, topic_continuation, speaker_recurrence
```

### Query path (5-stage agent pipeline)

1. **Plan** — RouterLLM call: query → structured plan `{modalities, speaker_filter, cross_video_depth, output_shape}`
2. **Retrieve** (parallel inside RetrievalAgent + GraphAgent):
   - `visual_search` (SigLIP text-encode query → cosine sim against shots_visual)
   - `speech_search` (text-embed query → cosine sim against shots_speech, filtered by speaker_id if requested)
   - `graph_traverse` (recursive CTE from seed shots, depth ≤ 2)
3. **Rerank** — bge-reranker-v2-m3 cross-encoder over union of top-K from each modality
4. **Lazy describe** — Gemini Flash on top-N visual hits; query-aware frame descriptions
5. **Synthesize** — SynthesisAgent: query + reranked items + descriptions + transcript snippets → answer + clip references with start/end timestamps

Each stage emits OTel spans; per-stage P50/P99 in Grafana.

## Service topology

```
┌─────────────────────────────────────────────────────────────────┐
│ Go API Gateway   (auth, JWT, routing, rate limit, OTel ingress) │
└──────────┬──────────────────────────────┬───────────────────────┘
           │ gRPC                          │ HTTP
┌──────────▼─────────────┐    ┌────────────▼──────────┐
│ Python Ingestion API   │    │ Python Query API      │
│   POST /videos          │    │   POST /search       │
│   POST /collections     │    │   POST /agent/query  │
└──────────┬─────────────┘    └────────────┬──────────┘
           │ enqueue                       │
           │  (pg SKIP LOCKED)             │ retrieves, calls agents
┌──────────▼─────────────┐    ┌────────────▼──────────┐
│ Python Worker Pool     │    │ Multi-Agent Layer     │
│  (8x replicas)         │    │  RouterLLM            │
│  Stages:               │    │  RetrievalAgent       │
│   probe→transcode→asr  │    │  GraphAgent           │
│   →diarize→frame_embed │    │  SynthesisAgent       │
│   →index_writes        │    │  (ComparisonAgent)    │
│   →graph_edges         │    └───────────────────────┘
└──────────┬─────────────┘
           │
┌──────────▼─────────────┐    ┌───────────────────────┐
│ Postgres + pgvector    │    │ Go Clip Extractor     │
│   videos               │    │   queue (pg)          │
│   shots_speech/visual/ │    │   LRU cache (size N) │
│     speaker            │    │   FFmpeg subprocess   │
│   cross_video_edges    │    │   pool                │
│   ingestion_jobs       │    │   GET /clips/{id}     │
│     (queue + DLQ)      │    └───────────────────────┘
└──────────┬─────────────┘
           │
┌──────────▼─────────────────────────────────────────────────┐
│ Cloudflare R2  (raw videos, transcoded MP4s, clip cache)  │
│ Cloudflare CDN (clip serving)                             │
└────────────────────────────────────────────────────────────┘

[ Prometheus + Grafana + Jaeger sidecar to all services ]
```

## Out-of-scope (v1)

See `design-decisions.md` § "Out-of-scope reminder (v1)" for the full list. The two most-likely v2 additions because they fit this same topology cleanly: **RTSP/live-stream ingestion** as a peer to the file ingestion API (same stage workflow, same indexes, same agents) and **HLS manifest stitching** as an alternative to the FFmpeg-cut clip extractor.

## Eval methodology (synthetic + judge + load)

1. **Synthetic query generation**: prompt Gemini Flash with transcript+caption pairs to produce queries grounded in real content. Generate ~500 queries across 4 query classes:
   - factual ("who said X about Y")
   - speaker-conditioned ("when does Speaker B discuss X")
   - visual ("show clips with whiteboard math")
   - cross-video ("how did sentiment about X change across episodes")
2. **LLM-judge grading**: each query+retrieved-shot pair graded by Claude Sonnet (different model than generator to reduce bias) on relevance and answer correctness. Score = mean of grades.
3. **Calibration upgrade**: hand-grade 30 random pairs; compute Cohen's kappa or simple agreement % vs LLM judge. Defends "is your judge calibrated?"
4. **Load test (k6 or Locust)**: ramp profile 0 → 1000 QPS over 5 min, hold 1000 QPS for 10 min, ramp down. Measure P50/P99 retrieval, P50/P99 e2e agent, error rate, queue depth, GC pauses.
5. **Cost tracking**: per-ingestion-job cost (LLM tokens, R2 storage, R2 PUT/GET, compute time) logged to a `cost_events` table for $/hr-of-video metric.

## Headline metrics for README + interview

- **Multimodal retrieval recall@10** (synthetic + judged): target ≥ 0.80 with reranker; ≥ 0.65 without
- **End-to-end P99 agent answer latency**: target < 2.0s
- **P99 retrieval latency** (single index): target < 250ms at corpus size 200hr
- **Sustained QPS** in load test: target ≥ 500
- **Ingestion throughput**: target 1 hour of video / 30 min wall clock with 8 workers
- **Clip cache hit rate** (after warm-up): target ≥ 70%
- **Cost per indexed hour**: target < $0.05 at default config

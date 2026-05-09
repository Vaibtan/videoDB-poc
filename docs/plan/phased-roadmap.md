# videoDB-poc — 14-Week Phased Roadmap
_Output of grill-me interview on 2026-05-09. Tracks the locked architecture (`docs/decisions/v1-architecture.md`)._

## Operating principle

**Vertical slice first, then thicken.** Get a single video end-to-end (ingest → all 3 indexes → agent query → playable clip) by week 4. Everything after is widening throughput, hardening ops, and adding eval. This protects against late-stage panic and lets you demo *something* at any stopping point.

## Weekly milestones

| Wk | Goal | Acceptance criteria |
|----|------|---------------------|
| **1** | Skeleton + spine | Postgres + pgvector up via compose; tenant-aware schema migrated; FastAPI ingestion API with `POST /videos` accepting URL + returning `video_id`; raw download to R2 working; OTel + Prom + Grafana wired with one trivial metric visible. |
| **2** | Stage workflow + ASR | Stage table + worker loop with `SKIP LOCKED`; idempotency keys; retry+backoff; DLQ. Stages `probe → transcode → asr` working end-to-end on one video. faster-whisper large-v3 INT8 transcribes; word-level timestamps in Postgres. |
| **3** | Diarization (anchor A) + speech index | pyannote 3.x integrated; `speaker_id` column populated; transcript chunks chunked by sentence boundary; embedded with `text-embedding-3-small` (or open alternative); written to `shots_speech` with HNSW index. Search endpoint returns shots filtered by speaker_id. |
| **4** | Frame embedding (anchor B) + dual-encoder retrieval | SigLIP 2 ONNX-quantized inference path on CPU; frame extraction at 0.5 fps; embeddings written to `shots_visual` with HNSW index; query API `text → SigLIP text-encode → cosine sim against shots_visual` returning top-K. **First end-to-end vertical slice complete.** Demo recording. |
| **5** | Eager keyframe captioning + reranker | One keyframe per shot captioned via Gemini Flash; stored as `keyframe_caption`. bge-reranker-v2-m3 ONNX inference path; reranks union of top-K from speech + visual. Recall@10 measurable. |
| **6** | Cross-video graph (anchor D) | Edge generation job: for each shot, top-K nearest neighbors across other videos via pgvector; write to `cross_video_edges` table. Recursive CTE traversal API: `POST /graph/traverse` with seed shot, depth ≤ 2. |
| **7** | Multi-agent layer | RouterLLM (Gemini Flash) producing structured plan; RetrievalAgent + GraphAgent wired to existing endpoints; SynthesisAgent calling Gemini for lazy frame description + answer composition. End-to-end agent query API: `POST /agent/query`. OTel spans per stage. |
| **8** | Go API gateway + clip extractor | Go gateway in front of FastAPI services; JWT validation (stub for v1, real for v2); rate limit; OTel ingress. Go clip extractor service with pg-backed queue + LRU cache + FFmpeg subprocess pool. Endpoint `GET /clips/{shot_id}` returning signed R2 URL. |
| **9** | Eval harness | Synthetic query generator producing 500 queries across 4 classes. LLM-judge (Claude Sonnet) grading. 30 hand-graded pairs for kappa calibration. Eval runner CLI: `videodb-eval --suite synthetic --output report.html`. |
| **10** | Load testing + tuning | k6 or Locust load profile 0→1000 QPS. Measure P50/P99/P999 per stage. Identify bottlenecks (likely reranker on CPU; pgvector HNSW recall vs latency). Add caching where appropriate. SLO doc finalized. |
| **11** | Prod posture | k8s manifests for all services; Helm-style overlays for dev/prod. Prometheus alertmanager rules. Per-alert runbooks in `docs/runbooks/`. GitHub Actions CI: build, lint, type check, integration test against testcontainers Postgres, image push to GHCR. |
| **12** | Demo UI + live deploy | Minimal Streamlit or Next.js app: video upload, query box, results with playable clips. Deploy to small VM (DO droplet $6/mo or fly.io free tier). Smoke-test the deployed system. |
| **13** | README + arch doc + decisions doc + blog post | Polished README with arch diagram (mermaid + svg). `docs/decisions/` ADR-style. Architecture blog post: "How I built a multimodal video DB on Postgres" — 3000-5000 words with diagrams + measurements. |
| **14** | Polish + buffer | Bug fixes, dashboard polish, query result UX, response time tuning, documentation gaps. **No new features in week 14.** |

## Definition of done per anchor

### A — Diarization
- ✅ pyannote 3.x integrated in stage workflow
- ✅ `speaker_id` UUID per detected speaker per video, persisted in `shots_speech`
- ✅ Search API supports `?speaker_id=X` filter
- ✅ Eval class "speaker-conditioned" passes recall@10 ≥ 0.75
- ✅ Speaker timeline returned with each video metadata

### B — Frame embeddings
- ✅ SigLIP 2 ONNX path running on CPU at ≥ 5 frames/sec/worker
- ✅ Dual-encoder retrieval: text query → SigLIP text encoder → cosine vs frame embeddings
- ✅ A/B comparison with caption-based retrieval: visual recall@10 ≥ 0.65 absolute, ≥ 0.10 absolute over caption baseline on the visual eval class
- ✅ Lazy captioning at query time on top-10 hits via Gemini Flash, integrated into agent context

### D — Cross-video graph
- ✅ `cross_video_edges` populated nightly (or on-demand for portfolio)
- ✅ Recursive CTE traversal API: depth ≤ 2, latency < 100ms at 200hr corpus
- ✅ Eval class "cross-video" passes recall@10 ≥ 0.55
- ✅ One demo query that visibly traverses across episodes/talks

## Risk register

| Risk | Mitigation |
|---|---|
| CPU-only ingestion is too slow at 200-500hr corpus | Buffer: at week 6, if backlog > 50hr, evaluate Modal $30 free credit for batch GPU ingestion |
| pgvector HNSW recall degrades past 5M vectors | Mitigation: shard by tenant_id at the table level; document; if pushed, swap to Qdrant in week 11 |
| Reranker bge-v2-m3 on CPU adds >100ms to query path | Mitigation: rerank only when retrieval scores are close (margin gate); skip when top result has score > threshold |
| Multi-agent layer becomes spaghetti | Mitigation: hard contract per agent (typed input/output Pydantic models); RouterLLM output is JSON-schema-validated |
| Go gateway adds 1 wk of plumbing not 0.5 | Mitigation: skip gRPC, use HTTP+JSON for v1; Go gateway is just auth + reverse proxy + OTel propagation |
| Architecture blog post takes 3 days, not 1.5 | Mitigation: draft outline in week 4; write incrementally as features ship; final pass in week 13 |
| Eval kappa < 0.5 (weak judge correlation) | Mitigation: prompt-tune the judge; add chain-of-thought; if still weak, run a second judge and report range |
| Live demo VM goes down during interviews | Mitigation: video-record a fallback walkthrough in week 12 |

## Decision triggers (ADR follow-ups)

These should each become an ADR if hit:

- If pgvector HNSW recall < 0.85 at full corpus → ADR-002 swap to Qdrant
- If ingestion backlog > 50hr → ADR-003 GPU acceleration via Modal
- If multi-agent latency > 3s P99 → ADR-004 collapse to single-LLM with tool-calling
- If clip cache hit rate < 50% → ADR-005 add a pre-warm pass on common shots
- If reranker dominates query latency → ADR-006 Marengo API or skip reranker on high-confidence results

## What we explicitly are NOT doing in v1

(Per locked decision #15 and out-of-scope section)

- RTSP / live-stream ingestion
- HLS manifest stitching for clips (FFmpeg cut + cache instead)
- Generative pipeline (TTS, voice cloning, video generation)
- Browser-side capture
- Tenant onboarding UI / billing
- Cross-tenant search
- Fine-tuning any model
- Custom embedding head training

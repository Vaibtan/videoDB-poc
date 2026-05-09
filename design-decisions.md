# videoDB-poc — Design Decisions

**Status**: v1 design locked — output of grill-me interview session.
**Owner**: Vaibhav (vaibhav21296@iiitd.ac.in)

This document is the canonical record of *what we decided and why*. Each decision is ADR-lite: context, decision, alternatives, consequences. For *how the picks fit together* (schema, service topology, query path, headline metrics), see [`docs/decisions/v1-architecture.md`](docs/decisions/v1-architecture.md).

**Sibling docs**:
- `docs/research/videodb-dossier.md` — research dossier on videodb.io (the system we're improving on)
- `docs/decisions/v1-architecture.md` — system spec (schema, topology, query path, target numbers)
- `docs/plan/phased-roadmap.md` — week-by-week execution plan with acceptance criteria

---

## Summary table

| # | Decision | Choice |
|---|---|---|
| 1 | Target hiring archetype | AI infra / platform team |
| 2 | Time budget | 13–14 weeks at 25–40 hr/wk |
| 3 | Anchor differentiators | A (diarization) + B (frame embeddings) + D (cross-video graph) + eager keyframe captions |
| 4 | Demo + eval corpus | Tech podcasts + conference talks |
| 5 | Eval methodology | LLM-judge over synthetic queries + load test + 30-pair human calibration |
| 6 | Clip playback architecture | On-demand FFmpeg extraction + LRU cache + queue |
| 7 | Language stack | Python (ML services) + Go (API gateway + clip extractor) |
| 8 | Scale target | Mid tier — 200–500hr corpus, 500–1000 QPS, P99 retrieval <250ms |
| 9 | Data layer | pgvector + HNSW on Postgres (single store) |
| 10 | Job orchestrator | Postgres `SKIP LOCKED` + stage workflow; Temporal as documented v2 |
| 11 | Production posture | Mid (compose dev + k8s manifests + Prom/Graf/OTel + SLO + runbooks) + GitHub Actions CI |
| 12 | Multi-tenancy | Single-tenant demo, multi-tenant-ready schema + JWT scaffolding |
| 13 | Agent layer | 4 bounded specialized agents (Director-style mirror, scope-bounded) |
| 14 | OSS release scope | Polished README + arch doc + arch blog post + live deployed demo |
| 15 | Live-stream / RTSP support | OUT for v1; documented as v2 |
| 16 | Component defaults | Whisper / pyannote / SigLIP 2 / bge-reranker / Gemini Flash / R2 + Cloudflare CDN |

---

## DD-001 — Target hiring archetype: AI infra / platform team

**Context**: "Senior" means different things at different teams. The optimal project shape varies by audience.

**Decision**: Optimize for AI infra / platform-team hiring panels (Anthropic, OpenAI, AWS Bedrock, Vertex, Databricks, Snowflake AI). The bar is **distributed systems, multi-tenant ingestion pipelines, observability, cost engineering, scale**. ML quality must be defensible but does not need to be novel.

**Alternatives considered**:
- Applied ML / video understanding (Twelve Labs, DeepMind video) — would require novel ML contribution, paper-grade results.
- Full-stack AI product / agentic — would center on UX polish and shipping speed.
- Video / streaming systems (YouTube, Mux, Cloudflare Stream) — would center on codec/HLS/CDN depth.

**Consequences**: Architecture choices favor systems-engineering visibility. ML model picks are conservative (well-known SOTA), not novel. The project reads as "mini Bedrock for video," not as a research artifact or a consumer product.

---

## DD-002 — Time budget: 13–14 weeks at 25–40 hr/wk

**Context**: Initial budget was 8–12 weeks. Cumulative scope from anchor decisions pushed the realistic estimate to ~13.5 weeks.

**Decision**: Commit to 13–14 weeks at 25–40 hr/wk (~325–560 hours total). Weekly milestone discipline is required to avoid further slippage.

**Alternatives considered**:
- Hold the 8–12 week ceiling by demoting an anchor (D) or trimming the multi-agent layer.
- Open-ended evenings/weekends (16–26 weeks) — rejected due to scope drift risk.

**Consequences**: Project must ship by week 14 even if polish is incomplete. A vertical end-to-end slice is required by week 4 (see roadmap). No new features after week 13.

---

## DD-003 — Anchor differentiators: A + B + D + eager keyframe captions

**Context**: The dossier identified 6 gaps in videodb.io. We pick which to attack as load-bearing technical claims.

**Decision**: Three anchors:
- **A — Diarization as first-class index**: WhisperX + pyannote → speaker_id propagated through every transcript shot; speaker filtering at retrieval.
- **B — True multimodal embedding (frame-level)**: SigLIP 2 dual-encoder retrieval over frame embeddings replaces VLM-caption text-on-text similarity (videodb's gap).
- **D — Cross-video temporal graph**: pgvector graph edges across videos enable cross-video traversal queries.

Plus eager-captioning ~1 keyframe per shot via Gemini Flash for thumbnails and UI metadata. Lazy captioning at query time on top-k retrieved frames is the headline pitch.

**Alternatives considered**:
- A + D only (B as stretch): rejected after the user revealed Google AI credits — Gemini Flash makes captioning effectively free, and the realization that B is *inference-only on a pre-trained model* (not training) eliminated the cost objection. CPU-only inference with SigLIP 2 ONNX is feasible.
- A + D with full eager VLM captioning: rejected because lazy captioning at query time is architecturally cleaner and query-aware.
- A + B (no graph): would lose the novel cross-video angle that videodb cannot match.
- All 6 gaps: budget-infeasible.

**Consequences**: Three parallel index types (`shots_speech`, `shots_visual`, `shots_speaker`) plus a `cross_video_edges` graph. The agent layer must reason across all three. Eval suite must cover all three modalities.

---

## DD-004 — Demo + eval corpus: Tech podcasts + conference talks

**Context**: A specific corpus is needed to label evals, pick model variants, and tell a concrete demo story. Generic "any video" has no edges.

**Decision**: Tech podcasts and conference talks — Lex Fridman, Latent Space, Dwarkesh, NeurIPS/ICLR/CVPR talks, YC AI demo days, Stanford CS336, MIT 6.S191.

**Alternatives considered**:
- Lectures only (MIT OCW / Stanford CS) — weaker on diarization (often single-speaker).
- Earnings calls — strong on diarization + cross-video, weak on visual.
- Sports highlights — diarization wasted, no narrative thread.
- News broadcasts — licensing concerns.
- Generic / decide later — risk of designing eval harness without a corpus.

**Consequences**: The system itself stays generic; this is just what we eval and demo against. Multi-speaker English content with rich visuals (slides, demos, faces) — fits all three anchors. Free, public, no licensing issues. Demo queries resonate with AI-infra interviewers ("when does Karpathy first explain attention across all his appearances").

---

## DD-005 — Eval methodology: LLM-judge synthetic queries + load test + judge calibration

**Context**: The dossier flagged "no published evals" as videodb's biggest credibility gap. An eval harness is non-negotiable for the AI-infra senior bar.

**Decision**:
1. **Synthetic query generator**: Gemini Flash generates ~500 queries grounded in transcripts and captions, across 4 query classes (factual, speaker-conditioned, visual, cross-video).
2. **LLM-judge grading**: each query+retrieved-shot pair graded by Claude Sonnet (different model than generator to reduce bias) on relevance and correctness.
3. **Calibration upgrade**: hand-grade 30 random pairs; compute Cohen's kappa or simple agreement % vs LLM judge. Defends "is your judge calibrated?"
4. **Load test**: k6 or Locust ramp 0→1000 QPS over 5 min, hold for 10 min. Measure P50/P99 retrieval, P50/P99 e2e agent, error rate, queue depth.
5. **Cost tracking**: per-ingestion-job cost (LLM tokens, R2 storage, R2 ops, compute time) → `cost_events` table for $/hr-of-video metric.

**Alternatives considered**:
- Hybrid: Video-MME public benchmark slice + custom labeled set + load test (would have been my recommendation) — user picked the lighter LLM-judge path.
- Custom labeled set (no public benchmark) — loses literature comparability.
- Load test only, qualitative ML judgment — too weak for senior bar.

**Consequences**: Without public benchmark, "did you compare against published numbers" is a likely interview probe. Mitigation: the kappa calibration step gives a defensible answer to "how do you know your judge is calibrated." The synthetic query generator itself becomes a pipeline artifact worth describing.

---

## DD-006 — Clip playback: On-demand FFmpeg extraction + LRU cache + queue

**Context**: When a query returns `Shot(start=345.2, end=412.7)`, we need to serve a playable clip. Build vs buy decision.

**Decision**: On-demand FFmpeg extraction service. First hit triggers FFmpeg cut → MP4 to R2; subsequent hits served from LRU cache. Job queue for concurrency control. Implemented in **Go** for natural fit with goroutine-based concurrency model. Operational metrics: cache hit rate, P99 cold-start extraction latency, queue depth.

**Alternatives considered**:
- Full HLS manifest stitching (videodb-style) — ~3 weeks; eats anchor time.
- MP4 byte-range from pre-transcoded source — 3 days but too cheap for senior signal.
- Buy: Mux / Cloudflare Stream — vendor lock-in, no infra signal.
- Hybrid HLS + MP4 fallback — ~1.5 weeks, mid-risk.

**Consequences**: Real systems story with measurable ops metrics. The cache hit rate and cold-start latency become headline numbers. Doesn't demonstrate HLS expertise — documented as v2.

---

## DD-007 — Language stack: Python (ML) + Go (API gateway + clip extractor)

**Context**: Polyglot signal vs scope cost. AI infra audience expects right-tool-per-service judgment.

**Decision**: Python (FastAPI) for ingestion API, ML workers, agent layer. Go for the API gateway (auth + JWT + routing + rate limit + OTel ingress) and clip extractor service. Internal communication via HTTP+JSON for v1 (gRPC documented as v2).

**Alternatives considered**:
- Pure Python — fastest to ship, ML-flavored, weaker systems signal.
- Python + Go (clip only, no gateway) — recommended originally; user picked the more ambitious option.
- Python + Rust hot paths — best signal, ~1.5 wk extra, busts budget.

**Consequences**: ~1 week extra over pure Python. Strong polyglot story. The clip extractor is a clean Go fit (concurrent connections, LRU, FFmpeg subprocess pool); the gateway is mostly a thin auth + reverse-proxy layer. Cumulative scope is right at the budget edge.

---

## DD-008 — Scale target: Mid tier (200–500hr corpus, 500–1000 QPS, P99 retrieval <250ms)

**Context**: The headline scale claim drives infra sizing decisions (sharding? autoscaling? job orchestrator?).

**Decision**: Mid tier:
- Corpus: 200–500 hours of video
- Sustained QPS in load test: 500–1000
- P99 retrieval latency: <250ms
- P99 end-to-end agent answer: <2s
- Ingestion throughput: 1 hour of video / 15 min wall clock with 8 workers

**Alternatives considered**:
- Lean (50–100hr, 50–200 QPS) — reads as prototype.
- Heavy (1000+hr, 2000–5000 QPS) — needs paid ASR + sharded vector DB; busts budget.
- Defer to data — adds directionless feeling.

**Consequences**: This sizing fits comfortably in pgvector single-node HNSW (~5–10M vectors). Implies real orchestrator (Postgres queue with stage workflow), k8s manifests, autoscaling worker pool. Numbers feel real without requiring expensive demo infra.

---

## DD-009 — Data layer: pgvector + HNSW (Postgres only)

**Context**: Anchor D (cross-video graph) loves SQL recursive CTE. If vectors and graph live in different stores, D becomes painful (two-phase commit, denormalized edges).

**Decision**: Single Postgres cluster with pgvector + HNSW for vectors, native SQL for graph edges, recursive CTE for traversal. Tenant_id on every row. HNSW index per modality.

**Alternatives considered**:
- Qdrant (vectors) + Postgres (graph + metadata) — better raw vector perf but two-store consistency tax (~3 days of sync logic).
- Weaviate — built-in hybrid BM25+vector is nice; graph anchor still painful.
- Milvus — overkill at Mid tier; reads as undisciplined sizing.
- pgvector now, plan Qdrant migration if strained — defensible "iterate-with-data" story but doesn't demonstrate Qdrant knowledge.

**Consequences**: One database to operate. Transactional writes of vector + graph edge + metadata in a single txn. Postgres skills are universal for AI-infra interviews. Risk: if HNSW recall degrades past ~5–10M vectors, ADR-002 triggers a Qdrant migration (documented in roadmap risk register).

---

## DD-010 — Job orchestrator: Postgres `SKIP LOCKED` + stage workflow (Temporal as documented v2)

**Context**: Mid tier needs durable retries, idempotency, DLQ, observable queue depth. Postgres is already in the stack; adding Redis or Temporal is ops-tax.

**Decision**: Custom stage-based workflow on Postgres with `SELECT ... FOR UPDATE SKIP LOCKED`. Stages: `probe → transcode → asr → diarize → frame_embed → index_writes → graph_edges`. Each stage is a row in a stages table. Idempotency key = `(video_id, stage_name)`. Retry table with exponential backoff. DLQ table for terminal failures. README explicitly calls out "considered Temporal, would migrate when X" with concrete triggers.

**Alternatives considered**:
- Temporal — industry gold standard, ~1 wk learning curve + adds cluster.
- arq + Redis — pythonic and simple, adds Redis service, less differentiated.
- Celery + Redis — legacy feel, prompts "why not arq/RQ/Temporal?"
- dramatiq + Postgres broker — decent, less control over stage workflow.

**Consequences**: No extra infra. One SQL query reveals queue depth, oldest pending, retry distribution. Worker scaling: N workers each running `SELECT ... FOR UPDATE SKIP LOCKED LIMIT 1`. Strong interview story: "stage workflow on Postgres SKIP LOCKED for cohesion with the rest of the data plane; Temporal documented as the migration trigger when cross-service workflows expand."

---

## DD-011 — Production posture: Mid + GitHub Actions CI

**Context**: Production posture is what visibly differentiates AI-infra portfolios from "weekend projects."

**Decision**: Mid-tier prod posture:
- docker-compose for dev, with all services and seed data
- k8s manifests committed (Deployment + Service + ConfigMap + Secret)
- Prometheus client libs in Python and Go; Prometheus scraper running
- Grafana dashboards as JSON committed in repo
- OpenTelemetry SDK in all services; Jaeger or Tempo for traces
- SLO doc (`docs/slos.md`) stating SLI/SLO/error-budget for retrieval P99 and ingestion success rate
- Per-alert runbooks (`docs/runbooks/`)
- Prometheus alertmanager rules committed
- Optionally runs on local kind/k3d for demo
- GitHub Actions CI: build, lint (ruff + golangci-lint), type check (mypy), integration test against testcontainers Postgres, image push to GHCR

**Alternatives considered**:
- Lean (compose + logs + README) — reads as toy.
- Heavy (actually deployed managed cluster + HPA + chaos script) — ~2–3 weeks, busts budget.
- Mid without CI — leaves "is this professionally maintained" gap open.

**Consequences**: ~1.5 weeks of dedicated ops work in week 11; CI rigging in week 13. Every pattern an interviewer expects to see, in writing, committed. The SLO doc is the under-appreciated artifact.

---

## DD-012 — Multi-tenancy: Single-tenant demo, multi-tenant-ready schema + JWT scaffolding

**Context**: Retrofitting tenant isolation is painful; building a full multi-tenant SaaS busts the portfolio budget.

**Decision**: `tenant_id` column on every row. Postgres RLS (Row Level Security) policies written in migration files but disabled by default (toggle via flag). JWT validation stub in the Go gateway, structurally complete but configured to accept a single demo tenant. README explains: *"the data plane is multi-tenant from day one — RLS in migrations, JWT in gateway — but I haven't built tenant onboarding because v1 is a single-tenant demo. Flipping the switch is a config change."*

**Alternatives considered**:
- Full multi-tenant with auth + onboarding UI — ~1 week, busts budget.
- Single-tenant + collections-as-namespaces (videodb-style) — doesn't show tenancy thinking.
- Single-tenant only — reads as "didn't think about isolation."

**Consequences**: ~2 days of upfront discipline cost. Strong senior-bar answer to "how would you scale this to N customers?"

---

## DD-013 — Agent layer: 4 bounded specialized agents (Director-style mirror)

**Context**: The original ask included "agentic search and retrieval." Architecture options ranged from single-LLM-with-tool-calls to videodb's 25-agent Director pattern.

**Decision**: Multi-agent (Director-style mirror), scope-bounded to **4 specialized agents** mapped 1:1 to anchors:
- **RouterLLM** (Gemini Flash): query → structured plan `{modalities, speaker_filter, cross_video_depth, output_shape}`
- **RetrievalAgent**: visual search (anchor B) + speech search (anchor A) + speaker filter
- **GraphAgent**: cross-video traversal (anchor D), seeded by retrieval results
- **SynthesisAgent**: lazy frame description via Gemini + answer composition + clip references
- *(optional)* **ComparisonAgent**: multi-video diff queries

5-stage pipeline: `plan → retrieve → rerank → describe → synthesize`. Each stage emits OTel spans, has typed Pydantic input/output contracts, and is unit-testable in isolation.

**Alternatives considered**:
- Hand-rolled 5-stage state machine without agent abstraction — recommended originally; user picked the more ambitious multi-agent path.
- LangGraph state graph — adds dep + ~2 days learning curve; auto-generates graph diagrams.
- Single LLM with native function-calling — simpler ReAct loop, less observable per stage.
- Full Director mirror with 25 agents — ~1.5+ weeks, busts budget.

**Consequences**: ~7 days of work for the 4-agent layer. Scope-bounded interpretation of multi-agent — *not* 25 agents like Director. Strong interview story (specialized agents per anchor with strict contracts) without becoming spaghetti. Risk: if e2e latency exceeds 3s P99, ADR-004 triggers a collapse to single-LLM tool-calling.

---

## DD-014 — OSS release scope: README + arch doc + arch blog post + live deployed demo

**Context**: The repo has to land well in 90 seconds of skimming. An interviewer scrolls README → arch diagram → maybe demo.

**Decision**:
- **Polished README** with arch diagram (mermaid + svg), demo GIF, getting-started, decisions doc link
- **Architecture blog post** — 3000–5000 words with diagrams + measurements, title like "How I built a multimodal video DB on Postgres"
- **Live deployed demo** on small VM (DO droplet ~$6/mo or fly.io free tier)
- Public GitHub, MIT license

**Alternatives considered**:
- Recorded video walkthrough (originally recommended) — user skipped; flagged as easy to add later.
- Contributor guidelines / issue templates — low ROI for solo portfolio.
- Project landing page — overkill.

**Consequences**: ~3 days of release-prep work in weeks 12–13. Live demo means ongoing maintenance (~$6–20/mo VM cost); video fallback recommended in case demo breaks during interview cycles. Architecture blog post is the highest-ROI outbound artifact — gets shared on HN/Twitter, becomes a talking point.

---

## DD-015 — Live-stream / RTSP support: OUT for v1

**Context**: Real-time video ingestion (RTSP, WebRTC) is a separate ~2-week build with its own infrastructure (low-latency frame pipe, on-the-fly inference, alert webhooks).

**Decision**: Out of scope for v1. Documented as v2 in README under "future work." The architecture is designed to accommodate a streaming ingestor as a peer to the file-ingestion API without redesign — same stage workflow, same indexes, same agent layer.

**Alternatives considered**:
- Include as stretch goal in weeks 13–14 — risk of distraction from polish.
- Build a stub WebRTC capture path — gets ugly fast without full ingestor.

**Consequences**: Loses one videodb feature (RTStream). Gains 2 weeks of budget for the locked anchors. Strong v2 story to hint at in interviews.

---

## DD-016 — Component defaults

**Context**: Specific model and tooling choices to lock for the implementation plan.

**Decision**:

| Component | Choice | Rationale |
|---|---|---|
| ASR | faster-whisper large-v3 INT8 (CPU, CTranslate2) | Free, ~2-3× realtime on CPU |
| Diarization | pyannote.audio 3.x (CPU) | Free, batch-acceptable |
| Frame embedder | SigLIP 2 base/patch16-224, ONNX-quantized | Best CPU-feasible visual-text dual encoder |
| Reranker | BAAI/bge-reranker-v2-m3 (ONNX, CPU) | SOTA cross-encoder, <50ms per (q, doc) on CPU |
| Agent LLM (router/synth) | Gemini 1.5 Flash | Cheap, multimodal, paid via user's Google AI credits |
| Lazy frame captioner | Gemini 1.5 Flash | Same vendor + credit pool |
| Object storage | Cloudflare R2 | Zero egress fees; $0.015/GB stored |
| CDN | Cloudflare in front of R2 | Free tier; zero-egress R2 + Cloudflare cache is cost-optimal |
| Python deps | uv | Current tooling signal (faster than pip/poetry) |
| Go deps | Go modules + golangci-lint | Standard |
| Testing | pytest + testcontainers (Python), std test (Go) | Real DB integration tests |

**Alternatives considered**: AssemblyAI / Deepgram (paid ASR with hosted diarization) — declined in favor of CPU-local; Marengo via Twelve Labs API (best video-native embeddings) — documented as v2 upgrade; Claude Haiku as agent LLM — fallback if Gemini credits exhaust; AWS S3 — declined because R2's zero-egress dominates for video workloads.

**Consequences**: All ingestion is CPU-only. Free GPU options (Modal $30 credit, Colab T4) are acceptable mitigations if a stage genuinely bottlenecks (see roadmap risk register). Total spend across project should be < $30 even excluding the Google AI credit pool.

---

## Constraints captured during interview

- **No GPU-rent budget**. CPU-only ingestion is the rule. Free GPU paths (Colab/Modal credit/Kaggle) are acceptable mitigations.
- **Has Google AI credits**. Gemini Flash is the default LLM; effectively free in practice.
- **Cannot use local NVIDIA GPU**. All ingestion-side compute is CPU-only.
- **Self-described expectation of collaborator**: senior staff AI engineer with experience in AI-native backend infra, distributed multimodal pipelines, full-stack agentic platforms at 1M+ DAU scale.

## Decision triggers (when to revisit)

These get an ADR if hit:

- pgvector HNSW recall < 0.85 at full corpus → DD-009 revisited; Qdrant migration
- Ingestion backlog > 50hr → DD-016 revisited; Modal $30 free credit GPU acceleration
- Multi-agent latency > 3s P99 → DD-013 revisited; collapse to single-LLM tool-calling
- Clip cache hit rate < 50% → DD-006 revisited; pre-warm pass on common shots
- Reranker dominates query latency > 100ms → DD-016 revisited; Marengo API or skip on high-confidence results
- LLM-judge kappa < 0.5 → DD-005 revisited; second judge with range reporting

## Out-of-scope reminder (v1)

RTSP/live-stream, HLS manifest stitching, generative pipeline (TTS/voice cloning/video gen), browser-side capture, tenant onboarding UI, billing, cross-tenant search, fine-tuning any model, custom embedding head training.

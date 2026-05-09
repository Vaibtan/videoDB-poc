# VideoDB Technical Engineering Dossier
_For senior SDE2/SDE3 portfolio project planning. Compiled 2026-05-09._

---

## 1. Product Surface & Core Abstractions

### Primitive Hierarchy

VideoDB's object model has five primary levels:

**Connection** — root client, authenticated via API key. Entry point for all operations including cross-collection search and account-level ops (usage, invoices, YouTube search).

**Collection** — namespace for media assets. Supports batch upload, cross-video search via `collection.search(query, sort_docs_on)`, visibility control (`make_public()`), and real-time stream attachment (`connect_rtstream(url)`). Collections also expose generative primitives: `generate_image()`, `generate_music()`, `generate_sound_effect()`, `generate_voice()`, `generate_video()`, `generate_text()`, `dub_video()` — all delegating to third-party generative APIs.

**Video** — the core asset. Key methods:
```python
video.index_spoken_words()                    # ASR + word-level timestamps
video.index_scenes(extraction_type, prompt)   # VLM captioning index
video.extract_scenes(extraction_type, ...)    # raw frames -> SceneCollection
video.search(query, search_type, index_type)  # -> SearchResult
video.get_transcript(start, end)              # -> Transcript
video.generate_stream(timestamps)             # -> HLS URL with optional clip ranges
video.add_subtitle(style)                     # -> HLS URL with burnt-in captions
```
`search_type` enum: `semantic | keyword | scene`. `index_type`: `IndexType.spoken_word | IndexType.scene`.

**SearchResult / Shot** — the atomic retrieval unit. `Shot(start: float, end: float, text: str)` — start/end seconds, transcript snippet or scene description. Feeds LLM context and clip generation.

**Timeline / Track / Clip / Asset** — the programmable editing layer:
```python
timeline = Timeline(conn)
timeline.add_track(track)
stream_url = timeline.generate_stream()  # HLS of the composed video
```
Asset types: `VideoAsset`, `AudioAsset`, `ImageAsset`, `TextAsset`, `CaptionAsset`. `Clip` wraps an asset with `duration`, `position`, `opacity`, `filter`, `transition`, `offset`.

**RTStream** — real-time camera/RTSP object with live `index_scenes()`, webhook event alerts, `generate_stream(start, end)` for clipping live windows.

**CaptureSession / CaptureClient** — browser-level desktop capture (screen + mic) for episodic memory.

Atomic indexing units: **scene** (visual) or **word/sentence/time segment** (spoken). The `Segmenter` enum (`word | sentence | time`) controls transcript chunking granularity.

### SDK Shape

Python (Apache 2.0, `video-db/videodb-python`, ~94 stars) and Node.js. Python is canonical. All methods return typed domain objects. Exception hierarchy: `VideodbError > AuthenticationError | InvalidRequestError | SearchError`. Config enums: `SceneExtractionType.shot_based | .time_based`, `TranscodeMode.lightning | .economy`, full `SubtitleStyle` (ASS/SSA params).

---

## 2. Indexing Pipelines (the meat)

### Spoken-Word Indexing

`video.index_spoken_words()` triggers ASR.
- Auto-detection for major languages: EN/ES/FR/DE/IT/PT/NL (7 confirmed; docs say "10+").
- Output: word-level timestamped transcripts via `get_transcript()`, `get_transcript_text()`, `translate_transcript()`.
- **ASR backend not disclosed.** Inferred: **Whisper large-v3** or hosted equivalent (AssemblyAI/Deepgram/Gladia), likely with **WhisperX** for forced alignment producing word-level timestamps. The `Segmenter` enum (`word | sentence | time`) suggests post-processing of segment-level Whisper output.
- **Diarization: not present** in the public schema. No `speaker_id` on Shot/Transcript. Multi-speaker content collapses.
- The separate `generate_transcript(language_code)` path (vs `index_spoken_words`) hints at a two-stage architecture: raw ASR -> embedding indexing.

### Scene Indexing

`video.index_scenes(extraction_type, prompt)` runs a VLM over sampled frames, stores natural-language captions as searchable embeddings.

Two extraction strategies:
- `time_based`: fixed-interval sampling (default 10s, configurable frames per interval, position selectable: first/middle/last).
- `shot_based`: automatic shot boundary detection with `threshold` param (default 20). **Algorithm not disclosed.** Inferred: histogram-delta detection (PySceneDetect or FFmpeg `select` filter), not deep-learning based.

**VLM backend not disclosed.** Accepts user prompt alongside frames -> consistent with GPT-4V / Claude 3 Vision / Gemini 1.5 Pro / LLaVA-family. TwelveLabs Pegasus 1.2 is a first-class `model_name` option, suggesting the default falls back to OpenAI/Anthropic.

**Critical architectural point**: After captioning, **the natural-language scene description is text-embedded** for semantic search. This means search is **text-to-text similarity** (query embedding vs caption embedding), NOT direct frame embedding similarity. Retrieval quality is bounded by caption quality, not by an embedding model's visual nuance.

**Caption embedding model**: not disclosed. Inferred: `text-embedding-3-large` or equivalent.

**Multimodal fusion**: parallel indexes, not early-fusion. `search_type` routes to one index or the other. No single cross-modal embedding. **True multimodal fusion is not exposed.** Material gap.

**OCR**: no public OCR `IndexType`. On-screen text only captured if VLM prompt asks for it.

**Latency**: not publicly documented. Blog claims "real-time" indexing for streams and sub-second query latency. File ingestion is roughly proportional to duration (transcode + ASR + VLM captioning per shot).

---

## 3. Storage & Retrieval Architecture

### Vector Store

**Not disclosed.** Inferred: managed vector DB with HNSW. Most likely Qdrant (Python-native, payload filtering) or Weaviate, or pgvector+HNSW on Postgres for the simpler metadata schema. Proprietary in-house ANN unlikely for a startup.

**Metadata per vector** (inferred): `video_id, collection_id, start_time, end_time, index_type, text, scene_index_id`.

### Time-Coded Result Return

```python
merged = merge_intervals([(s.start, s.end) for s in shots])
stream_url = video.generate_stream(merged)
```
Implies **server-side virtual HLS manifest generation**. Source video segmented into HLS chunks during ingestion (`TranscodeMode.lightning`); manifest stitches selected segments. Consistent with sub-200ms latency claim.

### Programmable Streams / Timeline Generation

`Timeline.generate_stream()` -> HLS URL of composed clip sequence with overlays. Inferred mechanism: **manifest stitching for video-only composition; FFmpeg-based composite (drawtext/overlay) for `TextAsset`/`ImageAsset` overlays**.

### CDN

Not disclosed. Likely CloudFront or Fastly. Stream URLs appear time-limited.

---

## 4. Agentic Search / RAG-on-Video

### Retrieval -> LLM Context Shape

Canonical pipeline:
1. `video.search(query, index_type=spoken_word)` -> `[Shot(...)]`
2. `video.search(query, index_type=scene)` -> `[Shot(...)]`
3. Concatenate `shot.text` into LLM context prompt
4. Merge `(start, end)` intervals -> `video.generate_stream(intervals)` -> playable URL
5. Return LLM response + clip URL

**Context is text-only.** LLM never sees actual frames at retrieval time. RAG quality is bounded by caption fidelity at index time.

### Director Agent Architecture

`video-db/Director` (MIT, ~1.4k stars). Python 3.9+ backend, Vue.js frontend. **Reasoning Engine** = LLM-powered orchestrator. Tool-calling against an LLM (OpenAI/Anthropic) with each agent's `agent_name` + `description` forming the tool registry.

**MCP**: exposes a single unified "Director tool" — coarse-grained intelligent router rather than per-operation tools. `agent-toolkit` auto-syncs tool descriptions from SDK.

**Named agents** (`backend/director/agents/`): upload, index, search, summarize_video, prompt_clip, text_to_movie, subtitle, transcription, dubbing, clone_voice, voice_replacement, audio_generation, image_generation, video_generation, stream_video, censor, comparison, frame, download, web_search_agent, slack_agent, composio, code_assistant, pricing, sample. Plus an `editing/` subdirectory.

**Published evals/benchmarks**: none.

---

## 5. Known Limitations / Weak Spots

1. **Text-only RAG**: HN 2024 thread confirms `PromptClip` was transcript-only. Even with scene index, LLM context is text. No frame injection at query time.
2. **Proprietary lock-in**: Cannot get the stitched clip without VideoDB infra.
3. **Dual cost** (LLM + platform): 1hr video w/ 10s scene intervals = 360 VLM calls + ASR + storage + queries.
4. **No diarization**: speaker identity is structurally absent.
5. **No cross-video temporal reasoning**: flat list of shots, no narrative graph.
6. **No fine-grained action recognition**: bounded by VLM zero-shot captioning.
7. **Multilingual gaps**: weak on non-Latin scripts; `translate_transcript` delegates to translation API.
8. **MCP client video playback** is a known unsolved problem (their own blog post).
9. **Long-form scaling**: VLM cost linear in duration; >10 min videos get expensive.
10. **DeepSearch incomplete**: multi-turn trajectory-exploring search is promised, not productized.

---

## 6. Comparable Systems (triangulation)

- **Twelve Labs (Marengo + Pegasus)**: video-native transformers, multi-vector approach. Marengo 2.7 = 0.760 NDCG@10, 47 languages. Pegasus = video-native VLM, holistic understanding (not frame-by-frame). VideoDB now integrates Pegasus -> supplier, not pure competitor.
- **Mixpeek**: feature-extraction middleware. Multiple feature types per segment (face/scene/visual/transcript/keyframe/OCR), each as separate document in user's vector DB. Hybrid fusion at query time. User owns the vector DB.
- **Vectorize**: general-purpose vector pipeline; video by combining their chunking + frame extraction + embedding. No streaming.
- **AWS Bedrock Data Automation**: managed batch analytics; outputs structured JSON (chapters, summaries, classifications). Not a queryable database. Tightly coupled to AWS.
- **Vertex AI / Gemini Embedding 2**: native multimodal embedding model (3072-dim, 1 FPS, ~81s window). Raw embedding model only. Builder owns chunking + vector DB + streaming.
- **Pinecone + custom**: full DIY (FFmpeg + Whisper + CLIP/SigLIP/Marengo + Pinecone + HLS). Maximum control, 4-6 weeks integration.

---

## 7. Open-Source / Public Artifacts

| Repo | Stars | License | Contents |
|---|---|---|---|
| `video-db/Director` | 1.4k | MIT | Backend (reasoning engine + 25 agents) + Vue frontend |
| `call.md` | 322 | MIT | Meeting recording + AI loop (TS) |
| `bloom` | 192 | MIT | Local recording + AI workflows |
| `pair-programmer` | 117 | MIT | Livestream context for Claude Code/Codex/Cursor |
| `videodb-python` | 94 | Apache 2.0 | Python SDK |
| `skills` | 79 | MIT | Server-side agent skill library |
| `agent-toolkit` | 48 | — | MCP-compatible SDK auto-sync |
| `agentic-streams` | 35 | MIT | Personalized video briefings |
| `videodb-capture-quickstart` | 26 | — | Real-time desktop perception SDK |
| `videodb-node` | 15 | Apache 2.0 | Node.js SDK |
| `deepsearch` | 0 | — | Multi-turn search (incomplete) |

**Not open**: indexing pipeline, vector store, streaming, ASR/VLM integration, CDN. Core engine is proprietary SaaS.

### Papers a builder should read

1. **WhisperX** (Bain et al., 2022) — word-level forced alignment + pyannote diarization on top of Whisper.
2. **InternVideo2** (Wang et al., ECCV 2024) — 6B-param video foundation model; self-hostable (NDCG@10 0.302, weak vs APIs but free).
3. **VideoLLaMA 2/3** (DAMO-NLP-SG) — SigLIP + Qwen2.5; SOTA open VLM for scene captioning.
4. **Qwen2-VL** — strong open VLM, 7B/72B; competitive with GPT-4V on video tasks.
5. **MiniCPM-V 2.6** — 8B SigLIP-400M + Qwen2-7B; GPU-efficient option for dense captioning.
6. **Video-RAG** (Chen et al., 2024) — training-free retrieval w/ graph grounding + multimodal context. Addresses VideoDB's cross-modal gap directly.
7. **VAST** — joint vision-audio-subtitle-text foundation; relevant for true cross-modal embedding.
8. **Video-MME** (Fu et al., CVPR 2025) — standard benchmark for video MLLM eval.
9. **Apollo** (DAMO) — methodology for training video LMMs.
10. **Video Enriched RAG via Aligned Captions** (arXiv 2405.17706) — directly describes the architecture VideoDB implements; eval methodology.
11. **PySceneDetect** — dominant open shot-boundary tool (histogram delta, SSIM, adaptive threshold).
12. **Marengo 2.7 Technical Report** — multi-vector video embedding; comparison point for purpose-trained vs caption-derived embeddings.

---

## Portfolio Improvement Vectors (from gaps above)

1. **Diarization as first-class index** — `IndexType.speaker` w/ `speaker_id`. WhisperX + pyannote. Enables "find segments where Speaker B discusses pricing."
2. **True multimodal embedding at index time** — replace caption-embedding w/ direct frame embeddings (SigLIP 2 / Marengo). Store both, fuse at query w/ weighted scoring.
3. **OCR as dedicated index type** — PaddleOCR/TrOCR on keyframes w/ bbox + timestamp. "Find the slide that says X."
4. **Cross-video temporal graph** — Neo4j or pgvector + recursive CTE. "Show how Topic X evolved across Q1 earnings calls."
5. **Open streaming layer** — Nginx-RTMP + FFmpeg manifest generation; full self-hostable stack.
6. **Benchmark harness** — Video-MME eval against pipeline. The single biggest gap in VideoDB's public story.

---

## Sources
See agent transcript for full URL list. Key: docs.videodb.io, github.com/video-db, twelvelabs.io blog, mixpeek benchmarks, AWS Bedrock blog, Vertex AI docs, arXiv (papers above), HN threads on PromptClip and MCP-for-video.

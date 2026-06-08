# Glyph — Local Document Extractor

A 100% in-browser document extractor. You define a **canonical schema**, drop a
batch of documents, and a local LLM (Gemma / Qwen / Llama) extracts the schema
fields from each one. Nothing is uploaded — all inference runs on your GPU via
WebGPU.

## How to run

WebGPU + ES module workers won't work from a `file://` URL. Serve it locally:

```bash
cd doc-extractor
python3 -m http.server 8080
# open http://localhost:8080
```

Use **Chrome or Edge** (best WebGPU support). First model load downloads weights
(270M ≈ small, 1B ≈ ~1GB) and caches them in IndexedDB, so subsequent loads are fast.

## Architecture

```
 main thread (UI)                 web worker (off-thread)
 ─────────────────                ───────────────────────
 schema editor                     Transformers.js v4
 drag/drop + queue   ──postMessage──▶  pipeline("text-generation", …,
 render results      ◀──postMessage──   { device: "webgpu" })
 export JSON                        generates JSON per doc
```

- **Transformers.js v4** (not MediaPipe) because it supports multiple model
  families and JSON-style structured output. MediaPipe is Gemma-only.
- **Web Worker** keeps the UI responsive — main-thread inference freezes the page.
- **Queue, one-at-a-time** by default. A tab has one GPU and Chrome caps VRAM
  (~4GB/tab), so two LLMs at once thrash memory. The "2 workers" option exists
  to overlap file I/O, but real parallel inference is GPU-bound. Start with 1.
- **Schema → prompt**: the editable schema is compiled into a strict system
  prompt instructing the model to emit only matching JSON; output is parsed and
  validated, with a `failed` state if the model returns junk.

## Models

Edit the `MODELS` object in `index.html`. Each has a `family` flag:

| Model | family | Tier | Download |
|---|---|---|---|
| Gemma 3 270M | `pipeline` | fast | ~150–300 MB |
| Qwen2.5 0.5B | `pipeline` | balanced | ~400–550 MB |
| Llama 3.2 1B | `pipeline` | light/accurate | ~800 MB–1 GB |
| Gemma 4 E2B | `gemma4` | heavy | ~3 GB |

The first three load via the simple `pipeline("text-generation", …)` call.
**Gemma 4 is different** — it loads via `Gemma4ForConditionalGeneration` +
`AutoProcessor`, and generates via `apply_chat_template` (with
`enable_thinking: false` so it emits clean JSON, not its reasoning channel) →
`model.generate()` → `batch_decode()`. The worker branches on `family` to handle
both. So Gemma 4 is NOT a one-line repo swap; it has its own code path.

Caveats for Gemma 4 E2B specifically:
- ~2.3B effective params, ~3 GB download and VRAM — near Chrome's ~4GB/tab cap.
- Slowest of the four. Use it as an **escalation tier** for hard docs, not for
  bulk batches. Keep the light models as the default hot path.
- Verify repo IDs on huggingface.co before relying on them; community names drift.

## Next steps you'll probably want

- **PDF/DOCX input**: add `pdf.js` to extract text before queueing.
- **Schema validation**: enforce types post-parse (coerce numbers, etc.).
- **Persistence**: save schema + results to IndexedDB so a refresh doesn't lose work.
- **Retry**: re-queue `failed` docs, optionally with a larger model.

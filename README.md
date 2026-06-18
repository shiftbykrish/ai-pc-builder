# AI PC Builder

A single-file, zero-dependency web app that designs a PC for running AI models locally.

Tell it which models you want loaded at once (image, video, audio, or LLMs via Ollama) — or pick a tier — and it:

- sizes the whole build (GPU, CPU platform, RAM, storage, PSU, case)
- estimates **how many models fit** in total VRAM and how many run in parallel
- estimates **how long each task takes** (image gen, video, transcription, LLM tokens/sec)
- totals a realistic build cost
- gives **buy links** for every part (Amazon / Newegg live search)

## Run it

It's just one HTML file — no build step, no server:

```bash
# open directly
start index.html      # Windows
open index.html       # macOS
xdg-open index.html   # Linux
```

Or host it anywhere static (GitHub Pages, Netlify, S3).

## How it works

All logic is embedded in `index.html`:

- `GPUS`, `MODELS`, `RAM`, `STORAGE`, `PSU` — hardware + model catalog with VRAM needs and relative performance.
- `autoSizeFromModels()` — recommends a GPU from the VRAM of the models you select.
- `buildSpec()` — computes the full build (cost, VRAM, power, parts list).
- Performance/capacity tables are derived from per-GPU throughput relative to a reference card.

Prices are rough US street-price estimates and drift over time — the buy buttons run a live search so you always see current pricing/stock.

## License

MIT — see [LICENSE](LICENSE).

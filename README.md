# Multilingual Content Adaptation & TTS Pipeline

A Gen-AI pipeline that takes long-form text content and adapts + voices it across
multiple languages — combining **LLM-based cultural/linguistic adaptation** with a
**pluggable multilingual Text-to-Speech engine**.

Built to mirror the kind of problem an audio-content platform (e.g. Pocket FM) solves:
*"take content written for one market and make it work — in meaning and in voice —
for another."*

## Why this project exists

Most "AI demo" projects either (a) call an LLM API and stop, or (b) call a TTS API
and stop. This pipeline does both, end-to-end, and treats each stage as a real
production component:

- **Content adaptation is not translation.** The `ContentAdapter` layer prompts an
  LLM to localize tone, idioms, and cultural references for a target
  language/region — not just convert words.
- **TTS is pluggable and degrades gracefully.** The `TTSBackend` interface supports
  a cloud engine (gTTS) and a fully offline engine (pyttsx3/espeak-ng). If the
  cloud backend is unavailable (no network, quota, etc.), the pipeline
  automatically falls back to the offline backend instead of failing the request.
- **Everything is measured.** Every stage records latency, and the pipeline emits
  a comparison report (JSON + Markdown table) across languages — adaptation time,
  TTS time, audio duration, backend used.
- **Testable without API costs.** A `MockContentAdapter` lets the full pipeline
  run in CI/tests without hitting the Claude API.

## Architecture

```
                ┌─────────────────────┐
   source text  │   ContentPipeline    │  per-language report
  ─────────────▶│                      │─────────────────────▶
                └──────────┬───────────┘
                           │
            ┌──────────────┴───────────────┐
            ▼                               ▼
   ┌─────────────────┐           ┌──────────────────────┐
   │  ContentAdapter   │           │     TTSBackend        │
   │  (abstract)        │           │     (abstract)         │
   ├─────────────────┤           ├──────────────────────┤
   │ ClaudeContentAdapter│         │ GTTSBackend (online)   │
   │ MockContentAdapter  │         │ OfflineTTSBackend      │
   └─────────────────┘           │   (pyttsx3 / espeak-ng) │
                                   └──────────────────────┘
```

Target languages used in this build (chosen to match the JD's named languages):
**German, Spanish** (European) and **Tamil, Telugu** (Indian regional).

## Project structure

```
multilingual-content-pipeline/
├── src/
│   ├── config.py            # language config, env-driven settings
│   ├── content_adapter.py   # Claude-based + Mock adapters
│   ├── tts_engine.py        # gTTS + offline (pyttsx3) backends, auto-fallback
│   ├── pipeline.py          # orchestration + reporting
│   ├── api.py               # FastAPI endpoints
│   └── run_demo.py          # CLI demo runner
├── tests/
│   └── test_pipeline.py     # end-to-end test using mock adapter + offline TTS
├── sample_data/
│   └── sample_script.txt
├── outputs/                 # generated audio + reports
├── docs/
│   └── architecture.md
├── requirements.txt
├── .env.example
└── .gitignore
```

## Setup

```bash
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt

# (optional, for offline TTS) install espeak-ng system package
sudo apt-get install -y espeak-ng

cp .env.example .env
# edit .env and set ANTHROPIC_API_KEY if you want real LLM adaptation
# leave USE_MOCK_ADAPTER=true to run without any API key/cost
```

## Run the demo

```bash
python -m src.run_demo
```

This adapts `sample_data/sample_script.txt` into German, Spanish, Tamil, and
Telugu, synthesizes audio for each, and writes:
- `outputs/<lang>.mp3` (or `.wav` for offline backend)
- `outputs/report.json`
- `outputs/report.md` (latency/quality comparison table)

## Run the API

```bash
uvicorn src.api:app --reload
```

- `POST /adapt` — `{ "text": "...", "target_language": "de" }`
- `POST /synthesize` — `{ "text": "...", "language": "de" }`
- `POST /pipeline/run` — `{ "text": "...", "target_languages": ["de", "es", "ta", "te"] }`
- `GET /health`

## Run tests

```bash
pytest tests/ -v
```

Tests run entirely offline (mock adapter + offline TTS), so they work in any CI
environment with no API key and no internet access.

## Design decisions worth knowing for an interview

1. **Strategy pattern for both adapter and TTS backend** — swapping LLM provider
   or TTS engine never touches pipeline logic, just the factory wiring.
2. **Graceful degradation, not hard failure** — if gTTS can't reach the network,
   or a target language has no matching local voice, the pipeline logs a warning
   and falls back rather than crashing the whole batch.
3. **Latency is tracked per stage, per language** — because "is this fast enough
   to ship" is a real product question, not an afterthought.
4. **Adaptation is prompted as localization, not translation** — the prompt
   explicitly asks the model to adjust idioms/cultural references, which is the
   actual hard problem TTS-and-translate pipelines usually skip.

## Future work

- Swap offline/online TTS for a production-grade multilingual TTS model
  (e.g., a neural TTS API) for real voice-quality comparison.
- Add a human/LLM-based adaptation quality scorer (back-translation + similarity).
- Add streaming synthesis for long-form content instead of single-shot generation.
- Feedback loop: collect listener corrections on adapted text → fine-tuning data
  (the RLHF-style loop the Research track JD describes).
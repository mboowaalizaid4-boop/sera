# SERA

**SERA** is a local-first, weight-free chat, voice, and reasoning harness for
Python. It runs on your own machine: the default path needs **no API key**, no
cloud account, and no network connection. You get a modern web chat UI and an
interactive CLI over a set of small, deterministic, offline "specialist
engines" — plus an optional, fully local voice mode — all backed by plain files
on disk.

This is the v28.0 product release: a self-contained harness, not a hosted
service. Nothing is sent anywhere unless you explicitly turn on an optional
network feature.

> **Status:** research prototype / beta. See [Limitations](#limitations).

## What SERA is

- A single Python package (`sera`) you run locally.
- A browser-based chat app and a terminal REPL that talk to the same engine.
- A collection of small, inspectable, deterministic engines rather than one
  large language model. The default reasoning path is "weight-free": it builds
  answers from a bundled local full-text encyclopedia, verified facts, and
  typed reasoning — it does not download or require a large model.
- Optional text-to-speech using a **bundled Kokoro ONNX model** that synthesizes
  audio on your machine.
- Plain local files for memory, chat history, settings, and generated artifacts.

## Quick start

Requirements: Python 3.10+ (3.14 is used in development). Install from a
checkout with its single core dependency:

```bash
pip install -e .
```

Start the web UI:

```bash
python -m sera.webui --port 8100
```

Then open <http://127.0.0.1:8100> in your browser. The server binds to
`127.0.0.1` by default; pass `--host` to change the interface, `--fresh` to
start with empty memory, or `--no-browser` to skip auto-opening a tab.
`python -m sera.webui --help` lists every flag.

The default local path needs no API key and works with the network unplugged.

## Command-line interface

```bash
python -m sera
```

This launches the interactive local REPL (slash commands for recall, math,
documents, memory, and more). After installation the same entry points are also
available as console scripts:

```bash
sera          # interactive CLI  (sera.cli:main)
sera-webui    # web UI server    (sera.webui:main)
```

## Web UI

A single-file, dependency-free single-page app served by Python's standard
library `http.server`. Features:

- **Streaming chat** — replies arrive progressively as they are produced.
- **History sidebar** — multiple sessions, persisted to a local JSON file.
- **Light and dark themes** with a collapsible sidebar.
- **Reasoning modes / toggles** that change how a turn is answered.
- **File uploads** into the conversation.
- **Artifact panel** for generated code, documents, and images.
- **Voice mode** for local text-to-speech playback.
- Settings stored locally on disk.

## Offline specialist engines

Under the hood SERA routes each turn through small, deterministic engines. All
of them run locally and need no API key:

- **World encyclopedia / FTS5 MicroBroca** — a bundled SQLite FTS5 full-text
  index (stdlib `sqlite3`, ranked with BM25) of local knowledge, plus a small
  "MicroBroca" that composes grounded answers from verified matches.
- **Typo normalizer** — repairs noisy or misspelled input before routing so
  real questions still reach the right engine.
- **Generative reasoning cortex** — composes natural replies from verified
  facts with deterministic reasoning (no model download required).
- **Capability dispatcher** — detects explicitly-worded requests and routes
  them straight to the matching specialist engine (math, documents, vision,
  voice, memory, web, creative reasoning, and more), with a gated tool lane
  for filesystem / shell / network actions. Dispatch is opt-out via
  `SERA_CAPABILITIES=0`.
- **HOPE sleep engine** — an offline consolidation / "dreaming" cycle that
  organizes memory between sessions.
- **Optional key-free live feed** — when enabled, fetches fresh web results to
  supplement the offline encyclopedia. This is the one feature that uses the
  network; it is off by default and can be forced hermetic with
  `SERA_OFFLINE_SEARCH=1`.

## Voice (optional, local)

Voice mode uses a **bundled Kokoro** model (`kokoro-v1.0.int8.onnx` and
`voices-v1.0.bin`, in `sera/assets/voice/`) through the optional
`kokoro-onnx` / `onnxruntime` packages. Audio is synthesized locally; no voice
data leaves your machine. Voice is optional — the text path works without it.
Those two model files are present in a source checkout; they are not part of
the published wheel (see [Limitations](#limitations)). Install from a checkout
with `pip install -e ".[voice]"` to use them.

```bash
pip install -e ".[voice]"
```

## Your data stays local

Memory, chat history, settings, and generated artifacts are plain files in the
working directory (for example `.sera-memory.json`,
`.sera-memory.json.history.json`, and `artifacts/`). There is no account, no
required cloud service, and the default path sends no data off your machine.
The optional live feed is the only feature that reaches the network.

## Optional extras

The default install has a single core dependency (`numpy`). Optional extras in
`pyproject.toml` enable additional lanes: `voice`, `vision`, `documents`, `web`,
`research`, `test`, and `dev`. Each corresponds to guarded imports in the code;
none is required for the default local chat path.

## Tests

The repository ships a pytest suite (~500 tests). Run it with the same
interpreter used for development:

```bash
python -m pytest -q
```

## Limitations

- SERA is an experimental local harness, **not a replacement for a frontier
  large language model**. Its answers come from deterministic engines and a
  bundled encyclopedia, so it can be wrong, narrow, or stilted. Do not rely on
  it for high-stakes, medical, legal, or financial decisions.
- It makes **no claim of benchmark superiority** over any other model or
  system.
- An advanced opt-in hosted-text bridge and the live feed can use the network
  if you explicitly enable or provision them; the default path does not.
- Packaging is beta: small static assets (the skills manifest, HFC seed
  prompts, web assets, the FTS5 encyclopedia database and the foley grains)
  are declared as installed package data and travel with the wheel. The two
  large Kokoro files — `kokoro-v1.0.int8.onnx` (88 MB) and `voices-v1.0.bin`
  (27 MB) — ship only in a source checkout: bundling them would push the wheel
  past PyPI's 100 MB per-file upload limit. Voice mode therefore requires an
  editable/source install; chat, reasoning and the web UI do not.

## License

MIT — see [LICENSE](LICENSE).

## Support

SERA is free and MIT-licensed. If it saves you time, you can support development through the Maf6 store: https://mboowaalizaid.gumroad.com

Live product page: https://mboowaalizaid4-boop.github.io/sera/


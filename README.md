# Seen

You remember that a Docker build failed yesterday and the terminal mentioned
port 5432, but not which window showed it. Search for `port 5432 yesterday` in
Seen and open the saved screenshot to see the rest of the error. Seen is a
local, opt-in screenshot history for Windows, not a way to reopen the original
tab, document or command.

## Try it without recording

After installing, seed six synthetic screenshots in a fresh data directory:

```powershell
.\.venv\Scripts\python.exe -m seen --data seen-demo demo --lexical-only
.\.venv\Scripts\python.exe -m seen --data seen-demo ui
```

Open http://127.0.0.1:8765, set search to **Keyword**, and look for
`connection refused`. Open the result to compare the screenshot with its stored
text. The demo text is supplied by fixtures, not Windows OCR. Run capture
separately only when you want to record your own desktop.

## How search works

The Windows worker samples the visible foreground window. Changed frames go
through a four-slot queue to OCR; SQLite stores their app, title, text and
optional MiniLM embedding. Keyword search uses FTS5/BM25, and semantic search
normally uses FAISS HNSW. With a date filter, Seen scores only the matching
SQLite vectors in small batches. That costs a scan of the selected window, but
a relevant screenshot from yesterday can't be discarded just because the
all-time nearest neighbors are newer. FAISS is a derived index and can be
rebuilt from SQLite without re-running the model.

[Architecture](ARCHITECTURE.md) covers the capture queue, retrieval and recovery.
Search only sees the extracted text and metadata, not what the pixels mean.

## Run on Windows

Use 64-bit Python 3.12 (3.11–3.13 supported) and an interactive Windows 10/11 desktop.

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -e ".[test]"
# Explicit first-time model download; keyword search works without it.
.\.venv\Scripts\python.exe -m seen setup-model
.\.venv\Scripts\python.exe -m seen ui
```

Open http://127.0.0.1:8765. In a second terminal, start capture explicitly:

```powershell
.\.venv\Scripts\python.exe -m seen capture --start
```

New histories start paused. Closing the browser does not stop the capture worker;
Ctrl+C stops it. UI and capture must use the same data directory. The default is
`%USERPROFILE%\.seen`; override with `SEEN_DATA` or `--data` before the subcommand.
`powershell -ExecutionPolicy Bypass -File scripts/setup.ps1 -Python <python-executable>`
can create the environment when the Python launcher is unavailable.
`Start Seen.cmd` runs the existing launcher with a separate `demo-data` directory
and respects its saved pause state; it does not seed fixtures automatically.

OCR uses installed Windows OCR language packs, with local Tesseract fallback.
Missing OCR leaves titles searchable and reports its status. `setup-model` downloads
an open-source CPU ONNX MiniLM model once; subsequent inference is local and offline.
Missing weights produce an explicit warning; hybrid falls back to keyword search.
Run `seen reindex` after model setup to embed previously saved events.

## What has been measured

In one Windows run, hybrid search found 24/24 known targets in the top five
and 23/24 first, with a 31.92 ms median warm search. The corpus consisted
of 24 synthetic screenshots processed through Windows OCR and local embeddings.
This checks the pipeline on a small fixed corpus; it doesn't establish
real-history accuracy or capacity. [Inputs and per-query results](evaluation/).

To rerun the tests and the Windows evaluation:

```powershell
.\.venv\Scripts\python.exe -m pytest -q
$env:SEEN_TEST_MODEL = "$env:USERPROFILE\.seen"
.\.venv\Scripts\python.exe -m pytest -q
.\.venv\Scripts\python.exe scripts/evaluate_screenshots.py --model-data "$env:USERPROFILE\.seen" --output evaluation/results.json
```

The evaluation requires Windows OCR and a prepared model cache. It generates 24
labelled screenshots, passes them through the actual capture indexing worker,
checks persisted OCR/images/vectors, then evaluates the fixed queries in all three
modes. It deletes temporary history afterward. p95 uses nearest rank; startup and
HTTP rendering are excluded. Measurements are specific to this Windows run.
[Verification](VERIFICATION.md) distinguishes native capture, generated fixtures,
API/browser checks and CI scope.

## Privacy and limitations

Treat the history folder like a folder of private screenshots.

- History is local **plaintext**, including screenshots, OCR and vectors. There is
  no encryption, authentication or automatic retention policy. Setup downloads
  packages/model weights; captured text is not sent to an LLM or cloud service.
- Loopback binding, Host checks, cross-site rejection and mutation tokens protect
  the browser interface; they do not isolate it from other processes as the same user.
- Pause, exclusions and deletion invalidate queued frames. Defaults exclude common
  password managers and Codex; Seen and credential/lock-screen windows are skipped.
- Capture sees the visible foreground rectangle, including overlapping notifications;
  protected content may be black. Small edits can evade change detection, and a full
  queue drops samples. It does not capture minimized/background tabs, audio or video.
- Calendar phrases support dates such as today, yesterday and last week; arbitrary
  before/after activity relationships are not reconstructed.
- The native capture smoke test was brief. Long-session throughput, diverse personal
  retrieval quality and disk growth have not been measured. Synthetic results do not
  establish those properties.

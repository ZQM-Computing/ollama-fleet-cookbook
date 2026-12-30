# Installation and runtime prerequisites

## Requirements

- Python 3.11 or newer.
- NumPy for the minimal RAG index/query path.
- Bash, `curl`, and `jq` for fleet scripts.
- Ollama installed separately on each intended inference host for live health checks and model operations.
- Adequate RAM/VRAM, disk, and bandwidth for each selected model. Model downloads may be multi-gigabyte; review license and capacity before pulling.

## Python environment

Linux/macOS:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install numpy
python -c "import numpy; print(numpy.__version__)"
```

Windows PowerShell:

```powershell
py -3 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install numpy
python -c "import numpy; print(numpy.__version__)"
```

Use the official [Ollama installation guide](https://ollama.com/download) for each host's OS and hardware. Verify with `ollama --version` and the documented local API health check. Do not assume GPU acceleration without checking the actual backend and device.

## Offline and live checks

```bash
python python/rag_minimal.py --self-test
```

Live fleet health scripts require reachable, authorized Ollama endpoints. Model synchronization scripts are mutating and can download multi-GB models to every configured host; inspect the manifest, target list, licenses, capacity, and disk impact before any invocation. Do not execute sync or model-pull actions as part of installation verification.

**Status: Python/Numpy setup documented; Ollama host install is vendor-managed and model synchronization remains an explicit operator action.**

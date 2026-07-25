# llm.fit-ui

Cross-platform desktop GUI for LLM hardware fitting. Detect your system specs (RAM, CPU, GPU), score hundreds of models by fit, estimate hardware requirements, and download models via Ollama — all in one native desktop app.

Built with [Tauri v2](https://v2.tauri.app/) (Rust backend) + [React](https://react.dev/) (frontend).

## Features

- **System detection** — RAM, CPU cores, GPU model/VRAM, unified memory (Apple Silicon)
- **Model scoring** — ranks models by fit (Perfect → Good → Marginal → Too Tight), run mode (GPU, CPU offload, CPU-only), and estimated TPS
- **Hardware simulation** — override RAM, VRAM, or CPU cores to test hypothetical configurations
- **Planning** — estimate minimum and recommended hardware for any model at a given context length
- **Download** — one-click model download via Ollama with live progress bar
- **Comparison** — compare up to 5 models side by side

## Prerequisites

- [Rust](https://rustup.rs/) (edition 2024, stable toolchain, 1.85+)
- [Node.js](https://nodejs.org/) 18+
- [Tauri prerequisites](https://v2.tauri.app/start/prerequisites/) per platform:
  - **Windows:** WebView2 (included in Win10+), Visual Studio Build Tools with C++ workload
  - **macOS:** Xcode Command Line Tools
  - **Linux:** `libwebkit2gtk-4.1-dev`, `libappindicator3-dev`, etc.
- [Ollama](https://ollama.com/) (optional, for model downloads)

## Quick start

```sh
# Install frontend dependencies
npm --prefix llmfit-web install

# Build the desktop app
cd llmfit-desktop && cargo tauri build

# Or run in development mode
cd llmfit-desktop && cargo tauri dev
```

Build artifacts:
- **Windows:** `target/release/bundle/msi/llmfit_*.msi` or `target/release/bundle/nsis/llmfit_*-setup.exe`
- **macOS:** `target/release/bundle/dmg/llmfit_*.dmg`
- **Linux:** `target/release/bundle/deb/llmfit_*.deb`

## Project structure

```
llmfit-core/       Rust library — hardware detection, model analysis, planning
llmfit-desktop/    Tauri v2 desktop shell (Rust commands + IPC)
llmfit-web/        React 18 SPA — filtering, comparison, simulation, downloads
```

## Tech stack

| Layer | Technology |
|-------|-----------|
| Desktop shell | Tauri v2 |
| Backend | Rust (stable, no unsafe) |
| Frontend | React 18 + Vite |
| GPU detection | `nvidia-smi`, `rocm-smi`, `system_profiler` |
| Model downloads | Ollama |

## License

MIT

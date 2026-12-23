# Machine

- Where: this computer
- Connection: none, the commands run here

## Inventory

- OS: Ubuntu 26.04 LTS (Resolute Raccoon), Linux 7.0.0-48-generic, x86_64 (KVM/QEMU virtual machine)
- CPU: AMD EPYC 7551 32-Core Processor (host model), 8 vCPUs assigned (8 cores, 1 thread per core)
- RAM: 15 GiB total, 12 GiB available now (`free` available column); 4 GiB swap (unused)
- GPU: QXL paravirtual graphics card (QEMU), kernel driver `qxl`; no physical GPU, no VRAM, no CUDA — inference would be CPU-only
- Disk: /dev/vda2 mounted at /, 98 GB total, 31 GB used, 63 GB free (33% used)
- Docker: not installed (no docker, no docker-compose, no podman)
- Inference engines:
  - Ollama 0.40.21, installed at /usr/local/bin/ollama, running as `ollama.service` (PID 1580), listening on 127.0.0.1:11434
  - Models downloaded: `lfm3:1.7b-q4_K_M` (1.1 GB); no models currently loaded in memory
  - No other engines found (no vLLM, llama.cpp, LocalAI, etc.); python3 available but not an inference engine

## Proposal

Deploy LFM3-1.7B locally with llama.cpp, CPU-only, single user, reasoning disabled.

- Engine: llama.cpp v1.2.0 (current release; LFM3 GGUF support since v0.8.0/b11960), official Docker CPU image `ghcr.io/ggml-org/llama.cpp:server` (linux/amd64, CPU build). No GPU is used: the QXL paravirtual card has no VRAM and no CUDA.
- Model: LiquidAI LFM3-1.7B, GGUF quantization Q4_K_M — file `LFM3-1.7B-Q4_K_M.gguf`, 1,099,627,808 bytes (~1.02 GiB), from `LiquidAI/LFM3-1.7B-GGUF`.
- Context: 32768 tokens (`--ctx-size 32768`).
- Concurrent users: 1.
- Port: 8000, same on host and inside the container (`-p 8000:8000`). Verified free; nothing is stopped if it were occupied.
- Docker or direct: Docker (official CPU image). Note: Docker is not installed on this machine yet — it must be installed first (not done here; nothing is installed in this task).
- Sampling parameters (manufacturer-recommended, from the GGUF README): `--temp 0.1 --top-k 50 --repeat-penalty 1.1`.
- Reasoning: disabled for real with `--reasoning off`. This sets `enable_reasoning = 0` and `enable_thinking = "false"` in the chat template kwargs, so the LFM3 template never emits a `<think>` block and the model does not think before answering. Caveat from the model card: disabling thinking "can be inconsistent, especially for reasoning-heavy tasks".
- Memory account (against 12 GiB currently available, `free` available column):
  - Weights: ~1.02 GiB (Q4_K_M file).
  - KV cache at 32k context: 6 full-attention layers × 2 KiB/token × 32768 ≈ 384 MiB; 5 sliding-window layers (window 256) ≈ 2.5 MiB; conv state negligible. Worst case if llama.cpp allocates full context for all 11 attention layers: ≈ 704 MiB.
  - Compute buffers and margin: ~0.5–1 GiB.
  - Total estimate: ~2–2.5 GiB. Fits comfortably in 12 GiB available.
- Disk: model file ~1.02 GiB + Docker image ~1–2 GiB, against 63 GB free. Fits.
- Ollama (port 11434) is left untouched; its memory is already excluded from the 12 GiB available figure.

## Deployed

- Date: 2026-12-23.
- Engine and version: llama.cpp v1.2.0, official Docker CPU image `ghcr.io/ggml-org/llama.cpp:server-v1.2.0` (container `llamacpp-lfm3`, started with `docker compose up -d`).
- Model name returned by `/v1/models`: `/models/LFM3-1.7B-Q4_K_M.gguf`.
- Port: 8000, published on 127.0.0.1 only.
- API key: no (the server listens on loopback only and no key is set).
- Test: "Write three sentences about the sea." — 58 completion tokens, no `reasoning_content` field and no `<think>` block (reasoning off confirmed). Generation speed: 5.02 tokens/s (prompt eval: 14.48 tokens/s).
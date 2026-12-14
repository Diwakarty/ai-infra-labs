# Lab 01: Deploying & Querying vLLM on a Single T4 GPU

- **Date:** December 2026
- **Hardware:** Google Colab Free Tier — NVIDIA Tesla T4 (16GB VRAM)
- **Engine & Model:** `vLLM v0.35.0` serving `Qwen/Qwen2.5-1.5B-Instruct`

## Objective
Spin up a production-grade OpenAI-compatible inference server from scratch on a Linux cloud VM, inspect VRAM allocation, and verify text generation over HTTP.

## Key Observations & Hardware Lessons
1. **Architecture Data Type Compatibility (`--dtype half`):**
   - `Qwen2.5-1.5B-Instruct` defaults to `torch.bfloat16`, which older Turing-architecture T4 GPUs do not support natively.
   - Passing `--dtype half` forced vLLM to cast weights to `float16`.
2. **Pre-Allocated KV Cache (`nvidia-smi`):**
   - Although the 1.5B model weights occupy ~3 GB, vLLM reserved ~90% (~13.8 GB) of the 16 GB VRAM immediately at startup.
   - The remaining ~10.8 GB is pre-allocated as **KV Cache** (working memory for concurrent token sequences).
3. **Ephemeral Cloud Storage:**
   - Model weights (~3 GB) download into the VM's temporary Hugging Face cache (`/root/.cache/huggingface`) and are wiped when the Colab runtime is deleted.

## Raw Output Sample
- **Endpoint:** `POST http://localhost:8000/v1/chat/completions`
- **Token Usage:** `41` prompt tokens + `51` completion tokens = `92` total tokens.

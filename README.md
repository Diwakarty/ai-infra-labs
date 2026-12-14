# AI Infrastructure & Inference Labs

Hands-on experiments exploring LLM serving, GPU memory management, latency optimization, and load testing on constrained hardware.

## Experiments

| # | Lab | Hardware | Stack | Key Focus |
| :--- | :--- | :--- | :--- | :--- |
| 01 | [vLLM T4 Serving Basics](./01-vllm-t4-serving-basics) | NVIDIA T4 (16GB VRAM) | vLLM, Qwen2.5-1.5B, Linux/curl | Cold-start deployment, `float16` casting, KV Cache allocation, OpenAI-compatible API testing |

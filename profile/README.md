# Brez

**Root-and-Delta Multi-Specialist LLM Serving & Registry**

Instead of duplicating monolithic multi-gigabyte checkpoints in GPU VRAM, **Brez** pins one canonical Base Root model in memory and dynamically streams **2 MB page-aligned `.brez` specialist deltas** (Hybrid Truncated SVD + 1% CSR Sparse Outliers + Lossless 1D Norms) on demand.

### Key Capabilities
- **17x Smaller Specialist Artifacts:** Shrinks 8.4 GB full-parameter fine-tunes into ~486 MB 2 MB-aligned `.brez` slabs passing a strict `<= 0.005 nats` Gold KL-divergence gate.
- **Zero-Recapture Multi-Specialist Serving:** Co-resident hot-swapping and mixed-batch execution at **400+ tok/s (8-way)** on a single 24 GB GPU.
- **Out-of-Tree Engine Support:** Native plugins and exporters for **vLLM**, **SGLang**, Hugging Face **PEFT**, and **llama.cpp (GGUF)** with zero engine forks and zero `pickle` execution.

### Ecosystem Links
- **Registry & Catalog:** [brezhub.com](https://brezhub.com)
- **SDK & Runtime Plugins:** [`github.com/brezhub/brez`](https://github.com/brezhub/brez) (`pip install brez`)
- **Hugging Face:** [huggingface.co/brezhub](https://huggingface.co/brezhub)

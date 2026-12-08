# Hi, I'm Yibo 👋

I'm an **M.S. student in Artificial Intelligence at Columbia University** (Infrastructure & Hardware track). I earned my **B.A. in Computer Science and Data Science at NYU** in 2026.

I build CUDA kernels and search infrastructure for LLM applications. I also built **SmartFridge**, an iOS app my friends and I use every week to track groceries and plan meals.

**Open to Summer 2027 internships** in AI infrastructure, iOS and on-device ML, and AI product engineering.

[LinkedIn](https://www.linkedin.com/in/yibo-sun-620ba6308)

## Selected Projects

| Project | What I built | Stack |
| --- | --- | --- |
| [**Memory-Efficient Causal Attention in CUDA**](https://github.com/SuperSheldonSun/Memory-Efficient-Causal-Attention-in-CUDA) | Fused causal attention kernel packaged as a PyTorch extension. Benchmarks on an NVIDIA L4 showed a **4.2× speedup** and a drop in peak extra GPU memory from **8,256 to 64 MiB** compared with a naive CUDA baseline. The fused kernel also handled 16K-token inputs that caused the unfused implementation to run out of memory. | CUDA C++, PyTorch, Nsight |
| [**VRAM-Aware CPU/GPU Routing for Agent Search**](https://github.com/SuperSheldonSun/EECS-6893-Final-Project) | FastAPI service that routes search queries to ripgrep on the CPU or cuDF on the GPU under a VRAM budget. Achieved **30% lower p95 latency** than always-GPU routing in the project benchmark. | Python, FastAPI, cuDF, ripgrep, GCP |
| [**SmartFridge**](https://github.com/SuperSheldonSun/SmartFridge) | iOS app that tracks what's in your fridge, scans receipts and barcodes, and helps you plan meals around ingredients you already have. | Swift, SwiftUI, SwiftData, Vision, AVFoundation |
| [**News Recommendation with SF-IDF+ and BERT**](https://github.com/SuperSheldonSun/NLP_LateFusion_SFIDF_Plus_BERT) | Compared sparse retrieval, dense retrieval, and late fusion on MIND-small using a shared evaluator for Hit@K, nDCG, and MRR. | Python, spaCy, Sentence-BERT |
| [**StardewAI**](https://github.com/TheRealWiseWolfHolo/StardewAI) | Team project that built a RAG chatbot for Stardew Valley using a knowledge base collected from the game's wiki with a breadth-first crawler. | Python, LangChain, ChromaDB |

## Tech

`Python` · `C++` · `CUDA` · `PyTorch` · `cuDF` · `FastAPI` · `Swift` · `SwiftUI` · `SQL` · `Docker` · `GCP` · `Slurm`

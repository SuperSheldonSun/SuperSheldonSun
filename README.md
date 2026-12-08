### Hi, I'm Yibo 👋
 
M.S. in Artificial Intelligence student at **Columbia** (Infrastructure & Hardware track), B.A. in CS + Data Science from **NYU** (2026).
I like making ML systems fast and turning them into products people actually use: GPU kernels, LLM serving and search infrastructure, and iOS apps.
 
- 🔭 Working on: GPU-memory-aware search for LLM agents, fused CUDA attention kernels
- 📱 Building: SmartFridge, a SwiftUI app my friends and I use every week
- 🌱 Learning: LLM inference engines (vLLM / SGLang), Apple on-device ML
- 🤝 Open to: **2027 internships** in iOS / full-stack, AI infrastructure, and AI product roles
- 📫 [LinkedIn](https://www.linkedin.com/in/yibo-sun-620ba6308) · ys4140@columbia.edu
 
---
 
#### Selected projects
 
| Project | What it is | Stack |
|---|---|---|
| [**SmartFridge**](https://github.com/SuperSheldonSun/SmartFridge) | iOS app that tracks fridge inventory, scans receipts and barcodes, and plans meals around what you already have | Swift, SwiftUI, SwiftData, Vision, AVFoundation |
| [**Memory-Efficient Causal Attention in CUDA**](https://github.com/SuperSheldonSun/Memory-Efficient-Causal-Attention-in-CUDA) | Fused causal attention kernel as a PyTorch extension: 4.2× faster and 8,256 → 64 MiB peak extra memory vs. naive CUDA on an L4; runs 16K tokens where unfused kernels OOM | CUDA C++, PyTorch, Nsight |
| [**VRAM-Aware CPU/GPU Routing for Agent Search**](https://github.com/SuperSheldonSun/EECS-6893-Final-Project) | FastAPI search service that routes each query to ripgrep (CPU) or cuDF (GPU) under a VRAM budget; −30% p95 latency vs. always-GPU | Python, FastAPI, cuDF, ripgrep, GCP |
| [**News Recommendation: SF-IDF+ × BERT**](https://github.com/SuperSheldonSun/NLP_LateFusion_SFIDF_Plus_BERT) | Sparse vs. dense retrieval and late fusion on MIND-small, with a unified Hit@K / nDCG / MRR evaluator | Python, spaCy, Sentence-BERT |
| [**StardewAI**](https://github.com/TheRealWiseWolfHolo/StardewAI) | Team project: RAG chat agent for Stardew Valley, built on a BFS-scraped wiki knowledge base | Python, LangChain, ChromaDB |
 

#### Tech
 
`Python` `C++` `CUDA` `Swift / SwiftUI` `PyTorch` `FastAPI` `SQL` `cuDF` `vLLM` `Docker` `GCP` `Slurm`

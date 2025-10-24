# 🦙 LLaMA 3.2 11B Vision-Instruct on RTX 5070 Ti — vLLM Deployment

A minimal and practical setup to deploy **Meta LLaMA 3.2 11B Vision-Instruct** on a single **RTX 5070 Ti (16 GB VRAM)** using **vLLM + Triton Inference Server**.  
Based on [our detailed technical write-up](https://blog.geogo.in/vllm-on-rtx-5070ti-our-approach-to-affordable-and-efficient-llm-serving-b35cf87b7059).

---

## 🧠 Overview

- **Model:** `meta-llama/Llama-3.2-11B-Vision-Instruct`  
- **Backend:** vLLM on NVIDIA Triton  
- **Hardware:** RTX 5070 Ti (16 GB VRAM)  
- **Purpose:** Affordable and efficient multimodal LLM serving  
- **Quantization:** 4-bit (recommended to fit memory)

---

## ⚙️ Prerequisites

- NVIDIA GPU (RTX 5070 Ti or higher)
- CUDA 12.8+
- Docker & Docker Compose
- NVIDIA Container Toolkit
- Hugging Face token with access to the model

---

## 🛠 Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com/<your-username>/vllm-llama3.2-11b.git
   cd vllm-llama3.2-11b
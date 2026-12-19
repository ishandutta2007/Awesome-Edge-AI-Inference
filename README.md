# Awesome-Edge-AI-Inference

## Top Edge AI Inference Ecosystem



**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  

*Focused on High-Throughput LLM & VLM Serving, Edge & On-Device Model Runtimes, Quantization Engines, Serverless GPU Inference & OpenAI-Compatible Gateways*  

**Last updated: December 2026**



This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Edge AI Inference**. These tools and runtimes enable ultra-low-latency, high-throughput execution of Large Language Models (LLMs), Vision-Language Models (VLMs), embeddings, and audio/diffusion models—spanning global Anycast edge PoPs, serverless GPU clouds, local workstations, mobile NPUs, and embedded edge hardware via quantization, PagedAttention, speculative decoding, and WebGPU/Metal/CUDA acceleration.



**Examples** include Cloudflare Workers AI, Together AI, Fireworks AI, Groq, Replicate, Modal, Baseten, RunPod, Anyscale Endpoints, and Hugging Face Inference Endpoints (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, high-throughput GPU inference engines (vLLM, SGLang, TensorRT-LLM), lightweight edge/local runtimes (llama.cpp, Ollama, MLC LLM, ExecuTorch, ONNX Runtime), and multi-model inference gateways — ideal for AI infrastructure engineers, edge ML developers, MLOps teams, and full-stack AI builders.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Platform | Description | Pricing (Starting Tier) | Free Tier / Trial Limits | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Cloudflare Workers AI](https://cloudflare.com)** | Serverless edge AI inference platform running open-weight LLMs, vision, speech-to-text, and embedding models on GPUs distributed across Cloudflare's global Anycast network. | Workers Paid plan ($5/mo base) + **$0.011 per 1,000 neurons** above free allowance | **Free Forever:** 10,000 neurons/day on Workers Free plan | **~$110B–$130B** Market Cap (NYSE: NET; ~$2.7B+ TTM rev) |
| **[Baseten](https://baseten.co)** | Production ML inference infrastructure platform featuring Truss packaging, TensorRT-LLM optimization, multi-cloud GPU routing, and sub-second autoscaling. | Startup tier ($0/mo base) + per-minute GPU billing (e.g., A100/H100/B200) & per-million-token Model APIs | **Trial Only:** Initial starter credits for new workspaces (no perpetual free tier; startup program grants up to thousands in credits) | **$30B** Valuation (Series G; $600M+ ARR) |
| **[Fireworks AI](https://fireworks.ai)** | High-speed generative AI inference engine delivering low-latency, high-throughput OpenAI-compatible APIs, function calling, structured JSON outputs, and fine-tuned LoRA serving. | Prepaid pay-as-you-go per 1M tokens (cached/uncached input & output) or per GPU-second/hour (H100/H200/B200) | **Trial Only:** Limited promotional/partner test credits (e.g., Fire Pass) for evaluation; no permanent free tier | **$17.5B** Valuation (Series D; $1B+ ARR) |
| **[Modal](https://modal.com)** | Serverless Python cloud runtime enabling AI engineers to deploy custom inference containers, sub-second cold-start GPU endpoints, and parallel batch inference jobs. | Starter ($0/mo + per-second GPU/CPU compute); Team ($250/mo + compute) | **Free Forever:** **$30/month** in recurring free compute credits on Starter plan (up to 3 workspace seats) | **~$15.8B** Valuation (Series D; ~$1B ARR) |
| **[Hugging Face Inference Endpoints](https://huggingface.co)** | Managed deployment service turning any model on the Hugging Face Hub into a secure, auto-scaling production API backed by TGI, vLLM, or TEI. | Dedicated GPU/CPU instances starting at **~$0.50/hr** (NVIDIA T4); PRO plan **$9/mo** | **Free Forever (Limited):** Hub & ZeroGPU Spaces remain free; **PRO ($9/mo)** includes $2/mo compute credits (no free tier for serverless Inference API) | **~$11.9B–$13B** Valuation (Nvidia acquisition deal; ~$150M ARR) |
| **[Together AI](https://together.ai)** | Cloud AI acceleration platform offering ultra-fast serverless and dedicated inference endpoints for leading open-source models powered by FlashAttention and speculative decoding. | Pay-as-you-go per 1M tokens (serverless) or per GPU-hour (H100/H200/Blackwell) | **Trial Only:** Small introductory signup credit (~$5 historically); no permanent free tier | **$8.3B** Valuation (Series C; $1B+ ARR) |
| **[Groq (GroqCloud)](https://groq.com)** | Deterministic Language Processing Unit (LPU) inference cloud delivering industry-leading tokens-per-second throughput and sub-second time-to-first-token latency. | Developer Plan ($0/mo base) starting at **$0.075 / 1M input** & **$0.30 / 1M output** tokens (GPT-OSS 20B); 50% off Batch/Caching | **Free Forever:** No credit card required; capped at **10 RPM, 100 RPD, 8,000 TPM, 200,000 TPD** (varies by model) | **~$3.5B** Valuation (peak $6.9B; ~$90M+ rev) |
| **[Anyscale Endpoints](https://anyscale.com)** | Managed LLM serving and distributed Ray Serve platform providing OpenAI-compatible inference APIs, multi-LoRA multiplexing, and scalable multi-node model deployment. | Metered consumption-based billing per instance-hour / GPU compute (T4, L4, A10G, A100/H-series) | **Trial Only:** **$100 in starting credits** for new accounts + $3–$5 sandbox template credits; no permanent free tier | **~$1B–$2.5B** Valuation (est. $100M–$300M rev) |
| **[RunPod](https://runpod.io)** | Distributed GPU cloud offering serverless autoscaling inference endpoints, FlashBoot rapid cold starts, and dedicated GPU pods for custom model serving. | Per-second GPU billing starting at **$0.16–$0.27/hr** (RTX A5000 Community/Secure Cloud) up to $2.69–$3.99+/hr (H100); free egress | **No Free Tier:** Requires prepaid account balance (minimum 1 hour estimated compute to deploy); no standing free plan | **$1.0B** Valuation (Series A; $120M–$325M ARR) |
| **[Replicate](https://replicate.com)** | Developer-centric cloud API platform for running thousands of open-source image, video, audio, and language models on auto-scaling GPUs with pay-per-second billing. | Pay-per-second GPU runtime (L40S, A100, H100) or flat per-output/token rate | **Trial Only:** Limited test runs on curated models before payment method is required (~$10 referral/promo credits historically); no permanent free tier | **$350M** Last VC Valuation (acquired by Cloudflare; ~$5M+ ARR) |



## Open-Source GitHub Projects



- **[vLLM](https://github.com)**  

  Flagship high-throughput, memory-efficient open-source LLM and VLM inference and serving engine featuring PagedAttention, continuous batching, speculative decoding, and an OpenAI-compatible server.



- **[SGLang](https://github.com)**  

  Ultra-fast open-source serving framework for LLMs and VLMs featuring RadixAttention for automatic KV-cache reuse, zero-overhead CPU scheduling, and compressed finite-state machine structured outputs.



- **[llama.cpp](https://github.com)**  

  Foundational C/C++ open-source inference engine enabling pure CPU, Apple Metal, CUDA, Vulkan, and SYCL execution of quantized GGUF models on laptops, servers, and edge devices.



- **[Ollama](https://github.com)**  

  Developer-favorite local and edge LLM runtime bundling `llama.cpp` with a clean CLI, model registry, Modelfile packaging, and a drop-in local OpenAI-compatible REST API.



- **[NVIDIA TensorRT-LLM](https://github.com)**  

  High-performance open-source library compiling and optimizing LLMs with FP8/INT4 quantization, in-flight batching, and custom CUDA kernels for maximum GPU throughput.



- **[Text Generation Inference (TGI - Hugging Face)](https://github.com)**  

  Production-grade open-source Rust and Python toolkit for deploying and serving large language models with tensor parallelism, token streaming, and OpenTelemetry tracing.



- **[NVIDIA Triton Inference Server](https://github.com)**  

  Enterprise open-source multi-framework inference serving software supporting TensorRT, PyTorch, ONNX Runtime, OpenVINO, and Python backends with dynamic batching and concurrent model execution.



- **[ONNX Runtime (Microsoft)](https://github.com)**  

  Cross-platform, high-performance open-source ML inference accelerator supporting hardware execution providers across NVIDIA CUDA/TensorRT, Intel OpenVINO, Qualcomm QNN, Apple CoreML, and WebGPU.



- **[ExecuTorch (PyTorch Edge)](https://github.com)**  

  Official open-source PyTorch end-to-end solution for deploying generative AI and vision models natively onto resource-constrained mobile phones, microcontrollers, and edge NPUs.



- **[MLC LLM (Machine Learning Compilation)](https://github.com)**  

  Universal open-source ML compiler and high-performance deployment engine running LLMs natively across iOS, Android, WebGPU browsers, AMD/NVIDIA GPUs, and edge devices.



- **[Transformers.js (Hugging Face)](https://github.com)**  

  Open-source JavaScript library running transformer models directly inside web browsers and Node.js/Deno edge workers using ONNX Runtime Web and WebGPU with zero server roundtrips.



- **[WebLLM (MLC AI)](https://github.com)**  

  High-performance in-browser LLM inference engine bringing hardware-accelerated WebGPU model execution and OpenAI-compatible APIs directly to client-side web applications.



- **[OpenVINO Toolkit (Intel)](https://github.com)**  

  Open-source toolkit for optimizing and deploying deep learning and generative AI inference across edge CPUs, integrated GPUs, and Neural Processing Units (NPUs).



- **[MLX & MLX-LM (Apple)](https://github.com)**  

  Open-source array framework and LLM inference package engineered specifically for unified-memory Apple Silicon edge devices with native Metal acceleration.



- **[Candle (Hugging Face)](https://github.com)**  

  Minimalist, zero-Python-overhead ML inference framework written in Rust enabling lightweight, single-binary serverless and WebAssembly edge AI deployments.



- **[LocalAI](https://github.com)**  

  Self-hosted, community-driven drop-in replacement for OpenAI APIs supporting local text, image, audio, voice cloning, and embedding inference on consumer-grade CPUs and GPUs.



- **[Triton / KServe](https://github.com)**  

  CNCF standard open-source model inference platform on Kubernetes providing serverless scale-to-zero autoscaling, canary rollouts, and standardized V2 inference protocols.



- **[BentoML](https://github.com)**  

  Open-source model serving framework allowing AI teams to package models, custom pre/post-processing logic, and adaptive batching into production-ready OCI containers.



- **[LiteLLM](https://github.com)**  

  Open-source AI gateway and proxy server providing a unified OpenAI-compatible endpoint across self-hosted vLLM/Ollama edge nodes and cloud inference providers with automatic fallbacks.



- **[Text Embeddings Inference (TEI - Hugging Face)](https://github.com)**  

  Blazing-fast open-source inference toolkit written in Rust dedicated to serving text embedding, reranking, and sequence classification models at extreme concurrency.



### Additional Strong Open-Source Options



- **[whisper.cpp](https://github.com)** — High-performance C/C++ port of OpenAI's Whisper automatic speech recognition model for real-time offline edge voice transcription.

- **[ncnn (Tencent)](https://github.com)** — Ultra-lightweight, dependency-free neural network inference computing framework optimized specifically for mobile ARM CPUs and Vulkan GPUs.

- **[TFLite / LiteRT (Google AI Edge)](https://github.com)** — Google's next-generation on-device runtime for executing quantized neural networks across Android, iOS, and embedded Linux hardware.

- **[GPUStack](https://github.com)** — Open-source GPU cluster manager for orchestrating distributed LLM and diffusion inference across heterogeneous edge and on-premises worker nodes.

![Awesome Edge AI Inference Banner](assets/banner.svg)

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🚀 Awesome Edge AI Inference

## ⚡ Top Edge AI Inference Ecosystem: LLM/VLM Serving, On-Device Runtimes & Serverless GPU Platforms

**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  
*Focused on High-Throughput LLM & VLM Serving, Edge & On-Device Model Runtimes, Quantization Engines, Serverless GPU Inference & OpenAI-Compatible Gateways*  
**Last updated: December 2026**

This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Edge AI Inference**. These tools and runtimes enable ultra-low-latency, high-throughput execution of Large Language Models (LLMs), Vision-Language Models (VLMs), embeddings, and audio/diffusion models—spanning global Anycast edge PoPs, serverless GPU clouds, local workstations, mobile NPUs, and embedded edge hardware via quantization, PagedAttention, speculative decoding, and WebGPU/Metal/CUDA acceleration.

**Examples** include Cloudflare Workers AI, Baseten, Fireworks AI, Modal, Hugging Face Inference Endpoints, Together AI, Groq, Anyscale Endpoints, RunPod, and Replicate.

**Open-source emphasis**: This section is heavily expanded with major active projects for self-hosting, high-throughput GPU inference engines (`vLLM`, `SGLang`, `TensorRT-LLM`), lightweight edge/local runtimes (`Ollama`, `llama.cpp`, `MLC LLM`, `ExecuTorch`, `ONNX Runtime`, `MNN`), and multi-model inference gateways (`LiteLLM`) — ideal for AI infrastructure engineers, edge ML developers, MLOps teams, and full-stack AI builders.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)

## 📊 Sector Overview & Market Dynamics

The global **Edge AI** market is estimated at **$30B–$47B in 2026** (up from ~$25B–$36B in 2025), with dedicated edge AI processors and accelerators accounting for **$4.5B–$9.8B** as inference shifts from centralized data centers to on-device NPUs and distributed edge PoPs. The sector exhibits a **hybrid structure**: **concentrated at the top** among major silicon and cloud leaders (NVIDIA, Qualcomm, Apple, Cloudflare) for high-volume mobile, automotive, and edge-server workloads, while **moderately to highly fragmented** across ultra-low-power IoT, industrial sensors, and specialized inference runtimes where no single vendor dominates every power and latency envelope.

## ☁️ SaaS/Hosted Platforms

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

## 🛠️ Open-Source GitHub Projects

Sorted by GitHub_Stars (descending). Click any Stars_Badge to view the repository's stargazers.

- **[Ollama](https://github.com/ollama/ollama)** [![GitHub_Stars](https://img.shields.io/github/stars/ollama/ollama?style=social&color=white)](https://github.com/ollama/ollama/stargazers)  
  Developer-favorite local and edge LLM runtime bundling `llama.cpp` with a clean CLI, model registry, Modelfile packaging, and a drop-in local OpenAI-compatible REST API.

- **[llama.cpp](https://github.com/ggml-org/llama.cpp)** [![GitHub_Stars](https://img.shields.io/github/stars/ggml-org/llama.cpp?style=social&color=white)](https://github.com/ggml-org/llama.cpp/stargazers)  
  Foundational C/C++ open-source inference engine enabling pure CPU, Apple Metal, CUDA, Vulkan, and SYCL execution of quantized GGUF models on laptops, servers, and edge devices.

- **[vLLM](https://github.com/vllm-project/vllm)** [![GitHub_Stars](https://img.shields.io/github/stars/vllm-project/vllm?style=social&color=white)](https://github.com/vllm-project/vllm/stargazers)  
  Flagship high-throughput, memory-efficient open-source LLM and VLM inference and serving engine featuring PagedAttention, continuous batching, speculative decoding, and an OpenAI-compatible server.

- **[LiteLLM](https://github.com/BerriAI/litellm)** [![GitHub_Stars](https://img.shields.io/github/stars/BerriAI/litellm?style=social&color=white)](https://github.com/BerriAI/litellm/stargazers)  
  Open-source AI gateway and proxy server providing a unified OpenAI-compatible endpoint across self-hosted vLLM/Ollama edge nodes and cloud inference providers with automatic fallbacks.

- **[whisper.cpp](https://github.com/ggml-org/whisper.cpp)** [![GitHub_Stars](https://img.shields.io/github/stars/ggml-org/whisper.cpp?style=social&color=white)](https://github.com/ggml-org/whisper.cpp/stargazers)  
  High-performance C/C++ port of OpenAI's Whisper automatic speech recognition model for real-time offline edge voice transcription.

- **[LocalAI](https://github.com/mudler/LocalAI)** [![GitHub_Stars](https://img.shields.io/github/stars/mudler/LocalAI?style=social&color=white)](https://github.com/mudler/LocalAI/stargazers)  
  Self-hosted, community-driven drop-in replacement for OpenAI APIs supporting local text, image, audio, voice cloning, and embedding inference on consumer-grade CPUs and GPUs.

- **[SGLang](https://github.com/sgl-project/sglang)** [![GitHub_Stars](https://img.shields.io/github/stars/sgl-project/sglang?style=social&color=white)](https://github.com/sgl-project/sglang/stargazers)  
  Ultra-fast open-source serving framework for LLMs and VLMs featuring RadixAttention for automatic KV-cache reuse, zero-overhead CPU scheduling, and compressed finite-state machine structured outputs.

- **[MLX & MLX-LM (Apple)](https://github.com/ml-explore/mlx)** [![GitHub_Stars](https://img.shields.io/github/stars/ml-explore/mlx?style=social&color=white)](https://github.com/ml-explore/mlx/stargazers)  
  Open-source array framework and LLM inference package engineered specifically for unified-memory Apple Silicon edge devices with native Metal acceleration.

- **[llamafile](https://github.com/Mozilla-Ocho/llamafile)** [![GitHub_Stars](https://img.shields.io/github/stars/Mozilla-Ocho/llamafile?style=social&color=white)](https://github.com/Mozilla-Ocho/llamafile/stargazers)  
  Distribute and run LLMs with a single-file executable combining `llama.cpp` and Cosmopolitan Libc across macOS, Windows, Linux, and BSD without installation.

- **[ncnn (Tencent)](https://github.com/Tencent/ncnn)** [![GitHub_Stars](https://img.shields.io/github/stars/Tencent/ncnn?style=social&color=white)](https://github.com/Tencent/ncnn/stargazers)  
  Ultra-lightweight, dependency-free neural network inference computing framework optimized specifically for mobile ARM CPUs and Vulkan GPUs.

- **[MLC LLM (Machine Learning Compilation)](https://github.com/mlc-ai/mlc-llm)** [![GitHub_Stars](https://img.shields.io/github/stars/mlc-ai/mlc-llm?style=social&color=white)](https://github.com/mlc-ai/mlc-llm/stargazers)  
  Universal open-source ML compiler and high-performance deployment engine running LLMs natively across iOS, Android, WebGPU browsers, AMD/NVIDIA GPUs, and edge devices.

- **[Candle (Hugging Face)](https://github.com/huggingface/candle)** [![GitHub_Stars](https://img.shields.io/github/stars/huggingface/candle?style=social&color=white)](https://github.com/huggingface/candle/stargazers)  
  Minimalist, zero-Python-overhead ML inference framework written in Rust enabling lightweight, single-binary serverless and WebAssembly edge AI deployments.

- **[WebLLM (MLC AI)](https://github.com/mlc-ai/web-llm)** [![GitHub_Stars](https://img.shields.io/github/stars/mlc-ai/web-llm?style=social&color=white)](https://github.com/mlc-ai/web-llm/stargazers)  
  High-performance in-browser LLM inference engine bringing hardware-accelerated WebGPU model execution and OpenAI-compatible APIs directly to client-side web applications.

- **[MNN (Alibaba)](https://github.com/alibaba/MNN)** [![GitHub_Stars](https://img.shields.io/github/stars/alibaba/MNN?style=social&color=white)](https://github.com/alibaba/MNN/stargazers)  
  Blazing-fast, lightweight deep learning inference engine for mobile and embedded devices supporting quantized LLMs, multimodal models, and heterogeneous CPU/GPU/NPU execution.

- **[Transformers.js (Hugging Face)](https://github.com/huggingface/transformers.js)** [![GitHub_Stars](https://img.shields.io/github/stars/huggingface/transformers.js?style=social&color=white)](https://github.com/huggingface/transformers.js/stargazers)  
  Open-source JavaScript library running transformer models directly inside web browsers and Node.js/Deno edge workers using ONNX Runtime Web and WebGPU with zero server roundtrips.

- **[NVIDIA TensorRT-LLM](https://github.com/NVIDIA/TensorRT-LLM)** [![GitHub_Stars](https://img.shields.io/github/stars/NVIDIA/TensorRT-LLM?style=social&color=white)](https://github.com/NVIDIA/TensorRT-LLM/stargazers)  
  High-performance open-source library compiling and optimizing LLMs with FP8/INT4 quantization, in-flight batching, and custom CUDA kernels for maximum GPU throughput.

- **[OpenVINO Toolkit (Intel)](https://github.com/openvinotoolkit/openvino)** [![GitHub_Stars](https://img.shields.io/github/stars/openvinotoolkit/openvino?style=social&color=white)](https://github.com/openvinotoolkit/openvino/stargazers)  
  Open-source toolkit for optimizing and deploying deep learning and generative AI inference across edge CPUs, integrated GPUs, and Neural Processing Units (NPUs).

- **[KoboldCpp](https://github.com/LostRuins/koboldcpp)** [![GitHub_Stars](https://img.shields.io/github/stars/LostRuins/koboldcpp?style=social&color=white)](https://github.com/LostRuins/koboldcpp/stargazers)  
  Easy-to-use, single-executable AI text-generation software built on `llama.cpp` with a full web UI, OpenAI-compatible API, and hybrid CPU/GPU offloading.

- **[NVIDIA Triton Inference Server](https://github.com/triton-inference-server/server)** [![GitHub_Stars](https://img.shields.io/github/stars/triton-inference-server/server?style=social&color=white)](https://github.com/triton-inference-server/server/stargazers)  
  Enterprise open-source multi-framework inference serving software supporting TensorRT, PyTorch, ONNX Runtime, OpenVINO, and Python backends with dynamic batching and concurrent model execution.

- **[Text Generation Inference (TGI - Hugging Face)](https://github.com/huggingface/text-generation-inference)** [![GitHub_Stars](https://img.shields.io/github/stars/huggingface/text-generation-inference?style=social&color=white)](https://github.com/huggingface/text-generation-inference/stargazers)  
  Production-grade open-source Rust and Python toolkit for deploying and serving large language models with tensor parallelism, token streaming, and OpenTelemetry tracing.

- **[BentoML](https://github.com/bentoml/BentoML)** [![GitHub_Stars](https://img.shields.io/github/stars/bentoml/BentoML?style=social&color=white)](https://github.com/bentoml/BentoML/stargazers)  
  Open-source model serving framework allowing AI teams to package models, custom pre/post-processing logic, and adaptive batching into production-ready OCI containers.

- **[KServe](https://github.com/kserve/kserve)** [![GitHub_Stars](https://img.shields.io/github/stars/kserve/kserve?style=social&color=white)](https://github.com/kserve/kserve/stargazers)  
  CNCF standard open-source model inference platform on Kubernetes providing serverless scale-to-zero autoscaling, canary rollouts, and standardized V2 inference protocols.

- **[GPUStack](https://github.com/gpustack/gpustack)** [![GitHub_Stars](https://img.shields.io/github/stars/gpustack/gpustack?style=social&color=white)](https://github.com/gpustack/gpustack/stargazers)  
  Open-source GPU cluster manager for orchestrating distributed LLM and diffusion inference across heterogeneous edge and on-premises worker nodes.

- **[ExecuTorch (PyTorch Edge)](https://github.com/pytorch/executorch)** [![GitHub_Stars](https://img.shields.io/github/stars/pytorch/executorch?style=social&color=white)](https://github.com/pytorch/executorch/stargazers)  
  Official open-source PyTorch end-to-end solution for deploying generative AI and vision models natively onto resource-constrained mobile phones, microcontrollers, and edge NPUs.

- **[Text Embeddings Inference (TEI - Hugging Face)](https://github.com/huggingface/text-embeddings-inference)** [![GitHub_Stars](https://img.shields.io/github/stars/huggingface/text-embeddings-inference?style=social&color=white)](https://github.com/huggingface/text-embeddings-inference/stargazers)  
  Blazing-fast open-source inference toolkit written in Rust dedicated to serving text embedding, reranking, and sequence classification models at extreme concurrency.

- **[ExLlamaV2](https://github.com/turboderp-org/exllamav2)** [![GitHub_Stars](https://img.shields.io/github/stars/turboderp-org/exllamav2?style=social&color=white)](https://github.com/turboderp-org/exllamav2/stargazers)  
  Fast inference library for running quantized local LLMs on consumer NVIDIA GPUs using EXL2 variable-bitrate quantization.

- **[LiteRT / TFLite (Google AI Edge)](https://github.com/google-ai-edge/LiteRT)** [![GitHub_Stars](https://img.shields.io/github/stars/google-ai-edge/LiteRT?style=social&color=white)](https://github.com/google-ai-edge/LiteRT/stargazers)  
  Google's next-generation on-device runtime for executing quantized neural networks across Android, iOS, and embedded Linux hardware.

- **[ONNX Runtime (Microsoft)](https://github.com/microsoft/onnxruntime)** [![GitHub_Stars](https://img.shields.io/github/stars/microsoft/onnxruntime?style=social&color=white)](https://github.com/microsoft/onnxruntime/stargazers)  
  Cross-platform, high-performance open-source ML inference accelerator supporting hardware execution providers across NVIDIA CUDA/TensorRT, Intel OpenVINO, Qualcomm QNN, Apple CoreML, and WebGPU.

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Edge-AI-Inference&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Edge-AI-Inference&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome Edge AI Inference**! 🙏

If you find this curated list helpful, please consider:
- ⭐ **Starring** the repository to help others discover it
- 🍴 **Forking** and contributing new edge AI tools or benchmarks
- 📢 **Sharing** it with your AI engineering & MLOps community

☕ **Buy me a coffee / Sponsor:** [GitHub Sponsors — @ishandutta2007](https://github.com/sponsors/ishandutta2007)

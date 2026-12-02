# Deniz Eryılmaz

### Applied AI & Machine Learning Engineer

**AI systems engineering · Computer vision · Inference infrastructure**

I build AI systems for real-world engineering problems, from resource-aware model execution to multimodal applications and enterprise automation. My background is in industrial computer vision, real-time image processing, edge inference and software engineering.

[![Website](https://img.shields.io/badge/Website-denizeryilmaz.com.tr-24292f?style=flat-square)](https://denizeryilmaz.com.tr)
[![Focus](https://img.shields.io/badge/Focus-Applied%20AI-0e7490?style=flat-square)](#engineering-focus)
[![Research](https://img.shields.io/badge/Research-Neuro--symbolic%20AI-635b9b?style=flat-square)](#research)

---

## Selected work

### [GPUFlow ↗](https://github.com/DenizEryilmaz/GPUFlow)

`AI infrastructure` · `Python` · `Active development`

A resource-aware orchestration library for heterogeneous AI inference on constrained, single-GPU hosts. It separates task dependencies from execution order and provides scheduling policies, model lifecycle management, resource admission, checkpoints and telemetry.

**Engineering focus:** GPU/RAM constraints, scheduling trade-offs, failure recovery and reproducible performance analysis.

[Source code](https://github.com/DenizEryilmaz/GPUFlow) · [Examples](https://github.com/DenizEryilmaz/GPUFlow/tree/main/examples)

### [ShortsFlow ↗](https://github.com/DenizEryilmaz/ShortsFlow)

`Multimodal AI` · `FastAPI` · `React` · `Active development`

A local-first production studio that turns stories into complete multi-scene videos through LLM, TTS, image and video inference pipelines. Built on GPUFlow orchestration, with persistent jobs, storyboard editing, media assembly and a GPU-free demo mode.

**Engineering focus:** reliable multi-engine pipelines under consumer hardware constraints, not just single-clip generation.

[Source code](https://github.com/DenizEryilmaz/ShortsFlow) · [Documentation](https://github.com/DenizEryilmaz/ShortsFlow/tree/main/docs) · [Benchmark report](https://github.com/DenizEryilmaz/ShortsFlow/blob/main/benchmarks/reports/scheduler-comparison.md)

---

## AI systems architecture

A modular portfolio spanning infrastructure, specialized AI applications and enterprise automation.

![Flow ecosystem architecture: AgentFlow consumes DocFlow; DocFlow optionally uses GPUFlow for local inference; ShortsFlow uses GPUFlow. GPUFlow and ShortsFlow are public, DocFlow and AgentFlow are planned.](./assets/flow-architecture.svg)

### On the roadmap

| Project | Direction |
| :--- | :--- |
| **DocFlow** | Layout-aware document intelligence: OCR, VLM, hybrid retrieval, grounded RAG and citation evaluation. Optional GPUFlow integration for local batch inference. |
| **AgentFlow** | Enterprise AI automation: stateful agents, MCP, ERP integration, authorization and human-approved actions. Consumes DocFlow through a service interface. |

Each component is intended to remain independently usable. Observability, reproducible benchmarks and failure analysis are part of the engineering process, rather than separate products. The published scheduler comparisons are simulations, not evidence of real GPU speedup.

---

## Engineering focus

| Domain | Technologies and methods |
| :--- | :--- |
| **AI & ML** | PyTorch, TensorFlow, model evaluation, anomaly detection, explainable ML |
| **Computer vision** | OpenCV, object detection, segmentation, industrial inspection, real-time vision |
| **AI systems** | Local inference, ONNX, TensorRT, LLM integration, RAG, resource orchestration |
| **Software engineering** | Python, FastAPI, REST, PostgreSQL, SQL, React |
| **Deployment** | Linux, Docker, Git, edge devices |

## Research

Neuro-symbolic AI · Explainable machine learning · Computational decision modeling · Reproducible experiments

---

<details>
<summary><strong>Türkçe profil özeti</strong></summary>

Bilgisayar mühendisliği mezunuyum. Uygulamalı yapay zekâ, makine öğrenmesi, endüstriyel bilgisayarlı görü ve gerçek zamanlı sistemler üzerine çalışıyorum. Açık kaynak projelerimde modelleri yalnızca kullanmaya değil, sınırlı kaynaklarla güvenilir ve ölçülebilir biçimde çalıştırmaya odaklanıyorum.

**GPUFlow**, genel amaçlı inference orkestrasyonu ve kaynak yönetimi altyapısıdır. **ShortsFlow**, bu altyapıyı yerel çok modlu video üretiminde kullanır. Planlanan **DocFlow**, belge istihbaratı ve RAG sistemlerine; **AgentFlow** ise DocFlow'dan faydalanan kurumsal AI otomasyonu ve güvenli araç kullanımına odaklanmaktadır.

Akademik ilgi alanlarım nöro-sembolik yapay zekâ, açıklanabilir makine öğrenmesi ve hesaplamalı karar modellemesidir.

</details>

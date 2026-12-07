# Deniz Eryılmaz

**Applied AI & Machine Learning Engineer**

I build AI systems for local inference on memory-constrained hardware, multimodal video, document intelligence, and human-reviewed ERP workflows. My background is in industrial computer vision, real-time image processing, and edge inference.

[Website](https://denizeryilmaz.com.tr) · [Open-source projects](#open-source-projects) · [Research](#research) · [Türkçe](#türkçe)

## Open-source projects

### GPUFlow · Local inference orchestration

A dependency-free Python library that schedules task graphs on a single GPU. It manages RAM and VRAM budgets, keeps track of resident models, and resumes from verified stage outputs.

In the standalone **24-task scheduler simulation**, the resource-aware policy reduced model switches from **23 to 2**. [Repository](https://github.com/DenizEryilmaz/GPUFlow) · [v0.3.0 release](https://github.com/DenizEryilmaz/GPUFlow/releases/tag/v0.3.0) · [Example and results](https://github.com/DenizEryilmaz/GPUFlow#standalone-example)

### ShortsFlow · Local AI video studio

Turns stories into multi-scene videos with a visual storyboard, local narration, synchronized captions, and video export. GPUFlow schedules rendering tasks and reuses completed stages. A GPU-free demo mode is available.

A two-scene test on an **RTX 5060 (8 GB)** completed a hybrid render using FFmpeg camera motion for one scene and LTX-Video for the other. [Repository](https://github.com/DenizEryilmaz/ShortsFlow) · [Interface preview](https://github.com/DenizEryilmaz/ShortsFlow#interface-preview) · [GPU test report](https://github.com/DenizEryilmaz/ShortsFlow/blob/main/benchmarks/reports/rtx-5060-smoke.md)

### DocFlow · Local document preparation

Converts PDFs and images into reusable document packages with text, tables, reading order, page coordinates, and quality flags. PyMuPDF handles native PDFs, and Docling adds layout analysis and OCR. Its optional GPUFlow adapter schedules CPU preflight, Docling OCR, and packaging as a task graph with RAM and VRAM budgets. It manages model loading and unloading and can resume from verified stage checkpoints.

The native extraction baseline achieved **0.846 mean token F1** and **0.944 Turkish diacritic recall** on **180 OCRTurk pages**. [Repository](https://github.com/DenizEryilmaz/DocFlow) · [Benchmark](https://github.com/DenizEryilmaz/DocFlow/blob/main/benchmarks/runs/external_ocrturk/summary.json) · [GPUFlow adapter](https://github.com/DenizEryilmaz/DocFlow/blob/main/src/docflow/integrations/gpuflow_adapter.py)

### RagFlow · Local retrieval and cited answers

Imports DocFlow packages over HTTP and searches them with revision-aware hybrid retrieval. Results link back to quoted text and the original page, with coordinates when available. The default retrieval and extractive answer modes run on CPU. Optional neural retrieval can use CUDA, and Ollama can generate local answers on GPU or CPU.

The cross-service contract test covers package sync, revision filtering, and citation previews. [Repository](https://github.com/DenizEryilmaz/RagFlow) · [Quick start](https://github.com/DenizEryilmaz/RagFlow/blob/main/docs/quick-start.md) · [Contract test](https://github.com/DenizEryilmaz/RagFlow/blob/main/tests/contract/test_agentflow_consumer.py)

### AgentFlow · Evidence-grounded ERP workflows

Analyzes company-scoped Odoo records alongside revision-pinned contracts and policies. It drafts follow-ups for collections, vendor bill discrepancies, and sales policy checks. An ERP write requires one person to submit the proposal and a different authorized person to approve it.

The integration test covers document ingestion, cited recommendations, and approved execution against an Odoo emulator. [Repository](https://github.com/DenizEryilmaz/AgentFlow) · [Approval workflow](https://github.com/DenizEryilmaz/AgentFlow#the-approval-gate) · [Integration test](https://github.com/DenizEryilmaz/AgentFlow/blob/main/tests/integration/test_full_stack_docflow_ragflow_agentflow.py)

## How the projects connect

![GPUFlow schedules ShortsFlow renders, can schedule DocFlow batches, and runs AgentFlow's playbook task graph with simulated resource budgets. DocFlow supplies document packages to RagFlow. AgentFlow uses DocFlow for document ingestion and RagFlow for citations.](./assets/flow-architecture-map.svg)

AgentFlow integrates with DocFlow and RagFlow over HTTP. Its GPUFlow task graph uses a simulated RAM and VRAM budget and records checkpoints and scheduling traces. [Document integration](https://github.com/DenizEryilmaz/AgentFlow/blob/main/src/agentflow/bridge/ingest_bridge.py) · [GPUFlow integration](https://github.com/DenizEryilmaz/AgentFlow/blob/main/src/agentflow/orchestration/gpuflow_adapters.py)

## Research

**Neurosymbolic modeling of mixed-gamble decisions.** A frozen drift-diffusion model and a bounded neural correction predict four ordered responses to risky offers. Across five fits on different data splits, the combined score showed **94.79% sign agreement** on the same 864 recorded trials. The neural correction showed **67.59%**. This compares the stability of the two scores across fits. [Study and figures](https://github.com/DenizEryilmaz/Neurosymbolic-Mixed-Gamble-Modeling#explanation-stability)

## Engineering focus

- **AI systems** · Local inference, model scheduling, GPU memory, checkpoint recovery, and telemetry
- **Computer vision** · Industrial inspection, real-time image processing, and edge deployment
- **Applied ML** · Model evaluation, explainable ML, and reproducible experiments

## Türkçe

Bilgisayar mühendisliği mezunuyum. Uygulamalı yapay zekâ, endüstriyel bilgisayarlı görü ve gerçek zamanlı görüntü işleme üzerine çalışıyorum. Geliştirdiğim açık kaynak projelerde modelleri sınırlı donanımda çalıştırmaya, iş akışlarını ölçmeye ve kesintiden sonra sürdürebilmeye odaklanıyorum.

**GPUFlow** tek GPU’da çıkarım görevlerini yönetiyor. **ShortsFlow** bu altyapıyla yerelde video üretiyor. **DocFlow** belgeleri aramaya hazırlıyor. İsteğe bağlı GPUFlow adaptörü, belge işleme adımlarını RAM ve VRAM bütçelerine göre zamanlıyor. **RagFlow** ilgili metni bulup alıntıları kaynak sayfaya bağlıyor ve Ollama ile GPU veya CPU üzerinde yerel yanıt üretebiliyor.

**AgentFlow**, Odoo kayıtlarını sözleşme ve politika alıntılarıyla birlikte değerlendirip işlem taslağı hazırlıyor. ERP’ye yazmadan önce öneriyi sunan kişiden ayrı bir yetkilinin onayı gerekiyor.

Araştırmalarımda nöro-sembolik modellerin kararlarını ve açıklamalarının farklı eğitim koşullarındaki tutarlılığını inceliyorum.

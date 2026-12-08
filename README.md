# Deniz Eryılmaz

**Applied AI & Machine Learning Engineer**

I build local AI systems for memory-constrained hardware, with a background in industrial computer vision and edge inference.

[Website](https://denizeryilmaz.com.tr) · [Projects](#projects) · [Research](#research) · [Türkçe](#türkçe)

## Projects

<table width="100%">
<tr>
<td width="50%" valign="top">
<a href="https://github.com/DenizEryilmaz/ShortsFlow#interface-preview"><img src="https://raw.githubusercontent.com/DenizEryilmaz/ShortsFlow/c8af262d24d1bd8d8e463ee55ad918d72b61fa84/docs/screenshots/episode-storyboard.png" alt="ShortsFlow episode workspace with a visual storyboard and per-scene rendering stages" width="100%"></a>
<p><strong><a href="https://github.com/DenizEryilmaz/ShortsFlow">ShortsFlow</a></strong><br>
Local AI video studio with storyboarding, narration, captions, and a GPU-free demo.</p>
<a href="https://github.com/DenizEryilmaz/ShortsFlow/blob/main/benchmarks/reports/rtx-5060-smoke.md">Two-scene RTX 5060 test</a>
</td>
<td width="50%" valign="top">
<a href="https://github.com/DenizEryilmaz/AgentFlow#quick-start"><img src="./assets/agentflow-demo-console.png" alt="AgentFlow operator console running with demo data" width="100%"></a>
<p><strong><a href="https://github.com/DenizEryilmaz/AgentFlow">AgentFlow</a></strong><br>
Odoo assistant that drafts actions from cited evidence and requires a separate human approver.</p>
<a href="https://github.com/DenizEryilmaz/AgentFlow#the-approval-gate">Approval workflow</a>
</td>
</tr>
</table>

### Inference and document tools

- **[GPUFlow](https://github.com/DenizEryilmaz/GPUFlow)** — Schedules local inference on one GPU and resumes from verified checkpoints. [23 → 2 model switches in simulation](https://github.com/DenizEryilmaz/GPUFlow#standalone-example)
- **[DocFlow](https://github.com/DenizEryilmaz/DocFlow)** — Turns PDFs and scans into structured text, tables, and page coordinates. [0.846 token F1 on 180 OCRTurk pages](https://github.com/DenizEryilmaz/DocFlow/blob/main/benchmarks/runs/external_ocrturk/summary.json)
- **[RagFlow](https://github.com/DenizEryilmaz/RagFlow)** — Searches document revisions and returns page-level citations. [Local demo and Ollama setup](https://github.com/DenizEryilmaz/RagFlow/blob/main/docs/quick-start.md)

<details>
<summary><strong>Architecture and engineering details</strong></summary>

![GPUFlow schedules ShortsFlow renders and can schedule DocFlow batch jobs. DocFlow supplies document packages to RagFlow. AgentFlow uses DocFlow for ingestion, RagFlow for citations, and GPUFlow for a playbook task graph with simulated resource budgets.](./assets/flow-project-map.svg)

- **GPUFlow** tracks RAM, VRAM, and model residency on a single host. [v0.3.0 release](https://github.com/DenizEryilmaz/GPUFlow/releases/tag/v0.3.0)
- **DocFlow** uses PyMuPDF for native extraction and Docling for layout analysis and OCR. Its optional GPUFlow adapter schedules batch stages. PyMuPDF reached 0.944 Turkish diacritic recall on the same OCRTurk corpus. [GPUFlow adapter](https://github.com/DenizEryilmaz/DocFlow/blob/main/src/docflow/integrations/gpuflow_adapter.py)
- **RagFlow** runs retrieval and extractive answers on CPU by default. Neural retrieval can use CUDA, and answer generation can run locally through Ollama. [Cross-service test](https://github.com/DenizEryilmaz/RagFlow/blob/main/tests/contract/test_agentflow_consumer.py)
- **AgentFlow** uses DocFlow and RagFlow over HTTP. Its GPUFlow task graph records checkpoints and traces under simulated RAM and VRAM budgets. [Orchestration code](https://github.com/DenizEryilmaz/AgentFlow/blob/main/src/agentflow/orchestration/gpuflow_adapters.py) · [Integration test](https://github.com/DenizEryilmaz/AgentFlow/blob/main/tests/integration/test_full_stack_docflow_ragflow_agentflow.py)

</details>

## Research

**Neurosymbolic modeling of mixed-gamble decisions.** Across five fits on different data splits, the combined cognitive and neural score agreed in sign on **94.79%** of trials. The neural correction agreed on **67.59%**. [Study and evaluation](https://github.com/DenizEryilmaz/Neurosymbolic-Mixed-Gamble-Modeling#explanation-stability)

[![Sign agreement across data splits and across training seeds on a fixed split, comparing the combined decision score with the neural correction](https://raw.githubusercontent.com/DenizEryilmaz/Neurosymbolic-Mixed-Gamble-Modeling/46f63e3b5f5f6c53eaa49c5a2da3f53cbc6bed08/assets/sign-agreement.png)](https://github.com/DenizEryilmaz/Neurosymbolic-Mixed-Gamble-Modeling#explanation-stability)

## Türkçe

Bilgisayar mühendisliği mezunuyum. Endüstriyel bilgisayarlı görü, gerçek zamanlı görüntü işleme ve uç cihazlarda çıkarım deneyimim var. Açık kaynak projelerim tek GPU’da çıkarım, yerel video üretimi, kaynak gösteren belge araması ve insan onaylı ERP iş akışlarını kapsıyor. Araştırmalarımda nöro-sembolik karar modellerinin açıklama tutarlılığını inceliyorum.

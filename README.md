<h1 align="center">Nevil Nandasana</h1>

<p align="center"><strong>AI Systems · Backend Engineering · Android</strong></p>

<p align="center">
  <a href="https://nevilnandasana-p1.vercel.app"><strong>Explore my portfolio ↗</strong></a>
  ·
  <a href="#selected-projects">Browse selected projects ↓</a>
</p>

I build AI tools, backend services, and Android apps. My projects use benchmarks to answer practical questions about accuracy, false positives, and latency.

## Selected projects

### [CodeReviewer](https://github.com/Nevil-Nandasana/CodeReviewer) · AI-assisted pull request review

Combines Python AST data-flow analysis with language-model review. A background worker processes GitHub pull requests and posts findings inline on changed lines.

> **Benchmark result** · The static-analysis engine reached **81.1% F1** on the 200-case test split and flagged **0 of 120 clean control cases**. The full benchmark includes 240 cases.

`Python` `FastAPI` `Celery` `Redis` `PostgreSQL` `React`

### [StreamBench](https://github.com/Nevil-Nandasana/StreamBench) · Real-time speech infrastructure

Streams audio over WebSockets, detects speech, and runs transcription through a bounded inference queue. The evaluation harness reports word error rate, real-time factor, and p50/p95 latency.

`Python` `FastAPI` `WebSockets` `Docker`

### [Live Lens](https://github.com/Nevil-Nandasana/Live-Lens) · Native Android photo app

A Kotlin app with camera capture, a photo gallery, and a map view, backed by local Room storage.

`Kotlin` `Android` `Room`

### [Digital Twin AI Orchestration System](https://github.com/Nevil-Nandasana/DigitalTwinAIOrchestrationSystem) · AI workflow orchestration

Runs dependency-aware tasks with model-provider fallback, budget controls, and a Next.js dashboard that shows workflow state.

`Python` `FastAPI` `Next.js` `Docker`

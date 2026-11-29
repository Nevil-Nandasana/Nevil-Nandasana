# ![Nevil Nandasana — AI systems, backend engineering and Android](./assets/nevil.svg)

I build tools that review code, transcribe speech, and coordinate AI workflows. When I build a code reviewer, I count how often it flags safe code. When I build a speech service, I measure the wait between the last word and the transcript.

[Selected projects](#selected-projects) &nbsp;·&nbsp; [CodeReviewer benchmark](https://github.com/Nevil-Nandasana/CodeReviewer/blob/main/evaluation/results/report.md) &nbsp;·&nbsp; [All repositories](https://github.com/Nevil-Nandasana?tab=repositories)

## Selected projects

### [CodeReviewer](https://github.com/Nevil-Nandasana/CodeReviewer) · AI-assisted pull request review

I built a GitHub app that traces how data moves through Python code and pairs that analysis with a language-model review. A background worker posts findings on the lines a developer changed.

The static-analysis engine reached **81.1% F1** on the **200-case test split** of a 240-case benchmark. It flagged **0 of 120 clean cases**, including 40 examples designed to look suspicious.

[![Static-analysis results on the test split. Precision 88.2%, recall 75.0%, F1 81.1%.](./assets/benchmark.svg)](https://github.com/Nevil-Nandasana/CodeReviewer/blob/main/evaluation/results/report.md)

`Python` `FastAPI` `Celery` `Redis` `PostgreSQL` `React`

### [StreamBench](https://github.com/Nevil-Nandasana/StreamBench) · Real-time speech transcription

Audio arrives over a WebSocket while a separate worker transcribes it. A bounded queue limits how much work can back up. My evaluation harness measures word error rate, processing time relative to audio length, and median and p95 latency.

`Python` `FastAPI` `WebSockets` `Docker`

### [Digital Twin AI Orchestration System](https://github.com/Nevil-Nandasana/DigitalTwinAIOrchestrationSystem) · AI workflow orchestration

A task can start as soon as its dependencies finish. The engine can switch model providers when one times out, enforce a run budget, and show each task's state in a Next.js dashboard.

`Python` `FastAPI` `Next.js` `Docker`

### [Live Lens](https://github.com/Nevil-Nandasana/Live-Lens) · Native Android photography

A Kotlin camera app for revisiting photos by place. Capture a shot, browse the gallery, or find it on the map. Room keeps the photo records on the device.

`Kotlin` `Android` `Room`

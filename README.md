# ![Nevil Nandasana — AI systems, backend engineering and Android](./assets/nevil.svg)

I build AI systems, backend services, and mobile apps. My projects range from streaming speech recognition to distributed event processing. I use benchmarks to check where an implementation spends its time and whether an optimization changes the result.

[**Explore my portfolio ↗**](https://nevilnandasana.pages.dev/) &nbsp;·&nbsp; [Selected projects](#selected-projects) &nbsp;·&nbsp; [More projects](#more-projects) &nbsp;·&nbsp; [Public repositories](https://github.com/Nevil-Nandasana?tab=repositories)

## Selected projects

### Grahvani · Cross-platform astrology app

Grahvani calculates birth charts with an ephemeris engine and streams interpretations that draw on passages retrieved from a reference library. The Flutter app caches charts locally so users can revisit them offline.

In an internal benchmark, median solar-return calculation time fell from **206.3 ms to 42.3 ms** after moving full chart generation out of the search loop. The resulting chart fields matched across all nine comparisons.

![Grahvani internal benchmark. Median solar-return calculation fell from 206.3 ms to 42.3 ms, a 79.5% reduction.](./assets/benchmark.svg)

`Flutter` `Python` `FastAPI` `PostgreSQL` `pgvector` `Redis` · Private repository

### [StreamBench](https://github.com/Nevil-Nandasana/StreamBench) · Real-time speech transcription

Audio arrives over a WebSocket while a separate worker transcribes it. A bounded queue limits how much work can back up. My evaluation harness measures word error rate, processing time relative to audio length, and median and p95 latency.

`Python` `FastAPI` `WebSockets` `Docker`

### [Digital Twin AI Orchestration System](https://github.com/Nevil-Nandasana/DigitalTwinAIOrchestrationSystem) · AI workflow orchestration

A task can start as soon as its dependencies finish. The engine can switch model providers when one times out, enforce a run budget, and show each task's state in a Next.js dashboard.

`Python` `FastAPI` `Next.js` `Docker`

### [Live Lens](https://github.com/Nevil-Nandasana/Live-Lens) · Native Android photography

A Kotlin camera app for revisiting photos by place. Capture a shot, browse the gallery, or find it on the map. Room keeps the photo records on the device.

`Kotlin` `Android` `Room`

## More projects

Source code for these projects is in private repositories.

- **LearWise** · A language-learning platform with a configurable curriculum, local Whisper transcription, and grading that can handle multiple-choice questions without an external model. `FastAPI` `PostgreSQL` `React`
- **Cloud FinOps Intelligence Platform** · Normalizes AWS and Google Cloud billing data so teams can compare spending, detect anomalies, and forecast costs from one dashboard. `Python` `AWS` `Google Cloud` `React`
- **Distributed Message Broker** · A Kafka-inspired Java broker with partitioned append-only logs, leader election, follower replication, and consumer groups. `Java` `Spring Boot` `PostgreSQL`
- **FocusLock** · A desktop focus tool that checks whether current activity aligns with the task the user set. It combines rules and a classifier, and tracks each focus session with a state machine. `Python` `Flask` `Flutter` `SQLite`

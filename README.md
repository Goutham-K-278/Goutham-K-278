<div align="center">
  <img src="./assets/header.svg" alt="Goutham K - Backend, Cloud and AI Systems" width="100%" />
</div>

<p align="center">
  <a href="https://www.linkedin.com/in/goutham-k-19456a2b9/">LinkedIn</a> &nbsp;·&nbsp;
  <a href="mailto:gouthamkamal27@gmail.com">gouthamkamal27@gmail.com</a> &nbsp;·&nbsp;
  Chennai, India
</p>

### Systems architecture

<div align="center">
  <img src="./assets/systems-map.svg" alt="Goutham K Systems Architecture Map" width="100%" />
</div>

### Featured build · 01 Kuro

[**Kuro**](https://github.com/Goutham-K-278/Kuro) is a local-first, agentic voice desktop assistant built around an async 4-stage pipeline (`wake word -> STT -> LLM intent parsing -> parallel TTS + OS action`).

<div align="center">
  <img src="./assets/kuro-demo.gif" alt="Kuro voice assistant demo typing binary search code into Notepad" width="88%" />
</div>

- **Dual-LLM resilience:** Routes requests through **Groq** with 30s health pings and fails over automatically to local **Gemma 4** on **Ollama** when offline or rate-limited.
- **On-device speech & memory:** Delivers **~100ms** first-word TTS locally via **Kokoro-ONNX**, transcribes with **Distil-Whisper**, cuts VRAM with **TFLite**, and persists long-term conversation context in **ChromaDB** RAG memory.
- **Desktop automation:** Controls Windows apps (Notepad, WhatsApp, Spotify, system tools) using **pywinauto** and **Florence-2** visual grounding.

`Python · FastAPI · WebSockets · ChromaDB · Groq · Ollama · Distil-Whisper · Kokoro-ONNX · Florence-2 · pywinauto`

### Selected builds

| # | Project | Domain | Engineering proof |
| :--- | :--- | :--- | :--- |
| **01** | [**Kuro**](https://github.com/Goutham-K-278/Kuro) | AI Systems | Async 4-stage voice pipeline, **~100ms** on-device TTS (Kokoro-ONNX), ChromaDB RAG, and Groq / local Ollama failover. |
| **02** | [**Conveyor**](https://github.com/Goutham-K-278/Conveyor) | Backend / Distributed | Fixed a post-commit race failing **~60%** of jobs under load; **~10 jobs/s**, p95 **4.5s**, **>95%** success at 50 concurrent users (k6). |
| **03** | [**OmniStream**](https://github.com/Goutham-K-278/OmniStream) | Cloud / SRE | Provisioned HA **AWS EKS** via Terraform with GitHub Actions CI/CD, Helm Prometheus/Grafana, and **16.7K events/s** burst ingestion. |
| **04** | [**KAZU**](https://github.com/Goutham-K-278/KAZU) | Desktop / Python | Open-source multi-agent workspace running Claude, ChatGPT, and Gemini side-by-side in isolated Spaces across Win/Mac/Linux (**20+ stars**). |
| **05** | [**AgroSense**](https://github.com/Goutham-K-278/AgroSense) | ML + IoT | MobileNetV2 trained on **13K** crop images (**71.5%** val acc., **0.65** macro-F1), ESP32 to Firebase telemetry, bilingual Tamil/English UI, and GCP CI/CD. |

<details>
<summary><b>02 · Conveyor demo & architecture</b> (Spring Boot · Redis · PostgreSQL · k6)</summary>

<br />

<div align="center">
  <img src="./assets/conveyor-demo.gif" alt="Conveyor distributed job processing batch demo" width="88%" />
</div>

- **Fault-tolerant async queue:** Spring Boot API dispatching image jobs (thumbnails, compression, EXIF) across **3 Redis workers** with JWT auth and Flyway migrations across 6 Docker Compose services.
- **Zero duplicate execution:** Enforces a two-layer claim guard (**Redis lock + conditional PostgreSQL update**) plus a **30s reaper** that requeues stuck jobs, retries failures, and routes poison messages to a **dead-letter queue** after 3 attempts.
- **Load-verified fix:** Eliminated a job-queued-before-DB-commit race (~60% failure rate under load) via a post-commit hook; validated with **k6** at 50 VUs (`~10 jobs/s`, `p95 4.5s`, `>95%` success).

</details>

<details>
<summary><b>03 · OmniStream demo & architecture</b> (AWS EKS · Terraform · GitHub Actions · Prometheus / Grafana)</summary>

<br />

<div align="center">
  <img src="./assets/omnistream-demo.gif" alt="OmniStream stress test, live metrics, and Grafana Prometheus demo" width="88%" />
</div>

- **Infrastructure as Code:** Provisioned a highly available **AWS EKS** cluster via **Terraform** and scaled node capacity to prevent pod evictions under burst load.
- **Real-time telemetry & stress testing:** Built a live telemetry and log ingestion dashboard handling **10,000 events + 9,950 logs in 597ms** (`16,750 events/s`, `100%` success) with multi-source tracking and log filtering.
- **Automated delivery & observability:** Wired **GitHub Actions + Docker Hub** CI/CD pipelines and **Helm**-managed **Prometheus / Grafana** monitoring for real-time cluster visibility.

</details>

<details>
<summary><b>04 · KAZU architecture</b> (Python · QtWebEngine · Multi-Agent Workspace · 20+ stars)</summary>

<br />

<!-- Drop assets/kazu-demo.gif into your repo and uncomment the block below:
<div align="center">
  <img src="./assets/kazu-demo.gif" alt="KAZU multi-agent desktop workspace demo" width="88%" />
</div>
-->

- **Isolated multi-agent Spaces:** Runs Claude, ChatGPT, Gemini, and custom web tools side-by-side in isolated sessions with a Command Palette (`Ctrl+K`) and Draft Composer (`Ctrl+Shift+B`).
- **Clean architecture & low overhead:** Isolates `QtWebEngine` strictly to the UI engine layer with zero Qt imports in domain logic, plus an activity-aware `Hidden-Active` tier with last-frame snapshots.
- **Cross-platform packaging:** Shipped as native windowless builds for Windows (`.exe`), macOS (`.dmg`), and Linux (`.deb`).

</details>

<details>
<summary><b>05 · AgroSense demo & architecture</b> (TensorFlow · ESP32 · Firebase · GCP CI/CD)</summary>

<br />

<div align="center">
  <img src="./assets/agrosense-demo.gif" alt="AgroSense soil telemetry, crop disease detection, and Tamil UI demo" width="88%" />
</div>

- **Edge-to-cloud telemetry:** ESP32 sensor network streaming live soil moisture, temperature, and NPK readings to **Firebase Realtime Database** with a rule-based deficiency alert engine.
- **Computer vision & tabular ML:** **MobileNetV2** crop-disease classifier trained on **13K images** (**71.5%** val acc., **0.65** macro-F1) with test-time augmentation, paired with a **Random Forest** crop recommender.
- **Farmer-first bilingual UI & MLOps:** Full **Tamil / English** interface with district-level weather and crop suitability for Tamil Nadu, deployed via **Docker + GitHub Actions** CI/CD to a **GCP VM**.

</details>

### Core stack

| Layer | Tools |
| :--- | :--- |
| **Backend & Data** | Java, Python, Spring Boot, FastAPI, REST, WebSockets, JWT, PostgreSQL, Redis, Flyway, ChromaDB, Firebase |
| **Cloud & DevOps** | AWS (EKS, EC2, ALB, ASG, S3, VPC), GCP, Terraform, Kubernetes, Docker, Jenkins, GitHub Actions, Helm, Prometheus, Grafana |
| **AI & Inference** | TensorFlow, TFLite, ONNX, RAG, Groq, Ollama, Distil-Whisper, Kokoro-ONNX, Florence-2 |

<details>
<summary><b>Experience, certifications & leadership</b></summary>

<br />

**Experience**
- **Alpha Innovation** · DevOps Intern *(Remote, Dec 2025 - Feb 2026)*: Built Jenkins CI/CD pipelines testing and pushing build-tagged Docker images to Docker Hub; containerized a full-stack app with multi-stage builds, Docker Compose, and Jenkins in Docker-in-Docker.
- **Nullclass** · Cloud Engineer Intern *(Remote, Jun 2025 - Jul 2025)*: Deployed Evershop (Node.js, PostgreSQL) on AWS EC2 with PM2 and launch-template user-data scripts; configured an ALB with `/health` checks and a multi-AZ Auto Scaling Group (min 1, max 2).
- **i6 Techlabs** · Embedded & IoT Intern *(Nov 2024 - Dec 2024)*: Engineered a dual-motor Arduino Uno + L298N H-Bridge drive with PWM speed control (0-255) in C/C++.

**Certifications**
- **AWS Certified AI Practitioner** (`AIF-C01`) · Mar 2025
- **NVIDIA DLI** · Getting Started with Deep Learning · Jul 2026
- **NPTEL** · Introduction to Database Systems · Apr 2026
- **AWS Academy** · Cloud Foundations · Jan 2025

**Leadership & Problem Solving**
- **GDG AI/ML Domain Lead** · Led workshops and technical events for the St. Joseph's Institute of Technology chapter.
- **IEEE Webmaster & Secretary** · Managed the student branch website and technical events.
- **DSA** · 150+ problems solved across LeetCode and NeetCode.

</details>

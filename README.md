<div align="center">
  <img src="./assets/header.svg" alt="Goutham K - Cloud &amp; DevOps, AI Systems, Backend" width="100%" />
</div>

<p align="center">
  <a href="https://www.linkedin.com/in/goutham-k-19456a2b9/">LinkedIn</a> &nbsp;·&nbsp;
  <a href="mailto:gouthamkamal27@gmail.com">gouthamkamal27@gmail.com</a> &nbsp;·&nbsp;
  Chennai, India
</p>

### Builds

<sub>▸ Click any build to expand live demo & architecture</sub>

<details>
<summary><b>01 · Kuro</b> — Voice AI that controls Windows (<code>▶ demo</code> · Groq · Ollama · RAG)</summary>

<br>

Local-first agentic voice assistant built on an async 4-stage pipeline: `wake word → STT → LLM intent → parallel TTS + OS action`. &nbsp; <a href="https://github.com/Goutham-K-278/Kuro">↗ Open repo</a>

<p align="center">
  <img src="./assets/kuro-demo.gif" width="560" alt="Kuro voice assistant demo" />
</p>

* **Dual-LLM failover:** Routes through **Groq** (`30s` health pings) and auto-falls back to local **Gemma 4** on **Ollama** when offline or rate-limited.
* **On-device speech & memory:** **~100ms** first-word TTS (**Kokoro-ONNX**), **Distil-Whisper** STT, **TFLite** VRAM cut, and **ChromaDB** RAG memory.
* **GUI automation:** Controls **Notepad**, **WhatsApp**, **Spotify**, and system tools via **pywinauto** + **Florence-2** visual grounding.

`Python` · `FastAPI` · `WebSockets` · `ChromaDB` · `Groq` · `Ollama` · `Distil-Whisper` · `Kokoro-ONNX` · `Florence-2` · `pywinauto`

</details>

<details>
<summary><b>02 · Conveyor</b> — Fixed ~60% job race at scale (Spring Boot · Redis · k6)</summary>

<br>

Distributed async image-processing queue with Redis workers, PostgreSQL guards, and k6 load verification. &nbsp; <a href="https://github.com/Goutham-K-278/Conveyor">↗ Open repo</a>

<p align="center">
  <img src="./assets/conveyor-demo.gif" width="560" alt="Conveyor distributed job processing batch demo" />
</p>

- **Fault-tolerant async queue:** Spring Boot API dispatching image jobs (thumbnails, compression, EXIF) across **3 Redis workers** with JWT auth and Flyway migrations across 6 Docker Compose services.
- **Zero duplicate execution:** Enforces a two-layer claim guard (**Redis lock + conditional PostgreSQL update**) plus a **30s reaper** that requeues stuck jobs, retries failures, and routes poison messages to a **dead-letter queue** after 3 attempts.
- **Load-verified fix:** Eliminated a job-queued-before-DB-commit race (~60% failure rate under load) via a post-commit hook; validated with **k6** at 50 VUs (`~10 jobs/s`, `p95 4.5s`, `>95%` success).

</details>

<details>
<summary><b>03 · OmniStream</b> — HA AWS EKS + observability (Terraform · Helm · Grafana)</summary>

<br>

Highly available EKS platform with Terraform IaC, CI/CD automation, and real-time telemetry ingestion. &nbsp; <a href="https://github.com/Goutham-K-278/OmniStream">↗ Open repo</a>

<p align="center">
  <img src="./assets/omnistream-demo.gif" width="560" alt="OmniStream stress test, live metrics, and Grafana Prometheus demo" />
</p>

- **Infrastructure as Code:** Provisioned a highly available **AWS EKS** cluster via **Terraform** and scaled node capacity to prevent pod evictions under burst load.
- **Real-time telemetry & stress testing:** Built a live telemetry and log ingestion dashboard handling **10,000 events + 9,950 logs in 597ms** (`16,750 events/s`, `100%` success) with multi-source tracking and log filtering.
- **Automated delivery & observability:** Wired **GitHub Actions + Docker Hub** CI/CD pipelines and **Helm**-managed **Prometheus / Grafana** monitoring for real-time cluster visibility.

</details>

<details>
<summary><b>04 · KAZU</b> — Multi-agent workspace (Python · QtWebEngine · 20★)</summary>

<br>

Open-source cross-platform desktop workspace running multiple AI agents side-by-side in isolated Spaces. &nbsp; <a href="https://github.com/Goutham-K-278/KAZU">↗ Open repo</a>

<!-- Drop assets/kazu-demo.gif into your repo and uncomment the block below:
<p align="center">
  <img src="./assets/kazu-demo.gif" width="560" alt="KAZU multi-agent desktop workspace demo" />
</p>
-->

- **Isolated multi-agent Spaces:** Runs Claude, ChatGPT, Gemini, and custom web tools side-by-side in isolated sessions with a Command Palette (`Ctrl+K`) and Draft Composer (`Ctrl+Shift+B`).
- **Clean architecture & low overhead:** Isolates `QtWebEngine` strictly to the UI engine layer with zero Qt imports in domain logic, plus an activity-aware `Hidden-Active` tier with last-frame snapshots.
- **Cross-platform packaging:** Shipped as native windowless builds for Windows (`.exe`), macOS (`.dmg`), and Linux (`.deb`).

</details>

<details>
<summary><b>05 · AgroSense</b> — Smart-farm AI + ESP32 IoT (TensorFlow · Firebase · GCP)</summary>

<br>

Edge-to-cloud soil telemetry, crop-disease computer vision, and bilingual Tamil/English farmer UI. &nbsp; <a href="https://github.com/Goutham-K-278/AgroSense">↗ Open repo</a>

<p align="center">
  <img src="./assets/agrosense-demo.gif" width="560" alt="AgroSense soil telemetry, crop disease detection, and Tamil UI demo" />
</p>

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
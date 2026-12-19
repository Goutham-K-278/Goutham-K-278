```text
goutham@github:~$ whoami
Goutham K · Chennai, India
Building fault-tolerant backends, IaC cloud infra, local-first AI agents & custom RTL.
```

[LinkedIn](https://linkedin.com/in/goutham-k) · [Email](mailto:gouthamkamal27@gmail.com)

---

### Systems map

```text
[ AI & Agents   ] Kuro       ──▶ 4-stage async voice · RAG (ChromaDB) · Groq ⇄ Ollama failover
[ Backend       ] Conveyor   ──▶ Spring Boot · Redis locks · 30s reaper · DLQ · k6 tested
[ Cloud & IaC   ] OmniStream ──▶ AWS EKS · Terraform · GitHub Actions · Prometheus / Grafana
[ Silicon & IoT ] SkipTile   ──▶ INT8 zero-skipping NPU (SystemVerilog / SKY130) · AgroSense (ESP32)
```

### Selected builds

| Project | Domain | Key engineering proof |
| :--- | :--- | :--- |
| **[Conveyor](https://github.com/Goutham-K-278/Conveyor)** | Backend / Distributed | Fixed a post-commit race failing **~60%** of jobs under load; **~10 jobs/s**, p95 **4.5s**, **>95%** success at 50 concurrent users (k6). |
| **[OmniStream](https://github.com/Goutham-K-278/OmniStream)** | Cloud / SRE | Provisioned HA **AWS EKS** via Terraform with automated GitHub Actions deploys and Helm-managed Prometheus/Grafana monitoring. |
| **[Kuro](https://github.com/Goutham-K-278/Kuro)** | AI Systems | **~100ms** first-word on-device TTS (Kokoro-ONNX); dual-LLM router with **30s** health pings falling back from Groq to local Gemma 4 on Ollama. |
| **[KAZU](https://github.com/Goutham-K-278/KAZU)** | Python | `REPLACE WITH 1-LINE SUMMARY OF WHAT KAZU DOES & KEY RESULT` *(20+ GitHub stars)* |
| **[AgroSense](https://github.com/Goutham-K-278/AgroSense)** | ML + IoT | MobileNetV2 trained on **13K** crop images (**71.5%** val acc., **0.65** macro-F1), ESP32 → Firebase telemetry & GCP CI/CD. |

### Core stack

| Layer | Tools |
| :--- | :--- |
| **Backend & Data** | Java, Python, Spring Boot, FastAPI, REST, JWT, PostgreSQL, Redis, Flyway, ChromaDB |
| **Cloud & DevOps** | AWS (EKS, EC2, ALB, ASG, S3, VPC), GCP, Terraform, Kubernetes, Docker, Jenkins, GitHub Actions, Helm, Prometheus, Grafana |
| **AI & Inference** | TensorFlow, TFLite, ONNX, Groq, Ollama, Distil-Whisper, Kokoro-ONNX, Florence-2 |
| **Hardware / RTL** | SystemVerilog, Verilator, cocotb, Yosys, OpenSTA, SKY130, ESP32, FreeRTOS, ROS 2 |

<details>
<summary><b>Experience, hardware projects & credentials</b></summary>

<br>

**Experience**
- **Alpha Innovation** — DevOps Intern *(Remote, Dec 2025 – Feb 2026)* · Jenkins CI/CD pipelines, build-tagged Docker images, multi-stage Docker Compose & DinD.
- **Nullclass** — Cloud Engineer Intern *(Remote, Jun 2025 – Jul 2025)* · Evershop (Node.js/PostgreSQL) on AWS EC2 with PM2, launch templates, ALB `/health` checks & multi-AZ ASG.
- **i6 Techlabs** — Embedded & IoT Intern *(Nov 2024 – Dec 2024)* · Dual-motor Arduino Uno + L298N drive with PWM control in C/C++.

**More hardware & robotics work**
- **SkipTile** — INT8 NPU tile in SystemVerilog with RISC-V control (CPU-only, MMIO, custom instructions); bit-exact vs NumPy golden model on SKY130.
- **Warpling** — Mini SIMT GPU core with warp scheduling, divergence handling, 4×4 INT8 MMA tensor instruction & Python assembler.
- **Restorer** — Autonomous beach-cleaning robot (ESP32/FreeRTOS + Raspberry Pi 4/ROS 2, YOLOv8, LDC1612 metal sensor over I2C).

**Certifications & community**
- AWS Certified AI Practitioner (`AIF-C01`) · NVIDIA DLI — Deep Learning · NPTEL — Database Systems · AWS Academy Cloud Foundations
- GDG AI/ML Domain Lead · IEEE Webmaster & Secretary · 150+ DSA problems (LeetCode / NeetCode)

</details>

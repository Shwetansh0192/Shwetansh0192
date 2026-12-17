# Shwetansh Kumar

### Software engineering · Backend · Data · Applied AI · Security

Computer Science undergraduate (2026, Lovely Professional University, Punjab). I like building things end to end — APIs, data pipelines, interfaces and the infrastructure underneath — and I care about systems that are easy to test, reason about and hand over.

My projects so far sit at different layers of the stack: a detection-engineering lab on AWS, an explainable computer-vision inference service, a Django ticketing platform, and data/ML coursework.

---

## What I work with

| Area | Tools |
| --- | --- |
| Languages | Python, C++, Go, Java, SQL, JavaScript |
| Backend & APIs | FastAPI, Django, REST, SQLite, MySQL, MongoDB, Docker, CI/CD |
| Data & distributed systems | Hadoop, PySpark, Kafka, Airflow, batch/stream processing |
| Cloud & infrastructure | AWS (VPC, EC2, IAM, CloudWatch), Terraform, Vercel, Cloudflare Workers, Git |
| ML & AI | PyTorch, scikit-learn, EfficientNet, Grad-CAM, BERT, diffusion models, RAG, LLMOps, multi-agent RL (PettingZoo, Stable-Baselines3) |
| Security | Windows Event Logs, Security Onion, Suricata, Sigma, MITRE ATT&CK |
| Frontend | React, Vite, HTML/CSS |

---

## Selected projects

### Watchtower — cloud SOC home lab
**Python · FastAPI · SQLite · React · Terraform · AWS**

A defensive monitoring lab: Terraform provisions a segmented VPC with Flow Logs and default-deny security groups, a FastAPI service validates and normalises Windows / Security Onion telemetry, and a React console handles triage.

- Atomic batch import: every record is validated before anything is written; invalid batches return 422.
- Idempotent ingestion via SHA-256 digests with a `UNIQUE` constraint in SQLite; duplicates are reported, not duplicated.
- Triage workflow (`New` → `In review` → `Resolved`) with investigation notes, search and severity filters.
- Infrastructure keeps instances private (no auto-assigned public IPs) with a single SG-to-SG rule on TCP/5044.

[`app.py`](https://github.com/Shwetansh0192/soc-home-lab/blob/main/app.py) · [`events.py`](https://github.com/Shwetansh0192/soc-home-lab/blob/main/events.py) · [`infra/main.tf`](https://github.com/Shwetansh0192/soc-home-lab/blob/main/infra/main.tf) · [`web/src.jsx`](https://github.com/Shwetansh0192/soc-home-lab/blob/main/web/src.jsx)

### OraLens — oral image screening research prototype
**PyTorch · EfficientNet-B1/B2 · Grad-CAM · FastAPI · React**

End-to-end inference pipeline with explicit safety boundaries. No weights are bundled; without both checkpoints the API validates the upload and returns **no score** instead of inventing a probability.

- Strict input handling: JPEG/PNG only, ≤ 10 MB, ≥ 64 px per side, ≤ 16 MP, EXIF-aware, processed in memory.
- Soft-voting ensemble of EfficientNet-B1 (240²) and B2 (260²); checkpoint loading uses `weights_only=True` with architecture and class-order checks.
- Grad-CAM overlays computed from autograd gradients on the last feature map — no forward hooks.
- Training CLI fine-tunes from ImageNet weights on patient-separated folders and reports held-out accuracy, ROC-AUC and confusion matrix.

> Research only — not a medical device. No clinical validation is included.

[`app.py`](https://github.com/Shwetansh0192/oral-screening/blob/main/app.py) · [`ml.py`](https://github.com/Shwetansh0192/oral-screening/blob/main/ml.py) · [`train.py`](https://github.com/Shwetansh0192/oral-screening/blob/main/train.py) · [`web/src.jsx`](https://github.com/Shwetansh0192/oral-screening/blob/main/web/src.jsx)

### InteliTicket — event ticketing platform
**Python · Django**

Online ticket booking and event management platform built with Django.

[Repository](https://github.com/Shwetansh0192/InteliTicket)

### Also explored
- **Multi-agent RL** — cooperative and competitive PettingZoo environments trained with Stable-Baselines3, evaluated across seeds for stability.
- **Generative AI & analytics simulations** — GenAI-assisted EDA, predictive modelling for delinquency risk, and structured prompt engineering with guardrails and human-in-the-loop review.

---

## How I build

- **Validate at the boundary.** Untrusted input is checked, decoded and limited before it reaches model or database logic.
- **Make operations repeatable.** Tests cover window boundaries, duplicate imports, malformed batches and fallback behaviour.
- **Apply least privilege.** Default-deny security groups, scoped IAM policies, no credentials in source.
- **State the limits.** Demos without weights don't emit predictions; infrastructure plans are reviewed before apply; research prototypes are labelled as such.

## Education & certifications

- **B.Tech, Computer Science and Engineering** — Lovely Professional University, Punjab (2026)
- IBM AI Developer · DeepLearning.AI Generative AI for Software Development · Duke University LLMOps

---

<p>
  <a href="mailto:shwetansh.0192@gmail.com">Email</a> ·
  <a href="https://linkedin.com/in/shwetanshkumar">LinkedIn</a> ·
  <a href="https://github.com/Shwetansh0192">GitHub</a>
</p>

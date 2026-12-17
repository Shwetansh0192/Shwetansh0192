# Shwetansh Kumar · Cybersecurity × Applied AI

Computer Science undergraduate (2026, Lovely Professional University). I build **defensive security tooling** and **ML inference services** in Python — from Windows event triage behind a segmented AWS VPC to EfficientNet ensembles with Grad-CAM explanations served over FastAPI.

Currently deepening: detection engineering, cloud security, distributed systems, and LLM/agent workflows.

---

## 01 · Watchtower — cloud SOC home lab

**Python · FastAPI · SQLite · React · AWS · Terraform · Security Onion**

A defensive monitoring lab: Terraform provisions the network, a FastAPI service normalises and deduplicates telemetry, and a React console handles triage.

```
Windows Event Log / Security Onion alert JSON
              │
              ▼
  POST /api/import ── validate all records first (422 = atomic rollback)
              │
              ▼
  normalise → SHA-256 digest → SQLite (UNIQUE digest = idempotent re-imports)
              │
              ▼
  React console: severity mix · ATT&CK candidates · search/filter · triage notes
```

**What it does**

- **Ingestion** — accepts Windows Security events (ECS-wrapped or raw) and Security Onion/Suricata alerts; normalises 8 event IDs (4624, 4625, 4719, 4720, 4728, 4732, 4740, 1102) and tags candidate MITRE ATT&CK techniques for analyst review. Unsupported or malformed records fail the whole batch.
- **Triage** — `PATCH /api/alerts/{id}` persists status (`New` / `In review` / `Resolved`) and investigation notes. Demo seed data is tagged separately from imported records.
- **Infrastructure** — VPC `10.42.0.0/16` with two public subnets (`monitoring`, `endpoints`) that do **not** auto-assign public IPs, one SG-to-SG rule on TCP/5044, default-deny elsewhere, and VPC Flow Logs to CloudWatch with a log-group-scoped IAM role.

[`app.py`](https://github.com/Shwetansh0192/soc-home-lab/blob/main/app.py) · [`events.py`](https://github.com/Shwetansh0192/soc-home-lab/blob/main/events.py) · [`infra/main.tf`](https://github.com/Shwetansh0192/soc-home-lab/blob/main/infra/main.tf) · [`web/src.jsx`](https://github.com/Shwetansh0192/soc-home-lab/blob/main/web/src.jsx) · [`test_app.py`](https://github.com/Shwetansh0192/soc-home-lab/blob/main/test_app.py)

---

## 02 · OraLens — oral image screening research prototype

**PyTorch · EfficientNet-B1/B2 · Grad-CAM · FastAPI · React**

End-to-end inference pipeline with explicit safety boundaries. No weights ship with the repo; without both checkpoints the API validates the upload and returns **no score** (no fabricated probabilities).

```
React client → FastAPI /api/analyze → limits + decode + re-encode
             → EfficientNet-B1 (240²) ─┐
             → EfficientNet-B2 (260²) ─┴→ mean positive-class probability
             → Grad-CAM overlay (autograd, no forward hooks)
```

**What it does**

- **Preprocessing** — JPEG/PNG only, ≤ 10 MB, ≥ 64 px per side, ≤ 16 MP, EXIF-orientation applied, resized in memory and never written to disk.
- **Ensemble** — two independently trained classifiers; checkpoint loading uses `weights_only=True` and checks architecture and class order. Research band cuts at 0.35 / 0.65 are illustrative, not calibrated.
- **Explainability** — per-model Grad-CAM generated from gradients of the positive logit with respect to the last feature map, averaged and returned as an overlay.
- **Training** — `train.py` fine-tunes ImageNet-pretrained B1/B2 on `data/{train,val,test}/{negative,positive}` split by patient, keeps the best validation ROC-AUC checkpoint per model, and reports held-out accuracy, ROC-AUC, confusion matrix, sensitivity and specificity.

> Research only — not a medical device. The CV's 99% / 0.9986 numbers came from a separate clinical dataset and are not reproduced in this repo.

[`app.py`](https://github.com/Shwetansh0192/oral-screening/blob/main/app.py) · [`ml.py`](https://github.com/Shwetansh0192/oral-screening/blob/main/ml.py) · [`train.py`](https://github.com/Shwetansh0192/oral-screening/blob/main/train.py) · [`web/src.jsx`](https://github.com/Shwetansh0192/oral-screening/blob/main/web/src.jsx) · [`test_app.py`](https://github.com/Shwetansh0192/oral-screening/blob/main/test_app.py)

---

## Toolbox

| Area | Tools |
| --- | --- |
| Languages | Python, C++, Java, Go, SQL, JavaScript |
| Backend | FastAPI, REST, SQLite, Docker, AWS (VPC, EC2, IAM, CloudWatch), Terraform |
| Detection & security | Windows Event Logs, Security Onion, Suricata, Sigma, MITRE ATT&CK |
| ML | PyTorch, torchvision, scikit-learn, EfficientNet, Grad-CAM, BERT, diffusion models, multi-agent RL |
| Frontend | React, Vite |

## Engineering questions I test

| Question | Result |
| --- | --- |
| Does one malformed record poison an import batch? | No — the whole batch is rejected and nothing is written. |
| What happens when the same telemetry is re-imported? | SHA-256 digest is `UNIQUE`; duplicates are skipped and counted. |
| Can the image API return a score without model weights? | No — it returns `dimensions` and `brightness` only. |
| Does the Grad-CAM path work for both backbones? | Covered by tests that build real B1 and B2 models on random weights. |
| Is any internet ingress opened by the Terraform? | No 0.0.0.0/0 rules; only TCP/5044 between the two security groups. |

---

**Featured repos**

| Repo | What's inside |
| --- | --- |
| [**soc-home-lab**](https://github.com/Shwetansh0192/soc-home-lab) | Watchtower SOC console, validated event ingestion, Terraform VPC + Flow Logs |
| [**oral-screening**](https://github.com/Shwetansh0192/oral-screening) | OraLens EfficientNet ensemble, Grad-CAM, FastAPI, React client, training CLI |

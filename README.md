# Course Notice Board — One Service, Four Ways

**Course:** CET 322 — Introduction to Cloud Computing  
**Track:** Track B — Education  
**Goal:** Deploy one minimal web service (**Node.js + Express** + **PostgreSQL**) under four cloud deployment models and compare them using team measurements.

---

## Problem & Solution

- **Problem:** Course announcements are scattered across WhatsApp groups and social media, causing students to miss lecture changes, deadlines, and exam dates.
- **Solution:** A minimal web-based notice board where instructors/TAs post announcements (`title`, `course`, `message`) and students view all announcements in one place, newest first.

---

## Components

1. **Web Application (`app/`):** Node.js + Express service displaying announcements newest first and providing a form to post new ones.
2. **Database:** PostgreSQL storing announcements persistently across container restarts and Pod deletions.

All four deployments use the **exact same application code**, configured solely via environment variables (see [`.env.example`](.env.example)).

---

## Repository Structure & Ownership

| Folder / File | Owner | Purpose |
| :--- | :--- | :--- |
| `app/` | Member 2 (Application Developer) | Node.js + Express web app & PostgreSQL auto-init schema |
| `vm/` | Member 4 (VM Engineer) | **Way 1 (Stage 1):** Ubuntu VM + Nginx reverse proxy setup steps & config |
| `docker/` | Member 3 (Container Engineer) | **Way 2 (Stage 2):** `Dockerfile`, Docker network & persistent volume setup |
| `k8s/` | Member 5 (Kubernetes Engineer) | **Way 3 (Stage 3):** `minikube` Deployment (2 replicas), Service & Postgres YAMLs |
| `hybrid/` | Member 1 (Team Lead) & Member 5 | **Way 4 (Stage 4):** Kubernetes Deployment connecting to the Stage 1 VM database IP |
| `docs/` | Member 1 (Team Lead) & All | Architecture diagrams, screenshots, Table 7 measurements & proposal |
| `.env.example` | Shared | Standard environment variables (placeholder values only — no real secrets) |

---

## Deployment Stages Overview

1. **Way 1 — Virtual Machine (`vm/`):** Ubuntu Server on VirtualBox, Node.js + PostgreSQL, served via Nginx reverse proxy to the host browser.
2. **Way 2 — Containers (`docker/`):** App container + PostgreSQL container on the same Docker network with a named volume for persistent data.
3. **Way 3 — Kubernetes (`k8s/`):** Local `minikube` cluster running 2 replicas behind a Service, demonstrating self-healing (Pod deletion) and scaling (`2 → 4`).
4. **Way 4 — Hybrid (`hybrid/`):** PostgreSQL running on the Stage 1 VM + containerized app running on the Stage 3 Kubernetes cluster, connected over the network via the VM IP.

See each folder's `README.md` for step-by-step setup and run commands.

---

## Team Git Workflow

Every member should work on their own branch and merge cleanly into `main`:

```bash
# 1. Clone the repository
git clone https://github.com/laila2005/Notice-Board.git
cd Notice-Board

# 2. Pull the latest main and create your feature branch
git checkout main
git pull origin main
git checkout -b stage1-vm        # e.g., app-core, stage2-docker, stage3-k8s, stage4-hybrid

# 3. Commit and push your work
git add .
git commit -m "Add Stage 1 Nginx reverse proxy config"
git push -u origin stage1-vm
```

> **Security rule:** Never commit `.env` files, real passwords, private keys, or real personal/student data. Use synthetic sample announcements only.

---

## Measurements & Comparison

Team measurements for all four deployment models are tracked in [`docs/measurements.md`](docs/measurements.md) (Table 7 template).

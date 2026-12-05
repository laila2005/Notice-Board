# CET 322 — Project Proposal (D1)

**University:** Elsewedy University of Technology — Polytechnic of Egypt  
**Faculty:** Faculty of Engineering Technology  
**Course:** CET 322 — Introduction to Cloud Computing (Academic Year 2026/2027)  
**Project Name:** Course Notice Board  
**Track:** Track B — Education  
**GitHub Repository:** https://github.com/laila2005/Notice-Board.git

---

## 1. Team & Roles (5 Members)

| Member | Student Name | Student ID | Official Role (Table 4) | Primary Stage / Responsibility |
| :--- | :--- | :--- | :--- | :--- |
| Member 1 | _[Full Name]_ | _[ID]_ | Team Lead | Plan, weekly meetings, GitHub repo, TA contact & **Stage 4 (Hybrid)** coordination |
| Member 2 | _[Full Name]_ | _[ID]_ | Application Developer | Core Node.js + Express web app & PostgreSQL schema (used across all 4 stages) |
| Member 3 | _[Full Name]_ | _[ID]_ | Container Engineer | **Stage 2 (Containers):** `Dockerfile`, app image, Docker network & persistent volume |
| Member 4 | _[Full Name]_ | _[ID]_ | VM Engineer | **Stage 1 (VM):** Ubuntu VM on VirtualBox + Nginx reverse proxy & Stage 4 VM DB |
| Member 5 | _[Full Name]_ | _[ID]_ | Kubernetes Engineer | **Stage 3 (Kubernetes):** `minikube` Deployment (2 replicas), Service, self-healing & scaling |

*Per CET 322 guidelines for a team of five, Stage 4 integration, Table 7 measurements, and documentation duties are shared across all members, with the Team Lead coordinating Stage 4.*

---

## 2. Problem, Users & Scope

- **Problem:** Course announcements are scattered across WhatsApp groups and social media, causing students to miss important updates such as lecture changes, assignment deadlines, and exam dates.
- **Proposed Service:** **Course Notice Board** — a minimal web-based notice board displaying all course announcements in one place, ordered newest first, with a simple form to publish new notices (`title`, `course`, `message`).
- **Users:**
  - **Instructors & TAs:** Post course announcements.
  - **Students:** View all announcements in one place, newest first.
- **Scope Suited to Five Weeks:** Intentionally minimal (list + add announcements only, using synthetic sample data — no authentication or extra features), so the team focuses on repeatable deployment, persistence verification, self-healing, scaling, and four-way measurements.

---

## 3. The Two Components

1. **Web Application (Node.js + Express):** Serves the notice board page (`GET /`), handles announcement submissions (`POST /announcements`), and reads database configuration from environment variables (`DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD`, `DB_NAME`) so all four stages run identical code.
2. **Data Store (PostgreSQL):** Stores announcements in an `announcements` table (`id`, `title`, `course`, `message`, `created_at`), auto-initialized on startup, proving data persistence across container restarts and Pod deletions.

---

## 4. Architecture & Four-Way Deployment Plan

```text
[ Students & Instructors (Browser) ]
                 |  HTTP (Port 80 / NodePort)
                 v
[ Web Application: Node.js + Express (Port 3000) ]
                 |  SQL / TCP (Port 5432 via DB_HOST)
                 v
[ Data Store: PostgreSQL (announcements table) ]
```

- **Stage 1 — Virtual Machine (Week 10):** Ubuntu Server on VirtualBox running Node.js + PostgreSQL behind an Nginx reverse proxy, accessible from the host browser.
- **Stage 2 — Containers (Week 10):** App and PostgreSQL running as two Docker containers on a shared Docker network with a named volume for persistent storage.
- **Stage 3 — Kubernetes (Week 11):** Local `minikube` cluster running a `Deployment` with 2 replicas behind a `Service`, demonstrating self-healing (Pod deletion) and scaling (`2 → 4`).
- **Stage 4 — Hybrid (Week 12):** PostgreSQL runs on the Stage 1 VM while the containerized app runs on the Stage 3 Kubernetes cluster, connecting over the network using the VM's IP address; data persists when application Pods are deleted.

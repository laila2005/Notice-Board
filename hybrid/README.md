# Way 4 (Stage 4) — Hybrid Deployment (`hybrid/`)

**Owner:** Member 1 (Team Lead — coordinating with Members 2, 4 & 5)  
**Target:** Checkpoint 3 (Week 12) — **3 marks**

## Architecture
Combines all three techniques from Stages 1–3 with **no new application code**:
1. **Virtual Machine (Stage 1 — Member 4):** Hosts PostgreSQL persistently on the Ubuntu VM.
2. **Containers (Stage 2 — Member 3):** Uses the exact same application container image.
3. **Kubernetes (Stage 3 — Member 5):** Runs the application `Deployment` (2+ replicas) + `Service` on `minikube`, setting `DB_HOST=<VM_IP_ADDRESS>` to connect to PostgreSQL on the VM over the network.

## Deliverables to Add Here
- `hybrid-app.yaml` — Kubernetes `Deployment` and `Service` configured with `DB_HOST` pointing to the VM's IP address (use a placeholder like `<VM_IP>` or ConfigMap in the repo).
- Setup & verification steps showing how to start the VM DB, deploy to `minikube`, scale `2 → 4`, and delete a Pod while announcements remain intact.

## Checkpoint 3 Pass Criteria
- App running on Kubernetes reads and writes announcements to PostgreSQL running on the VM.
- Announcements remain present after application Pods are deleted.
- One clear Hybrid architecture diagram added to `../docs/` with a short explanation of why each component is placed where it is.
- Record Stage 4 metrics in [`../docs/measurements.md`](../docs/measurements.md) and save screenshots in `../docs/screenshots/`.

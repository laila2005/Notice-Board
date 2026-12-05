# Way 3 (Stage 3) — Kubernetes (`k8s/`)

**Owner:** Member 5 (Kubernetes Engineer)  
**Target:** Checkpoint 2 (Week 11) — **4 marks**

## Deliverables to Add Here
- `app-deployment.yaml` — Kubernetes `Deployment` with **2 replicas** using the Stage 2 container image + `Service` (`NodePort` or `LoadBalancer` via `minikube service`) exposing the app.
- `postgres.yaml` — PostgreSQL `Deployment` + `PersistentVolumeClaim` + internal `Service` (`postgres-service`).
- `configmap.yaml` *(optional)* — Non-sensitive DB settings (`DB_HOST`, `DB_PORT`, `DB_NAME`). *(Never commit real production secrets.)*

## Checkpoint 2 Pass Criteria
- Local `minikube` cluster running.
- `2` replicas Running behind a `Service`.
- **Self-healing:** Delete a Pod (`kubectl delete pod <name>`) and observe the Deployment automatically replaces it.
- **Scaling:** Scale from 2 to 4 replicas with one command (`kubectl scale deployment <name> --replicas=4`).
- **Week 11 Early Check:** Confirm a Pod in `minikube` can reach the Stage 1 VM IP on port `5432` ahead of Stage 4.
- Record Stage 3 metrics in [`../docs/measurements.md`](../docs/measurements.md) and save screenshots in `../docs/screenshots/`.

# Way 2 (Stage 2) — Containers (`docker/`)

**Owner:** Member 3 (Container Engineer — paired with Member 2)  
**Target:** Checkpoint 1 (Week 10) — **3 marks**

## Deliverables to Add Here
- `Dockerfile` — Packages the Node.js + Express app from `../app`.
- `docker-compose.yml` *(optional but recommended)* or shell script/commands documenting:
  - Custom Docker bridge network (`noticeboard-net`)
  - PostgreSQL container (`postgres`) with a **named Docker volume** (`pgdata`)
  - Application container connected to `DB_HOST=postgres` on port `3000`
- Persistence test steps showing announcements survive stopping and restarting both containers.

## Checkpoint 1 Pass Criteria
- Working container image built from `Dockerfile`.
- App and PostgreSQL run as two containers communicating on the same Docker network.
- Data is stored in a Docker volume and survives container restarts.
- Record Stage 2 metrics in [`../docs/measurements.md`](../docs/measurements.md) and save screenshots in `../docs/screenshots/`.

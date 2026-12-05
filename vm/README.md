# Way 1 (Stage 1) — Virtual Machine (`vm/`)

**Owner:** Member 4 (VM Engineer)  
**Target:** Checkpoint 1 (Week 10) — **2 marks**  
**Also supports:** Way 4 / Stage 4 (provides the persistent PostgreSQL VM over the network)

## Deliverables to Add Here
- `install-steps.md` — Repeatable step-by-step instructions to set up Ubuntu Server on VirtualBox, PostgreSQL, Node.js app, and Nginx reverse proxy.
- `nginx.conf` — Nginx reverse proxy configuration forwarding port `80` → `http://127.0.0.1:3000`.
- `postgres-remote-notes.md` — Notes on configuring `postgresql.conf` (`listen_addresses`) and `pg_hba.conf` so the Stage 3/4 Kubernetes cluster can reach PostgreSQL on port `5432`.

## Checkpoint 1 Pass Criteria
- Service opens in the **host browser** through Nginx.
- PostgreSQL stores announcements persistently.
- Another teammate can repeat the installation using `install-steps.md`.
- Record Stage 1 metrics in [`../docs/measurements.md`](../docs/measurements.md) and save screenshots in `../docs/screenshots/`.

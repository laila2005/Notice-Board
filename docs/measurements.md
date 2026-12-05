# Table 7 — Four-Way Deployment Comparison Measurements

Fill in this table during **Week 12** using the team's own measurements. Each deployment owner fills their column:

- **Way 1 (VM):** Member 4
- **Way 2 (Containers):** Member 3
- **Way 3 (Kubernetes):** Member 5
- **Way 4 (Hybrid):** Members 1 & 2

| Measure | Way 1: VM | Way 2: Containers | Way 3: Kubernetes | Way 4: Hybrid |
| :--- | :--- | :--- | :--- | :--- |
| **Time to start the service** | _TBD (sec)_ | _TBD (sec)_ | _TBD (sec)_ | _TBD (sec)_ |
| **Disk space used** | _TBD (MB/GB)_ | _TBD (MB)_ | _TBD (MB/GB)_ | _TBD (MB/GB)_ |
| **Memory used when idle** | _TBD (MB)_ | _TBD (MB)_ | _TBD (MB)_ | _TBD (MB)_ |
| **Behaviour when the application is stopped** | _TBD_ | _TBD_ | _TBD_ | _TBD_ |
| **Effort to run four copies of the application** | _TBD_ | _TBD_ | _TBD_ | _TBD_ |

## Measurement Notes & Commands Used
- **VM:** Document how boot time, disk (`df -h` / VirtualBox `.vdi` size), and idle RAM (`free -m`) were measured.
- **Containers:** Document `time docker compose up -d`, `docker images` / `docker system df`, and `docker stats --no-stream`.
- **Kubernetes:** Document Pod startup time, `minikube` disk/memory footprint, and `kubectl top` / Docker/VM stats.
- **Hybrid:** Document combined VM DB + K8s app measurements and Pod deletion recovery time.

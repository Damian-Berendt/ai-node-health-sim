# ai-node-health-sim

A lightweight Go microservice simulating an AI compute node health agent designed to run in Kubernetes.

## Planned Endpoints
- `GET /status` — returns simulated node telemetry (temperature, memory usage, health state) as JSON
- `GET /healthz` — Kubernetes liveness probe (`200 OK` when healthy, `503 Service Unavailable` on fault)
- `POST /inject-fault` — simulates a hardware fault to demonstrate Kubernetes self-healing


## Tech Stack
- **Language:** Go
- **Containerization:** Docker
- **Orchestration:** Kubernetes
- **CI:** GitHub Actions

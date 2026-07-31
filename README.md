# Performance Automation Framework

Automated performance testing pipeline: **JMeter → Docker → Kubernetes (GKE) → Jenkins → Grafana/InfluxDB**, all version-controlled in this repo.

## Architecture

```
GitHub repo → Jenkins (CI) → Docker build → Kubernetes (distributed JMeter) → InfluxDB → Grafana
                                                                                    ↓
                                                                    reports committed back to repo
```

## Repo structure

```
performance-automation-framework/
├── jmeter/
│   ├── tests/       → .jmx test plans
│   └── results/     → local run output (git-ignored)
├── docker/jmeter/   → Dockerfile for the JMeter image
├── k8s/
│   ├── base/        → core kubectl manifests
│   └── overlays/    → environment-specific tweaks (local vs GKE)
├── jenkins/         → Jenkinsfile
├── visualization/grafana/ → dashboard JSON, provisioning configs
├── scripts/         → helper shell scripts
└── docs/
    └── SETUP_LOG.md → chronological setup notes and issues hit
```

## Roadmap

- [x] Step 1 — Install core tools (Git, Java, Docker, gcloud, kubectl, JMeter)
- [x] Step 2 — Repo skeleton + README (this commit)
- [x] Step 3 — First JMeter test plan (.jmx), run from CLI
- [x] Step 4 — Dockerize JMeter
- [x] Step 5 — Local Kubernetes cluster, distributed JMeter (master/worker pods)
- [x] Step 6 — Jenkins install, connect to this repo (manual trigger only — no webhook/polling; load tests run on demand, not per-commit)
- [x] Step 7 — Jenkinsfile: build → deploy → test → collect results (parameterized worker count, full cluster teardown every run)
- [x] Step 8 — Visualization: InfluxDB + Grafana dashboards (data flow verified via InfluxDB queries; visually confirming panels in the Grafana UI is next)
- [ ] Step 9 — Full loop: git push triggers everything automatically
- [ ] Step 10 — Stretch: point the same k8s manifests at real GKE (free-tier cluster)

## Local environment (Windows)

| Tool | Purpose | Verify |
|---|---|---|
| Git | version control | `git --version` |
| Java (Temurin/OpenJDK) | JMeter runtime | `java -version` |
| Docker Desktop (WSL2 backend) | containers | `docker --version` |
| Google Cloud SDK | `gcloud` + `kubectl` | `gcloud --version` |
| kubectl | Kubernetes CLI | `kubectl version --client` |
| Apache JMeter | load testing | `jmeter --version` |

See `docs/SETUP_LOG.md` for the full install log, issues hit, and fixes.

## Conventions

- Every meaningful change is a git commit with a `type: description` message (`chore:`, `feat:`, `fix:`, `docs:`).
- Secrets (GCP service account keys, `.env` files) are never committed — see `.gitignore`.
- `jmeter/results/` is local scratch only; published results go through the Jenkins pipeline into `visualization/`.

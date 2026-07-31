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
│   ├── tests/                  → .jmx test plans (Backend Listener wired to InfluxDB)
│   └── results/                → local run output (git-ignored)
├── docker/
│   ├── jmeter/Dockerfile       → JMeter image (built fresh by the pipeline each run)
│   └── jenkins/Dockerfile      → Jenkins + docker/kubectl/kind CLIs
├── k8s/
│   ├── kind-cluster-config.yaml → local Kind cluster topology
│   └── base/                   → namespace, worker StatefulSet + Service, master Job,
│                                  InfluxDB ExternalName bridge
├── jenkins/Jenkinsfile         → the whole pipeline: build → deploy → test → collect → teardown
├── visualization/
│   ├── docker-compose.yml      → persistent InfluxDB + Grafana
│   └── grafana/provisioning/   → auto-wired datasource + dashboard JSON
└── docs/
    └── SETUP_LOG.md            → full chronological log: every install, decision, and bug hit
```

## Getting started (clone and run it yourself)

**Prerequisites**: Docker Desktop, `kubectl`, [Kind](https://kind.sigs.k8s.io/), `git`. All manifests/images are built by the pipeline itself — nothing else to install locally.

```bash
git clone https://github.com/CrusxPerf/performance-automation-framework.git
cd performance-automation-framework
```

1. **Start Jenkins** (persistent, own image with docker/kubectl/kind baked in):
   ```bash
   docker build -t perf-automation/jenkins:lts -f docker/jenkins/Dockerfile docker/jenkins/
   docker run -d --name jenkins --network kind -p 8080:8080 -p 50000:50000 \
     -v jenkins_home:/var/jenkins_home -v /var/run/docker.sock:/var/run/docker.sock \
     -u root perf-automation/jenkins:lts
   ```
   Open `http://localhost:8080`, complete the setup wizard (password is in `docker logs jenkins`).

2. **Start InfluxDB + Grafana** (persistent, survive every pipeline run):
   ```bash
   cd visualization && docker compose up -d && cd ..
   ```
   Grafana at `http://localhost:3000` (default login `admin`/`admin`, prompts a password change) — datasource and the `JMeter Load Test Overview` dashboard are auto-provisioned.

3. **Create the Jenkins job**: New Item → Pipeline → "Pipeline script from SCM" → Git → this repo's URL → Script Path `jenkins/Jenkinsfile`. If your fork/clone is private, add a GitHub credential first (Manage Jenkins → Credentials).

4. **Run it**: "Build with Parameters" → `WORKER_COUNT` (how many JMeter worker pods) and `RELEASE` (a label to tag results with, for comparing runs in Grafana) → Build. The pipeline builds the JMeter image, stands up a throwaway Kind cluster, runs a distributed load test, pushes results to InfluxDB, then tears the whole cluster down — every run, pass or fail.

Full narrative of how this was built — every real error hit and how it got fixed — is in [`docs/SETUP_LOG.md`](docs/SETUP_LOG.md).

## Roadmap

- [x] Step 1 — Install core tools (Git, Java, Docker, gcloud, kubectl, JMeter)
- [x] Step 2 — Repo skeleton + README (this commit)
- [x] Step 3 — First JMeter test plan (.jmx), run from CLI
- [x] Step 4 — Dockerize JMeter
- [x] Step 5 — Local Kubernetes cluster, distributed JMeter (master/worker pods)
- [x] Step 6 — Jenkins install, connect to this repo (manual trigger only — no webhook/polling; load tests run on demand, not per-commit)
- [x] Step 7 — Jenkinsfile: build → deploy → test → collect results (parameterized worker count, full cluster teardown every run)
- [x] Step 8 — Visualization: InfluxDB + Grafana dashboards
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

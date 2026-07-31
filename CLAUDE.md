# Project context for Claude Code

## Who's building this
Performance engineer, 12 years experience, learning to build an automated performance testing framework end to end. Comfortable with performance engineering concepts — do not over-explain load testing fundamentals. Do slow down and explain DevOps/K8s/CI tooling clearly, since that's the newer territory.

## What we're building
Automated performance testing pipeline, entirely version-controlled:
**GitHub → Jenkins (CI) → Docker (build) → Kubernetes (distributed JMeter execution) → InfluxDB → Grafana**, with results/dashboards committed back to the repo.

Environment: Windows laptop, Git Bash as primary shell (PowerShell does not support `&&` — caused confusion earlier, avoid assuming Bash syntax works in PowerShell or vice versa).

GKE decision: start with a **local Kubernetes** (Minikube or Kind — not yet decided) using manifests designed to be portable, then later point the same manifests at a **real GKE free-tier cluster** (GCP account has billing enabled; aware that only the cluster management fee is waived, node/compute cost is covered by the $300/90-day new-account credit — must remember to tear the cluster down when not actively using it).

## Repo
`github.com/CrusxPerf/performance-automation-framework` — see root `README.md` for structure/roadmap and `docs/SETUP_LOG.md` for the full chronological install log and every issue hit so far.

## Working conventions — important, follow these
1. **Every meaningful change ends in a git commit**, pushed to GitHub. Don't batch multiple unrelated steps into one commit.
2. **Commit messages**: `type: description` (`chore:`, `feat:`, `fix:`, `docs:`).
3. **Before claiming a file was created or a step succeeded, verify it** — `ls`/`cat` the file, `git status` before staging, `git log` after committing. We previously lost a file (`docs/SETUP_LOG.md`) twice because git silently drops empty directories from commits — don't assume `mkdir -p` + `git add .` was sufficient; confirm the file has real content and shows in `git status` before committing.
4. **Never commit secrets** — GCP service account keys, `.env` files, anything matching `*.key` or `*credentials*.json`. `.gitignore` already covers these; keep it that way as new tools are added.
5. **After any git operation, show the actual command output** (commit hash, push confirmation) — don't just say "done."
6. **Update `docs/SETUP_LOG.md`** with any new tool install, gotcha, or non-obvious fix — this file is the running record of what actually happened, not a clean tutorial rewrite.

## Roadmap (update checkboxes in root README.md as steps complete)
- [x] Step 1 — Core tools installed (git, java, docker, gcloud, kubectl, jmeter — gcloud/kubectl/jmeter verification was still pending as of the last chat session, confirm status first)
- [x] Step 2 — Repo skeleton + README
- [ ] Step 3 — First JMeter test plan (.jmx), run from CLI, committed
- [ ] Step 4 — Dockerize JMeter
- [ ] Step 5 — Local Kubernetes cluster, distributed JMeter (master/worker pods)
- [ ] Step 6 — Jenkins install, connect to this repo via webhook
- [ ] Step 7 — Jenkinsfile: build → deploy → test → collect results
- [ ] Step 8 — Visualization: InfluxDB + Grafana dashboards
- [ ] Step 9 — Full loop: git push triggers everything automatically
- [ ] Step 10 — Stretch: same k8s manifests against real GKE free-tier cluster

## First thing to do in a new session
Run the six-tool verification (one command at a time, not chained with `&&` if in PowerShell):
```
git --version
java -version
docker --version
gcloud --version
kubectl version --client
jmeter --version
```
Confirm all six are clean before starting Step 3. If any fail, check `docs/SETUP_LOG.md` first — the fix may already be documented there.
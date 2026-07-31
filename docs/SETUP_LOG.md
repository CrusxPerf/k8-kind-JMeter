# Setup log

Chronological record of local environment setup on Windows. Kept so the install path is reproducible and so issues aren't re-debugged from scratch later.

## Step 1 — Core tools install

**Machine**: fresh Windows laptop, nothing pre-installed.

### Installed via winget (PowerShell, Admin)
```powershell
winget install --id Git.Git -e
winget install --id Docker.DockerDesktop -e
winget install --id Google.CloudSDK -e
```

### Issues hit and fixes

1. **`EclipseAdoptium.Temurin17.JDK` — package not found.**
   Correct winget id needs an extra dot: `EclipseAdoptium.Temurin.17.JDK`.
   Not reinstalled — machine already had **Java 24** (Temurin/OpenJDK 24.0.2) present from another source, and it runs JMeter fine for HTTP load testing. Left as-is. Revisit only if a real compatibility error shows up.

2. **`docker` / `gcloud` "not recognized" immediately after install.**
   Cause: winget updates the system PATH, but an already-open terminal keeps its old PATH in memory.
   Fix: close and reopen the terminal (new process picks up the refreshed PATH).

3. **Docker Desktop needs WSL2 + a manual first launch.**
   Installing the app isn't enough.
   ```powershell
   wsl --install
   ```
   → requires a **reboot** before WSL2 is actually usable ("Changes will not be effective until the system is rebooted").
   After reboot: launch Docker Desktop from the Start Menu once manually to complete its setup wizard. Docker Desktop must stay running in the background for `docker` commands to work.

4. **`kubectl` not a standalone winget package.**
   It comes from gcloud:
   ```powershell
   gcloud components install kubectl
   ```
   First attempt showed "Restarting command" mid-install (likely a self-update loop) — re-ran after reboot to confirm it completed cleanly.

5. **`gcloud --version` failing on Python.**
   Error: *"Python was not found; run without arguments to install from the Microsoft Store..."* — Windows was redirecting the `python` command to a Microsoft Store install stub instead of a real interpreter, which broke gcloud (gcloud's CLI is itself Python-based).
   Fix in progress:
   - Try `gcloud components reinstall` first (lets gcloud provision its own bundled Python).
   - If that doesn't resolve it, install Python directly: `winget install --id Python.Python.3.12 -e`, reopen terminal.
   - Regardless, disable the Store redirect: Windows search → "Manage app execution aliases" → turn off `python.exe` / `python3.exe`.

6. **JMeter is a manual install, not a package manager install.**
   - Download binaries zip from https://jmeter.apache.org/download_jmeter.cgi
   - Extract to `C:\tools\apache-jmeter-5.6.3`
   - Add `C:\tools\apache-jmeter-5.6.3\bin` to system PATH via "Edit the system environment variables"

7. **PowerShell doesn't support `&&`.**
   `&&` is Bash syntax. Switched to **Git Bash** (installed alongside Git) as the primary terminal for this project going forward — matches the shell syntax used in this repo's scripts and in every step of this guide.

### Verification command (run in Git Bash, one at a time — not chained — so one failing tool doesn't hide the results of the rest)
```bash
git --version
java -version
docker --version
gcloud --version
kubectl version --client
jmeter --version
```

**Status as of this commit**: git, java, docker confirmed working. gcloud blocked on the Python issue above (fix in progress). kubectl and jmeter not yet re-verified after reboot.

---

## Step 2 — Repo skeleton

Created folder structure and `.gitignore`. See root `README.md` for the layout and roadmap.

---

## Step 1 follow-up — full six-tool verification (2026-07-31)

Revisited the two items left pending above.

1. **gcloud Python issue resolved itself.** `gcloud --version` now runs clean (Google Cloud SDK 578.0.0, includes bundled `kubectl 1.35.3`). Turns out gcloud ships/uses its own bundled Python interpreter, so it never actually needed the system `python` command to be fixed. No action taken beyond re-testing.

2. **System `python` Store-alias stub — fixed.** Root cause matched the original note: Windows "App execution aliases" was intercepting `python`/`python3` and redirecting to a Microsoft Store install stub instead of the real interpreter, even after Python 3.12 was installed and added to PATH. Fix: Windows Search → "Manage app execution aliases" → turned off **App Installer (python.exe)** and **App Installer (python3.exe)**. `python --version` now correctly resolves (reports 3.13.7 — a newer install than the 3.12 originally added to PATH; not investigated further since it works).

3. **JMeter PATH entry is correct, but doesn't apply mid-session.** `C:\tools\apache-jmeter-5.6.3\bin` (containing `jmeter.bat`) is correctly present in the Windows **User** PATH (confirmed via `[Environment]::GetEnvironmentVariable("Path","User")`). The binary itself works fine (`jmeter --version` → 5.6.3, confirmed via full path). But bare `jmeter` did not resolve inside the active Claude Code session even after the user closed and reopened their terminal — because the Bash/PowerShell tool processes used by that session are long-lived and cache the PATH from when *that session* started, not the terminal window. **Fix requires starting a genuinely new Claude Code session** (not just a new terminal window) for `jmeter` to resolve bare within tool calls. Workaround used in the meantime: call the full path `C:\tools\apache-jmeter-5.6.3\bin\jmeter.bat`.

**Status: all six core tools now verified clean** — git 2.55.0, java 24.0.2, docker 29.6.2, gcloud 578.0.0, kubectl v1.36.1 (client), jmeter 5.6.3. Step 1 fully closed out.

---

## Step 3 — First JMeter test plan

Hand-authored `jmeter/tests/basic-test-plan.jmx` (not built via the JMeter GUI) — a Thread Group (5 users, 5s ramp-up, 2 loops = 10 requests) issuing a `GET /` against **blazedemo.com**, with an HTTP Request Defaults config element, a custom User-Agent header, a Response Assertion on HTTP 200, and a Summary Report listener.

**Target choice**: blazedemo.com — a demo site BlazeMeter built and hosts specifically for people to practice load-testing tools against. Deliberately avoided pointing a "basic" test at an arbitrary public site; kept the load light (10 requests total) regardless, since it's still a shared resource.

Ran from CLI in non-GUI mode:
```bash
jmeter -n -t jmeter/tests/basic-test-plan.jmx -l jmeter/results/basic-test-plan-result.jtl -j jmeter/results/basic-test-plan-run.log
```
Result: 10/10 requests succeeded (200 OK), 0 errors, avg 994ms. Verified the `.jtl` had real rows (not just a header) before treating the step as done. `.jtl` and run log stay untracked per `.gitignore` (`jmeter/results/*`) — only the `.jmx` source is committed.

**Gotcha**: running `jmeter --version` from the repo root (rather than `-l`-directing a run) drops a stray `jmeter.log` in the current working directory. `.gitignore` had `*.jmeter.log` but not plain `jmeter.log` — added the latter pattern too.

---

## Step 4 — Dockerize JMeter

Wrote `docker/jmeter/Dockerfile`: `eclipse-temurin:17-jre-jammy` base, downloads JMeter 5.6.3 directly from `archive.apache.org` (not COPYing the host install), so the image is reproducible on any machine — including future GKE nodes, not just this laptop. `.jmx` test plans and `.jtl` results are mounted as volumes at run time rather than baked into the image, so one image works for any test plan and later plugs into K8s ConfigMaps for the test file.

Built and tagged locally:
```bash
docker build -t perf-automation/jmeter:5.6.3 -f docker/jmeter/Dockerfile docker/jmeter/
```

**Gotcha — Git Bash + `docker run` path mangling.** Running the container from Git Bash with a command like:
```bash
docker run --rm -v "$(pwd)/jmeter/tests:/jmeter/tests" ... jmeter -n -t /jmeter/tests/basic-test-plan.jmx ...
```
failed with `The file /jmeter/C:/Program Files/Git/jmeter/tests/basic-test-plan.jmx doesn't exist`. Cause: MSYS2 (which Git Bash is built on) auto-rewrites any argument that looks like an absolute POSIX path (`/jmeter/...`) into a Windows path *before* handing it to `docker`, even when that path is meant to be interpreted **inside the container**, not on the host. Two ways to avoid it: set `MSYS_NO_PATHCONV=1` for the command, or just run `docker run` from **PowerShell** instead (no path rewriting there). Used PowerShell going forward for any `docker run` invocation with in-container paths as arguments.

Verified end to end: ran the containerized image against the committed `jmeter/tests/basic-test-plan.jmx` (mounted in) writing to `jmeter/results/docker-run-result.jtl` (mounted out). 10/10 requests succeeded, 0 errors — confirms the image can execute committed test plans identically to the local JMeter install.

---

## Step 5 — Local Kubernetes cluster

**Local cluster tool decision: Kind, not Minikube.** Both are fully open source and Kubernetes-org maintained, so that wasn't the deciding factor. Reasons for Kind specifically:
- Runs nodes as plain Docker containers — no separate VM driver needed, and Docker Desktop is already installed and working.
- It's the same tooling upstream Kubernetes uses for its own conformance testing, so cluster behavior stays close to a "real" cluster rather than being shaped by Minikube's addon/dashboard/tunnel layer — matters for the goal of writing manifests once and later pointing them at real GKE without surprises.
- Fast create/teardown (seconds), trivial multi-node config via one YAML file if the master/worker JMeter split ever needs separate simulated nodes.

### Installed Kind via winget
```powershell
winget install --id Kubernetes.kind -e
```

**Gotcha (same pattern as JMeter in Step 1)**: winget reported "Path environment variable modified; restart your shell to use the new value." The active Claude Code session's shell processes don't pick this up mid-session — `kind` doesn't resolve bare until a genuinely new session/terminal is started. Verified the install worked in the meantime via the full path:
```
C:\Users\santo\AppData\Local\Microsoft\WinGet\Packages\Kubernetes.kind_Microsoft.Winget.Source_8wekyb3d8bbwe\kind.exe --version
```
→ `kind version 0.32.0`. Confirmed working; bare `kind` will resolve normally once a fresh terminal/session is opened.

### Created the local cluster

Wrote `k8s/kind-cluster-config.yaml` — single control-plane node, cluster name `perf-automation`. Kept to one node for now: the "master/worker" split in Step 5's goal refers to JMeter's own distributed-testing architecture (a JMeter master pod driving JMeter worker pods), which is a pod-scheduling concern, not a K8s-node-count concern — a single-node cluster can schedule multiple pods just fine. Not a portable manifest (Kind-specific), so it lives at the top of `k8s/`, separate from `base/`/`overlays/` which target both local and GKE.

```powershell
kind create cluster --config k8s\kind-cluster-config.yaml
```

Node came up `NotReady` for the first ~30s while CNI (kindnet) and CoreDNS finished initializing — expected, not an error. Waited on it explicitly (`kubectl wait --for=condition=Ready node --all --timeout=90s`) rather than assuming success from `kind create cluster` returning 0. Confirmed:
- `kubectl get nodes` → `perf-automation-control-plane` / `Ready`
- `kubectl get pods -A` → all `kube-system` pods (`coredns` x2, `etcd`, `kindnet`, `kube-apiserver`, `kube-controller-manager`, `kube-proxy`, `kube-scheduler`) plus `local-path-storage` provisioner all `Running`

Context `kind-perf-automation` is now the active `kubectl` context on this machine.

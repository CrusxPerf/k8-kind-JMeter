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

### GUI for cluster/pod status — Freelens

Wanted a graphical way to browse the cluster instead of only `kubectl`. "Lens" now splits three ways: **Mirantis.Lens** (original, now requires account sign-in, some features paid — no longer fully open source in practice), **OpenLens** (community rebuild of the pre-Mirantis codebase), and **Freelens** (newer, actively-maintained MIT-licensed fork built specifically in response to the Mirantis changes, no account needed). Went with **Freelens** to match the same open-source reasoning as the Kind-over-Minikube call.

```powershell
winget install --id Freelensapp.Freelens -e
```
Installed to `C:\Users\santo\AppData\Local\Programs\Freelens\Freelens.exe`. Reads kubeconfig automatically — the `kind-perf-automation` context showed up with no extra setup. Not logged as a pipeline dependency (unlike git/java/docker/gcloud/kubectl/jmeter/Kind) since it's a local dev convenience with no bearing on reproducibility.

**Docker Desktop's own Kubernetes dashboard note**: it only has visibility into Docker Desktop's *built-in* Kubernetes (Settings → Kubernetes), not Kind clusters — Kind is a fully separate cluster that just happens to run its nodes as Docker containers. Docker Desktop's Containers tab shows the `perf-automation-control-plane` container, but only at the container level, not pod/deployment level.

### Distributed JMeter (master/worker pods)

Design: a headless Service + StatefulSet for workers (JMeter's remote-testing protocol needs to address each worker directly by host — a normal load-balanced Service would just round-robin to one worker instead of registering all of them), and a Job (not a Deployment) for the master, since a test run is a one-off task that should exit when done. Manifests in `k8s/base/`, wired with Kustomize (`kubectl apply -k`), matching the base/overlays layout the repo structure already anticipated for eventually targeting both local Kind and GKE from the same manifests.

**Gotcha 1 — Kind nodes don't see host-built Docker images.** Kind nodes run their own isolated containerd, separate from the host Docker Engine's image cache. A `docker build` on the host is invisible to the cluster until explicitly loaded in:
```powershell
kind load docker-image perf-automation/jmeter:5.6.3 --name perf-automation
```
Otherwise pods sit in `ImagePullBackOff` — there's no registry to pull from either, since it's a purely local tag.

**Gotcha 2 — kubectl's embedded Kustomize blocks file references outside the kustomization root.** Originally tried a `configMapGenerator` in `k8s/base/kustomization.yaml` pointing at `../../jmeter/tests/basic-test-plan.jmx` (to avoid duplicating the test plan content into a hand-written ConfigMap). `kubectl kustomize` refused: `security; file '...' is not in or below 'k8s\base'`. The `--load-restrictor` override that used to exist for the standalone `kustomize` CLI isn't available through `kubectl`'s embedded version. Fix: generate the ConfigMap directly from the committed file as a separate `kubectl create configmap --from-file=...` step (documented in a comment in `kustomization.yaml`) rather than through the generator — still a single source of truth, just applied outside the kustomization.

**Gotcha 3 — JMeter 5.x's RMI link is SSL-secured by default and needs a keystore we don't have.** `jmeter-server` failed immediately: `java.rmi.server.ExportException: ... FileNotFoundException: rmi_keystore.jks`. Fix: `-Jserver.rmi.ssl.disable=true` on **both** worker and master (the master also exports an RMI object for the result-callback link, so it hits the same keystore requirement without the flag). Also caught mid-build: `server.rmi.*` are JMeter's own properties (`-J` prefix), not JVM system properties (`-D`) — only `java.rmi.server.hostname` (the actual `java.rmi` package setting, needed so each worker advertises its real pod IP rather than a default the master can't reach) is a genuine `-D` system property.

Deploy sequence used (documented here since it's not yet wired into a script/pipeline — that's Step 6/7's job; updated in Step 8 to include the InfluxDB service and `__RELEASE__` substitution, see below):
```powershell
kind load docker-image perf-automation/jmeter:5.6.3 --name perf-automation
kubectl create namespace jmeter --dry-run=client -o yaml | kubectl apply -f -
kubectl apply -f k8s/base/influxdb-external-service.yaml -n jmeter
sed 's|__RELEASE__|adhoc|' jmeter/tests/basic-test-plan.jmx > rendered-test-plan.jmx
kubectl create configmap jmeter-test-plan -n jmeter --from-file=basic-test-plan.jmx=rendered-test-plan.jmx --dry-run=client -o yaml | kubectl apply -f -
kubectl apply -f k8s/base/jmeter-worker-service.yaml -n jmeter
kubectl apply -f k8s/base/jmeter-worker-statefulset.yaml -n jmeter
kubectl rollout status statefulset/jmeter-worker -n jmeter --timeout=90s
sed 's/__REMOTE_HOSTS__/jmeter-worker-0.jmeter-worker/' k8s/base/jmeter-master-job.yaml | kubectl apply -n jmeter -f -
kubectl wait --for=condition=Complete job/jmeter-master -n jmeter --timeout=120s
```

**Verified**: master log showed `Configuring remote engine: jmeter-worker-0.jmeter-worker` / `jmeter-worker-1.jmeter-worker`, both engines started and finished, combined summary `20 in 00:00:05 ... Err: 0 (0.00%)` — 10 requests from each worker against blazedemo.com, all successful. Confirms the master correctly drove both remote workers rather than just running locally.

**Known gap, not yet solved**: the master Job's results `.jtl` lives in an `emptyDir` on the (now-completed) Job pod — `kubectl cp` needs a running container, so it can't be pulled out after the Job finishes. Fine for this step (log output was enough to verify the distributed run), but real results persistence (PVC, or push straight to InfluxDB) is Step 8's concern, not solved here.

**Retroactive correction (found in Step 7)**: the `kubectl wait --for=condition=Ready pod -l app=jmeter-worker` command originally used above (now corrected to `kubectl rollout status` in the sequence above) has a real race — it snapshots the matching pod list at call time, and since a StatefulSet only creates pod-1 once pod-0 is Ready, it can return having only ever known about pod-0. It happened not to bite here because running each command as a separate manual step left enough natural delay for pod-1 to exist and become ready anyway. It bit immediately once the same sequence ran back-to-back in the Jenkins pipeline (see Step 7) — the master failed with `Unknown host: jmeter-worker-1.jmeter-worker` because the master Job was created before worker-1 was even up.

---

## Step 6 — Jenkins

**Deployment choice**: ran Jenkins as a Docker container rather than a native Windows install, consistent with how the rest of the stack is built:
```bash
docker run -d --name jenkins --network kind -p 8080:8080 -p 50000:50000 -v jenkins_home:/var/jenkins_home jenkins/jenkins:lts
```
Attached to the `kind` Docker network (not the default bridge) so Jenkins can reach the Kind cluster's API server directly via its internal container address later, once Step 7 needs to `kubectl apply` from a pipeline — the host-mapped `localhost:<port>` kubeconfig only works from the host itself, not from another container. `jenkins_home` is a named volume so config/jobs survive container restarts.

Retrieved the initial admin password from the container log (`docker logs jenkins`) and handed the unlock/admin-account-creation steps to the user directly — account creation and password entry through a web form aren't something to automate on someone's behalf, even for local tooling.

**Trigger decision: manual only, no webhook, no Poll SCM.** Originally scoped as "connect via webhook," but reconsidered: a real GitHub webhook needs GitHub's servers to reach Jenkins over the public internet, which a `localhost` Jenkins on a laptop can't do without something like `ngrok` — extra moving parts and public exposure of a fresh, lightly-secured Jenkins instance. More importantly, it doesn't fit how this pipeline will actually be used: load tests shouldn't fire on every commit the way unit tests do (expensive, disruptive to whatever's being tested); they get triggered on demand or on a schedule. Landed on **pure manual trigger** — the user clicks "Build Now" when they actually want to run a load test. No `triggers {}` block in the Jenkinsfile at all.

**Repo is private**: confirmed via unauthenticated GitHub API call (`curl https://api.github.com/repos/CrusxPerf/performance-automation-framework` → `404 Not Found`, which is what GitHub returns for private repos to unauthenticated requests, same as a nonexistent repo). This means Jenkins needs a credential just to clone it — a GitHub Personal Access Token (fine-grained, scoped to this repo only, Contents: Read-only), added as a Jenkins "Username with password" credential (password field = the PAT). Token generation and Jenkins credential entry are both user-driven steps (GitHub account action + Jenkins UI form) — not something to do on the user's behalf.

Added `jenkins/Jenkinsfile` — minimal placeholder (`Checkout` + a verification `echo`) to prove the SCM connection and manual trigger work end to end before Step 7 replaces it with the real build → deploy → test → collect pipeline.

### Job setup and troubleshooting

Created a Pipeline job (`load-test`) with "Pipeline script from SCM" pointing at this repo, script path `jenkins/Jenkinsfile`, no Build Triggers checked. Hit two real issues getting the first build green:

1. **`Invalid username or token. Password authentication is not supported for Git operations.`** — looked like a bad token at first, but the actual cause was the job's Git SCM **Credentials** dropdown defaulting to `- none -`, meaning Jenkins was attempting an unauthenticated clone of a private repo regardless of what credential existed. Fix: explicitly select the credential in the job's SCM config (it doesn't get auto-selected just because one exists), then Save.

2. **`Unable to find jenkins/Jenkinsfile from git ...`** (after auth was fixed) — the `Jenkinsfile` commit existed locally but hadn't actually been pushed to GitHub yet, so Jenkins was cloning a remote that didn't have the file. Fix: push the commit. Reinforces the existing convention here (commit + push together) — a local-only commit is invisible to anything that clones from the remote, Jenkins included.

**First successful build**: cloned via the `github-perf-automation` credential (fine-grained PAT, Contents: Read-only, scoped to just this repo), ran `Checkout` + `Verify` stages, `Finished: SUCCESS`. Confirms: Jenkins can pull this private repo on demand and run a pipeline defined in it, with zero automatic triggers.

---

## Step 7 — Real pipeline: build → deploy → test → collect → teardown

**Scope decision**: on the user's instruction, teardown is the *entire Kind cluster*, not just the JMeter pods, at the end of every run (success or failure) — the pipeline recreates it from scratch each time rather than leaving it running between tests.

### Giving Jenkins the tools it needs

The stock `jenkins/jenkins:lts` container had none of `docker`, `kubectl`, or `kind` installed, and no access to the host's Docker daemon — needed all three now that the pipeline actually builds images and manages the cluster, not just checks out a repo.

Added `docker/jenkins/Dockerfile` — extends the official image with `docker-ce-cli`, `kubectl`, and `kind` binaries. Docker access is **Docker-outside-of-Docker**: mount the host's socket into the container and use the CLI against it, no nested Docker daemon.

Rebuilt the running Jenkins container from this image, keeping the existing `jenkins_home` named volume (so the admin account, GitHub credential, and `load-test` job the user already configured through the UI didn't need to be redone):
```powershell
docker stop jenkins; docker rm jenkins
docker run -d --name jenkins --network kind -p 8080:8080 -p 50000:50000 -v jenkins_home:/var/jenkins_home -v /var/run/docker.sock:/var/run/docker.sock -u root perf-automation/jenkins:lts
```
Ran as root (`-u root`) rather than fussing with matching the docker socket's group GID inside the container — acceptable for a single-user local dev setup, not something to carry into a real shared/production Jenkins. Verified all three CLIs work and the socket is actually reachable (not just that the binaries exist): `docker exec jenkins docker ps` correctly listed both the Jenkins container itself and the Kind node container running on the host.

Deleted the Kind cluster that had been running since Step 5 — from here on the pipeline owns the cluster's full lifecycle, so there's no reason for one to just sit around outside of a pipeline run.

### The reachability gotcha this setup was already anticipating

`kind create cluster`, when run *from inside* the Jenkins container, writes a kubeconfig pointing at `127.0.0.1:<host-mapped-port>` by default — that's the **real host's** loopback address, not the Jenkins container's own. From inside Jenkins, `127.0.0.1` means Jenkins itself, so that kubeconfig is unreachable there even though `kind create cluster` ran successfully.

This is exactly why Jenkins was put on the `kind` Docker network back in Step 6 (logged then as a forward-looking decision, now paid off): containers on that shared user-defined network can resolve each other by container name via Docker's embedded DNS. Fix: after creating the cluster, generate the **internal** kubeconfig instead (`kind get kubeconfig --name perf-automation --internal`), which addresses the node by its container name (`perf-automation-control-plane`) rather than `127.0.0.1`, and point `KUBECONFIG` at that file for the rest of the pipeline. `kind load docker-image` doesn't hit this problem — it talks to the Docker socket directly, not the Kubernetes API, so it's unaffected by which network Jenkins is on.

### Pipeline structure (`jenkins/Jenkinsfile`)

Stages: Checkout → Build JMeter image → Create Kind cluster (+ internal kubeconfig) → Load image into cluster → Deploy JMeter workers (namespace, ConfigMap from the committed `.jmx`, headless Service, StatefulSet, wait for Ready) → Run load test (apply the master Job, wait for Complete — no `|| true` here, so a real test failure/timeout correctly fails the build).

`post { always { ... } }` is what satisfies "capture all events and exceptions, then tear down" regardless of where the pipeline stopped: collects `kubectl get all`, `kubectl describe job/jmeter-master`, `kubectl logs` from the master and both named workers, and `kubectl get events` (catches K8s-level failures like scheduling/crash issues, not just JMeter's own output) into `logs/*.log`, archives them as Jenkins build artifacts (so they survive after the cluster — and the pods' logs with it — are gone), then deletes the cluster unconditionally.

**Known, intentional gap**: this captures JMeter's stdout (throughput/error-rate summary lines, exceptions) via `kubectl logs`, but not the raw `.jtl` results file — pulling that off a completed Job pod isn't reliable (`kubectl cp` needs a running container), and building a workaround (keep-alive sleep, PVC) isn't worth the fragility here. The real fix is Step 8: JMeter's InfluxDB backend listener pushes results directly over the network as the test runs, sidestepping file extraction from an ephemeral pod entirely. Deferred on purpose, not overlooked.

### Gotcha — git "dubious ownership" masquerading as "not in a git directory"

First real pipeline run failed immediately, before even reaching our own stages, with:
```
hudson.plugins.git.GitException: Command "git config remote.origin.url ..." returned status code 128:
stderr: fatal: not in a git directory
```
This happens during Jenkins' own lightweight fetch of the Jenkinsfile content (`GitSCMFileSystem`), which uses a cache directory under `/var/jenkins_home/caches/git-<hash>/`.

Root cause: that cache repo's files were created by uid 1000 (the image's default `jenkins` user) during earlier runs of the *previous* container. The container now runs as root (`-u root`, for docker.sock access — logged above). Modern git refuses to operate on a repository owned by a different user than the one running the command (the "dubious ownership" protection) — but instead of surfacing its usual explicit error message here, it manifested as git behaving as if no `.git` existed at all in a perfectly valid repo. Confirmed by reproducing directly: `git config -f <path>/.git/config remote.origin.url` (reads the file explicitly) worked fine and showed correct content; the same command without `-f`, run with cwd set to that exact directory, failed with the exact same "not in a git directory" error.

Fix: `git config --system --add safe.directory '*'` — added as a `RUN` step in `docker/jenkins/Dockerfile` (not applied ad hoc via `docker exec`, which would only patch the running container's writable layer and be silently lost on the next recreation) so it's baked into the image and survives rebuilds. Rebuilt the image, recreated the container against the same `jenkins_home` volume, confirmed the setting persisted (`docker exec jenkins git config --system --get-all safe.directory` → `*`).

### Gotcha — `kubectl wait -l <selector>` races StatefulSet's sequential pod creation

Next real run got through Checkout, image build, cluster creation, image load, and worker deployment cleanly, but the "Run load test" stage timed out: `error: timed out waiting for the condition on jobs/jmeter-master`.

Diagnosed without logging into the Jenkins UI — build artifacts are archived to disk, readable straight from the container filesystem: `docker exec jenkins cat /var/jenkins_home/jobs/load-test/builds/<n>/archive/logs/master.log`. That showed:
```
Configuring remote engine: jmeter-worker-0.jmeter-worker
Configuring remote engine: jmeter-worker-1.jmeter-worker
Unknown host: jmeter-worker-1.jmeter-worker; nested exception is:
	java.net.UnknownHostException: jmeter-worker-1.jmeter-worker
```
`final-state.log` showed both worker pods genuinely `2/2 Running` by the time the job failed — so this wasn't a real deployment problem, it was a **timing race**. `worker-1.log`'s own startup timestamp was within a second of the master's DNS lookup failure. Root cause: `kubectl wait --for=condition=Ready pod -l app=jmeter-worker` resolves the matching pod list once, at the moment it's invoked. A StatefulSet with default `OrderedReady` policy creates pod-1 only *after* pod-0 becomes Ready — so if the wait command runs before pod-1's object even exists yet, it can return successfully having only ever known about pod-0, and the pipeline races ahead to create the master Job before worker-1 exists or is DNS-resolvable via the headless Service.

This is exactly why the equivalent manual command back in Step 5 didn't show the bug: running each `kubectl` command as a separate manual step left enough natural delay for pod-1 to exist regardless. Running the same sequence back-to-back inside a pipeline removed that accidental buffer.

Fix: replace the pod-label wait with `kubectl rollout status statefulset/jmeter-worker -n jmeter --timeout=120s`, which correctly waits for the StatefulSet's full desired replica count (`spec.replicas` vs `status.readyReplicas`), not just whatever pod objects happen to exist at call time. Corrected in both `jenkins/Jenkinsfile` and the reference command sequence logged under Step 5 above.

### `WORKER_COUNT` build parameter

Added a `parameters { string(name: 'WORKER_COUNT', defaultValue: '1', ...) }` to the Jenkinsfile so the number of JMeter worker pods is chosen per run instead of being fixed in the manifest, defaulting to 1.

Two places needed to change based on this, not just the replica count:
- `kubectl scale statefulset/jmeter-worker -n jmeter --replicas=${params.WORKER_COUNT}` after applying the StatefulSet (whose committed YAML now defaults to `replicas: 1`, since that's the new baseline for a plain `kubectl apply` outside Jenkins).
- The master Job's `-R` flag needs every remote engine's hostname listed explicitly (`jmeter-worker-0.jmeter-worker,jmeter-worker-1.jmeter-worker,...`), not just a count. `k8s/base/jmeter-master-job.yaml` now has a `__REMOTE_HOSTS__` placeholder there instead of a hardcoded list; the pipeline builds the actual comma-separated list in Groovy from `WORKER_COUNT` and substitutes it with `sed` before `kubectl apply`. A standalone `kubectl apply -f k8s/base/jmeter-master-job.yaml` would now fail (literal `__REMOTE_HOSTS__` isn't a valid hostname) — the file's header comment documents the `sed` substitution needed for a manual run.

The `post{always}` log collection loop was also switched from two hardcoded `kubectl logs jmeter-worker-0` / `jmeter-worker-1` calls to a Groovy loop over `0..<WORKER_COUNT`, so log capture always matches however many workers actually ran.

### Gotcha — `(0..<n).each{}` around a `sh` step crashes Jenkins' pipeline engine

First real run with the parameter (`WORKER_COUNT=1`) actually **succeeded at the load test itself** — `kubectl wait --for=condition=Complete job/jmeter-master` reported `job.batch/jmeter-master condition met`. But the build still finished `FAILURE`, and the cluster was left running afterward instead of being torn down.

Cause: the `post{always}` log-collection loop used `(0..<(params.WORKER_COUNT as Integer)).each { i -> sh "..." }`. Jenkins' declarative pipeline runs on a CPS (continuation-passing style) engine that checkpoints/serializes its execution state around every `sh` step (so a build can survive a Jenkins restart mid-run). A Groovy `IntRange` kept alive across that checkpoint inside an `.each{}` closure isn't serializable in that scheme: `java.io.NotSerializableException: groovy.lang.IntRange`. That exception aborted the `script{}` block **before** it reached `archiveArtifacts` or `kind delete cluster`, both of which sit after it in the same `post.always` block — so the cluster kept running, unnoticed, until manually caught and deleted (`kind delete cluster --name perf-automation`).

Fix: a plain `for (int i = 0; i < n; i++) { sh "..." }` instead of `(0..<n).each { }`. Jenkins' CPS transform handles ordinary `for` loops natively, with no closure/range object needing to survive the checkpoint. The `Run load test` stage's similar-looking `(0..<n).collect { ... }.join(',')` was never affected by this, for a specific reason: it builds a plain `String` and only calls `sh` *after* the collect/join finishes, so no Range object is alive at the moment `sh` triggers a checkpoint — the closure-with-embedded-`sh` pattern is what's unsafe here, not ranges/closures in general.

**Lesson for any future loop-over-`sh` in this Jenkinsfile**: use a `for` loop, not `.each {}`, whenever the closure body itself calls `sh`.

### Step 7 verified end to end

Build #13, `WORKER_COUNT=1` (default): `Finished: SUCCESS`. Every stage ran clean — Checkout, Build JMeter image, Create Kind cluster, Load image into cluster, Deploy JMeter workers (scaled to 1, `rollout status` confirmed), Run load test (`job.batch/jmeter-master condition met`), log collection + `archiveArtifacts`, then `kind delete cluster` succeeded. Archived `master.log` confirmed the actual test ran correctly: `Configuring remote engine: jmeter-worker-0.jmeter-worker` → `10 in 00:00:05 ... Err: 0 (0.00%)`. Cluster confirmed gone afterward (`docker ps` shows no `perf-automation-control-plane`).

Step 7 is done: a single manually-triggered Jenkins build now builds the image, stands up a fresh Kind cluster, runs a distributed JMeter load test at a chosen worker count, captures logs/events as build artifacts, and tears the whole cluster down again — pass or fail.

---

## Step 8 — Visualization: InfluxDB + Grafana

**Deployment location decision (user call): persistent Docker containers, same pattern as Jenkins — not inside the Kind cluster.** The Kind cluster gets deleted entirely after every pipeline run (Step 7's design). If InfluxDB/Grafana lived inside it, every run would wipe all historical results along with the cluster — defeating the entire point of a trend dashboard. Standalone containers on the `kind` Docker network, with named volumes, survive across runs exactly like Jenkins already does.

### InfluxDB version: 1.8, not 2.x

JMeter's built-in Backend Listener (`InfluxdbBackendListenerClient`) writes via InfluxDB's **v1** HTTP API — line protocol POSTed to `/write?db=<name>`. InfluxDB 2.x replaced that with a completely different bucket/org/token model; pointing the stock JMeter listener at a 2.x instance without a compatibility shim just doesn't work. Pinned `influxdb:1.8` in `visualization/docker-compose.yml` for exactly this reason, with `INFLUXDB_DB: jmeter` so the database exists automatically on first startup (verified: `docker exec influxdb influx -execute "SHOW DATABASES"` → `jmeter`).

### `visualization/docker-compose.yml`

First use of Compose in this repo — everything before this was raw `docker run` (Jenkins) or `kubectl apply` (JMeter). Chose Compose here specifically because it's two related, persistent services (InfluxDB + Grafana) that need to come up together with a shared network and volumes; version-controlling that as one file beats accumulating more imperative `docker run` commands that only exist as copy-paste snippets in this log. Left Jenkins itself as-is (not migrated to Compose) — out of scope for "visualization," and no reason to touch a working setup.

Grafana's InfluxDB datasource is auto-provisioned (`visualization/grafana/provisioning/datasources/influxdb.yml`) rather than clicked through the UI — confirmed via `docker logs grafana`: `msg="inserting datasource from configuration" name=InfluxDB-JMeter`. A dashboard-provisioning directory is wired up too (`visualization/grafana/provisioning/dashboards/`), currently empty — the starter dashboard JSON is still to come.

### Gotcha (verified, not just assumed) — pods reaching a container outside the cluster

JMeter pods run inside the Kind node's own pod network (10.244.0.0/16, CNI-managed) — they are **not** themselves containers directly attached to the `kind` Docker network the way Jenkins/InfluxDB/Grafana are, so they can't resolve sibling container names via Docker's embedded DNS the way those containers can resolve each other.

Bridged this with a Kubernetes `ExternalName` Service (`k8s/base/influxdb-external-service.yaml`): `influxdb.jmeter.svc.cluster.local` → CoreDNS returns a CNAME to `influxdb` → that name then resolves through whatever DNS chain the *node container itself* already has working (Docker's embedded DNS for containers on a shared user-defined network). This was genuinely uncertain going in — didn't assume it would work, tested it directly before committing to the approach: spun up a throwaway Kind cluster, ran a debug pod, and confirmed both DNS resolution (`getent hosts influxdb.jmeter.svc.cluster.local`) and an actual HTTP round-trip (`wget http://influxdb.jmeter.svc.cluster.local:8086/ping` → real `HTTP/1.1 204 No Content` from InfluxDB, `X-Influxdb-Version: 1.8.10`) before writing it into the real manifests. Torn down that throwaway cluster afterward.

### JMeter-side wiring: Backend Listener + `RELEASE` build parameter

Added a `BackendListener` element to `jmeter/tests/basic-test-plan.jmx` (`org.apache.jmeter.visualizers.backend.influxdb.InfluxdbBackendListenerClient`), pointed at `http://influxdb.jmeter.svc.cluster.local:8086/write?db=jmeter`, `summaryOnly=false` (per-sampler-label metrics, not just an aggregate, for a useful per-transaction dashboard breakdown), `measurement=jmeter`.

Also added a `RELEASE` Jenkins build parameter (default `adhoc`) at the user's request, so results in InfluxDB can be filtered/compared by release in Grafana. The listener's `application` field — an indexed InfluxDB tag, exactly the right place for a value you want to filter/group by — holds a `__RELEASE__` placeholder in the committed `.jmx`, substituted by the pipeline before the file becomes the `jmeter-test-plan` ConfigMap:
```groovy
sh "sed 's|__RELEASE__|${params.RELEASE}|' jmeter/tests/basic-test-plan.jmx > rendered-test-plan.jmx"
sh "kubectl create configmap jmeter-test-plan -n ${NAMESPACE} --from-file=basic-test-plan.jmx=rendered-test-plan.jmx --dry-run=client -o yaml | kubectl apply -f -"
```
Used `|` as the `sed` delimiter here, not `/` (already used for the `__REMOTE_HOSTS__` substitution) — a release label containing a slash (a date, `v1.2/rc1`, etc.) would otherwise break `sed`'s own syntax. `RELEASE` also gets folded into `currentBuild.description` alongside the existing pass/fail summary, so which release a run's results belong to is visible without opening the build at all.

### End-to-end run confirmed data actually lands in InfluxDB

Build #16, `RELEASE=v1`: `Finished: SUCCESS`. Confirmed via `docker exec influxdb influx -database jmeter -execute "SHOW MEASUREMENTS"` → `jmeter`, `events` — the Backend Listener really did write data, not just run without erroring.

Inspected the **actual** schema before building any dashboard, rather than guessing from memory:
```
docker exec influxdb influx -database jmeter -execute "SHOW FIELD KEYS FROM jmeter"
docker exec influxdb influx -database jmeter -execute "SHOW TAG KEYS FROM jmeter"
docker exec influxdb influx -database jmeter -execute "SELECT * FROM jmeter LIMIT 5"
```
Measurement `jmeter` — tags: `application` (the `RELEASE` value), `statut` (`all` / `ok` / `ko`), `transaction` (`all`, `internal`, or the sampler label e.g. `GET Home Page`). Fields: `avg`, `count`, `countError`, `min`, `max`, `pct90.0`, `pct95.0`, `pct99.0`, `rb`/`sb` (bytes), plus some internal-only bookkeeping fields (`hit`, `startedT`/`endedT`, `minAT`/`maxAT`/`meanAT`) on rows tagged `transaction=internal` that aren't real request data and should be filtered out of any dashboard query.

### Starter dashboard (`visualization/grafana/provisioning/dashboards/jmeter-load-test-overview.json`)

Built against the verified schema above, not assumed field names. Panels: avg response time, p90/p95/p99 percentiles, throughput (`sum(count)`), error count (`sum(countError)`), a "Failed Transactions %" stat computed as `countError/count` on `transaction='all'` rows, total requests, and a per-transaction average response time breakdown (`GROUP BY "transaction"`, excluding `all`/`internal`). Added an `application` template variable (populated via `SHOW TAG VALUES ... WITH KEY = "application"`) so the whole dashboard can be filtered to a specific `RELEASE` or compare "All" of them at once.

Datasource referenced by name (`"InfluxDB-JMeter"`, matching the provisioned datasource's configured name) rather than by UID — avoids depending on a UID that's generated at runtime and could differ across environments.

Verified provisioning picked it up cleanly: `docker restart grafana` then `docker logs grafana | grep -i dashboard` showed `"finished to provision dashboards"` with no parse/validation error for the new file (Grafana logs those explicitly when a dashboard JSON is malformed — none appeared).

Not yet done: haven't logged into the Grafana UI to visually confirm the panels render correctly (that's the user's step — same reasoning as not touching Jenkins' admin login, account setup and credential entry aren't something to do on someone's behalf).

### High-level result visible in Jenkins itself (no plugin)

Wanted the error rate visible at a glance in Jenkins, without waiting on the InfluxDB/Grafana work (Step 8, still being scoped). JMeter's own stdout already reports exactly this on its cumulative `summary =` line (`Err:     0 (0.00%)`), which is already captured into `logs/master.log` — no new instrumentation needed, just parsing what's already there.

Added a `parseJMeterSummary()` helper, marked `@NonCPS`. That annotation matters here specifically because of the CPS serialization crash logged just above this: `@NonCPS` methods run entirely outside Jenkins' pipeline checkpointing, which is the documented safe way to use a non-serializable Java API (a regex `Matcher`, in this case) inside a pipeline without risking the same class of `NotSerializableException`. The parsed result (total requests, throughput, avg latency, error count, error %) gets set as `currentBuild.description` right after `master.log` is written in `post{always}` — that description shows directly in the Jenkins build list next to every run, e.g. `10 requests | 0 failed (0.00%) | avg 738ms | 2.0 req/s`, so the pass/fail headline is visible without opening console output or archived artifacts at all.

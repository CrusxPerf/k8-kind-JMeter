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

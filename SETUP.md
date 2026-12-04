# Developer setup — tools to install

One-time setup to work with the team's tools. Most of the team is on **Windows**,
so the commands below use `winget` (built into Windows 10/11). macOS equivalents
are noted where they differ.

After installing, **close and reopen your terminal** so the new commands are found.

---

## 1. Core tooling (everyone needs these)

| Tool | Why | Install (Windows) | Check |
|---|---|---|---|
| **Git** | version control | `winget install Git.Git` | `git --version` |
| **GitHub CLI (`gh`)** | log in + create/push repos without tokens | `winget install GitHub.cli` | `gh --version` |
| **Python 3.10+** | most tools are Python | `winget install Python.Python.3.12` | `py --version` |

> macOS: `brew install git gh python`

### First-time Git + GitHub login
```powershell
git config --global user.name  "Your Name"
git config --global user.email "you@port.app"
gh auth login        # choose GitHub.com → HTTPS → login with a browser
```
The browser login uses your normal GitHub account and 2FA app — **you do not need
recovery codes** for this.

---

## 2. Per-tool extras

Some tools need more than the core set. Each repo's own README is the source of
truth; this is the summary.

### Segway FW Analyzer
| Tool | Why | Install | Check |
|---|---|---|---|
| **Ghidra 12.2** | decompilation | download the release zip from <https://github.com/NationalSecurityAgency/ghidra/releases>, unzip to e.g. `C:\tools\ghidra_12.2_PUBLIC` | run `support\analyzeHeadless.bat` |
| **JDK 25 (Temurin)** | Ghidra 12.2 requires it (rejects JDK 21) | `winget install EclipseAdoptium.Temurin.25.JDK` | `java -version` |
| **NinebotTEA** | firmware decryption | `py -m pip install -r requirements.txt` (pulls it from GitHub — needs Git on PATH) | — |

After installing Ghidra, point the tool at it: edit the `GHIDRA_HOME=` line in
`Segway FW Analyzer.bat`, or type the path into the web UI's Ghidra field.

> _Add a section here when you bring another tool into the org._

---

## 3. Sanity check

```powershell
git --version
gh --version
py --version
java -version      # only if you'll run the firmware analyzer
```
If all of those print a version, you're ready. Clone a tool and follow its README.

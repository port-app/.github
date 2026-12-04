# PORT Engineering — Tools

Internal tools built and maintained by the PORT hardware & engineering team.
Each tool lives in its own repository under this organisation. New here? Start
with **[SETUP.md](../../SETUP.md)** to install the common tooling, then open the
tool you need.

> Replace `<org>` below with this organisation's GitHub name once it's created.

## Tools

| Tool | What it does | Language | Repo |
|---|---|---|---|
| **Segway FW Analyzer** | Decrypt, decompile (Ghidra) and diff Segway/Ninebot STM32 firmware; flags functional, subsystem and parameter changes between versions. | Python | [`segway-fw-analyzer`](https://github.com/<org>/segway-fw-analyzer) |
| _CAN Signal Scope_ | _candump viewer with DBC decoding (add when migrated)._ | HTML/JS | _tbd_ |
| _…your tool here_ | _one-line description_ | _—_ | _—_ |

_To add your tool to this table: edit this file (it lives in the `.github`
repo → `profile/README.md`) and open a pull request, or just push the change._

## Getting started

```powershell
# one-time: install the common tooling
#   see SETUP.md

# grab a tool
git clone https://github.com/<org>/segway-fw-analyzer.git
cd segway-fw-analyzer
# follow that repo's README
```

## Adding a new tool to the org

1. Copy the **[`repo-template/`](https://github.com/<org>/repo-template)** folder as the starting point for your repo (README, `.gitignore`, LICENSE).
2. Fill in the README, commit, and push it as a new repo under this org (see the template's own README for the exact commands).
3. Add a row to the table above.

## Conventions

- **One repo per tool.** Keep each tool self-contained with its own README and dependency list.
- **Never commit** secrets, firmware binaries, or large build output — every repo ships a `.gitignore` that blocks the usual offenders.
- **Private by default.** Make a repo public only on purpose.

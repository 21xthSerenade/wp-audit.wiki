# Quickstart

Get from a fresh machine to your first audit in three commands.

## 1. Install

```sh
curl -fsSL https://raw.githubusercontent.com/21xthSerenade/wp-audit/master/scripts/install.sh | bash
```

The installer detects your Linux distribution, checks python3 + git, clones (or updates) the repo to `~/wp-audit`, and links `wp-audit` into `~/bin`.

Prefer manual setup?

```sh
sudo apt update && sudo apt install -y python3 git curl unzip
git clone https://github.com/21xthSerenade/wp-audit.git ~/wp-audit
cd ~/wp-audit
chmod +x wp-audit lab/lab-up.sh scripts/install-tools.sh
mkdir -p ~/bin
ln -sf ~/wp-audit/wp-audit ~/bin/wp-audit
```

Requirements: **Python 3.8+ (stdlib only, no external dependencies)**, MariaDB/MySQL + PHP for the lab, and optionally `nmap`, `wpscan`, `nuclei`, `ffuf`, `sqlmap` for Stage 3 (install with `wp-audit install-tools`).

## 2. First-time setup

```sh
wp-audit init
```

The wizard walks through lab setup, Telegram notifications (optional), severity focus, and the WPSCan API key (optional — the tool runs fine without it).

## 3. Start the lab, then audit

```sh
wp-audit lab up          # check → install → verify → start; prints OK! if already running
wp-audit redirection     # full audit: fetch → static → dynamic → verdict → report
```

## What you get

```
audits/redirection-5.10.1/
  fetch.json      # wordpress.org + Patchstack + CVE metadata
  static.json     # static findings
  dynamic.json    # probe results (one curl per probe, lab-only)
  stage3.json     # external-tool leads (NOT findings)
  verdict.json    # strict gate evaluation (+ warnings + duplicate check)
  report.md       # final report
  audit.json      # complete audit summary
  checkpoint.json # resume checkpoint
  probes.log      # probe commands exactly as executed
  progress.log    # step-by-step verbose log (simple English)
```

If there are findings, per-finding evidence lands in `results-redirection/` (one folder per severity). Reports go to `reports/`. A draft submission template (if any finding passes the gate) is written to `submissions/`.

## No lab yet?

These commands work without a lab:

```sh
wp-audit --version
wp-audit --help
wp-audit --dry-run redirection   # audit plan only — executes nothing
wp-audit --static-only redirection
wp-audit doctor                  # 9-check headless self-test
wp-audit settings show
```

## Next steps

- [Commands](Commands.md) — everything the CLI can do.
- [Audit stages](Audit-stages.md) — what each stage does and what it writes.
- [Lab setup](Lab-setup.md) — the lab in detail.
- [Settings](Settings.md) — severity focus, language, rate limit.

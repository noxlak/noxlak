# noxlak

I build open-source **AI Agent security skills** and practical web/API penetration testing workflows — turning OWASP & PTES methodologies into reproducible, PoC-verified routines for coding agents.

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=0:0d1117,50:161b22,100:00c853&height=6&section=header" width="100%" alt="Accent divider" />
</p>

## Start Here

If you are looking for my work on AI-assisted security auditing, start with:

| Repository | What it does | Status |
| :--- | :--- | :--- |
| [**web-app-pentest-skill**](https://github.com/noxlak/web-app-pentest-skill) | End-to-end web & API penetration testing skill (v2.0) for AI agents — 6-phase OWASP/PTES workflow, multi-tenant IDOR matrix, tool-agnostic execution, and CVSS v3.1 PoC reporting. | Active |

Install directly into Antigravity, Claude Code, Cursor, or Codex:

```bash
git clone https://github.com/noxlak/web-app-pentest-skill.git ~/.agents/skills/web-app-pentest-pro
```

## Focus & Principles

- **Evidence over signatures**: Every security finding must be backed by a runnable Proof-of-Concept (`curl` / script / HTTP trace) rather than a heuristic guess.
- **Tool-agnostic workflows**: Skills work across native CLI tooling (`curl`, `ffuf`, `nuclei`, `sqlmap`, Playwright), autonomous engines (Strix), and white-box source review.
- **Closure loop**: Security audits end with a verified root-cause patch and a regression test — not just a PDF report.

> **Scope note**: Everything published here is built strictly for authorized security testing, defensive auditing, and research. I do not publish scanner-noise wrappers or unverified exploit dumps.

## Working Stack

- **Security & Testing**: `OWASP Top 10` · `API Security Top 10` · `Burp Suite` · `Nuclei` · `ffuf` · `Playwright`
- **Languages & Runtime**: `Python` · `TypeScript` · `Bash` · `PowerShell` · `Docker` · `Linux`

<!--
  Profile owner: noxlak
  Last reviewed: 2026-12-27
  Review triggers: new public skill release, major repo pin change, role/focus shift
-->

<div align="center">

# Engineering Journal & Portfolio
### Cybersecurity · Infrastructure · Automation

![edition: public portfolio](https://img.shields.io/badge/edition-public%20portfolio-22d3ee?style=flat-square)
![hosting: GitHub Pages](https://img.shields.io/badge/hosting-GitHub%20Pages-2563eb?style=flat-square)

[Visit portfolio](https://scott-renny.github.io) · [Journal](https://scott-renny.github.io/journal/) · [License](LICENSE)

</div>

[Structure](#structure) · [Design system](#design-system) · [Maintenance](#maintenance) · [Latest project addition](#latest-project-addition)

---

Source for [scott-renny.github.io](https://scott-renny.github.io), my cybersecurity engineering journal and project portfolio.


The site highlights evidence-backed projects, engineering journal entries, current learning, and links to the corresponding GitHub repositories.

## Structure

- `index.html` — portfolio landing page
- `assets/` — shared styles, scripts and vendored design system
  - `assets/vendor/ucu/` — Unified Console UI (UCU) design tokens/components, vendored as static files (see `VENDORED.md` in that folder)
  - `assets/css/style.css` — shared site chrome (header, hero, sections, cards) built on UCU tokens
  - `assets/css/journal-app.css` — Journal-specific list/article styling, also built on UCU tokens
- `dashboard/` — curated public project-status view
- `journal/` — engineering journal entries
- `projects/` — evidence-backed project case studies
- `certifications/`, `resume/` — supporting pages

## Design system

The public site now adds the approved **DARKSTAR** copper/neutral identity and editorial navigation through a local adapter. See [DARKSTAR design layer](docs/DARKSTAR.md) for theme behavior, accessibility, validation and rollback. The UCU vendor snapshot is retained unchanged.


This site and the Cybersecurity Journal are visually built on the **Unified
Console UI (UCU)** — the same shared design tokens and components used
across the Cyber Operations Center dashboard family (Projects, Learning, AI
Job Search, COC Hub, etc.). UCU is vendored here as static CSS/JS files
(`assets/vendor/ucu/`) with no build-time or runtime dependency on the UCU
repository, so this site stays independently deployable and free to host on
GitHub Pages.

Per UCU's own guidance for public-facing sites, the Portfolio and Journal
reuse UCU tokens, typography, cards, buttons, badges and status indicators
with the responsive DARKSTAR public header, theme toggle and accessible
navigation. This is a static public site; private dashboard operational data
and controls are excluded.

## Maintenance

Project status and technology claims should match the corresponding repository documentation. Links should point to published repositories or pages; unfinished downloads are described explicitly rather than exposed as placeholders.

The public dashboard is a sanitized portfolio snapshot. Private project names, detailed execution queues, personal logistics and internal operational data remain in the private control dashboard.

## Latest project addition

[Pre-production engineering sandbox](https://scott-renny.github.io/journal/building-a-pre-production-engineering-sandbox.html) — December 31, 2026. Restricted supervised acceptance passed: 17/17 stopped-state checks, live dual-stack tests and automatic shutdown on tested runtime deviations. Recovery gates remain open; authoritative evidence is maintained in [DARKSTAR-LABS](https://github.com/scott-renny/darkstar-labs/tree/main/docs/romulus).

### Previous project addition

[COC USB #2 — DFIR and Incident Response](https://scott-renny.github.io/projects/coc-usb2-dfir-toolkit.html) adds guided investigations, Python/PowerShell acquired-evidence workflows, case logs, verified handoff and controlled generated-log retention. Source edition and a build journal are published alongside the existing USB #1 project. Latest installation is read-back verified; 128 local tests passed. Real-evidence, GUI/live-query/lab acceptance remains scoped.

## Latest certification milestone

AWS Certified Cloud Practitioner (CLF-C02), passed October 24, 2026, is listed on the credentials page and résumé, with an exam journal entry linked from the homepage and journal index. No score, credential ID, expiry date or public verification URL is inferred. Add the official verification link when available.

## Portfolio update standard

The portfolio, engineering dashboard and journal are primary companion views. For each meaningful engineering or credential update, review all three for consistent status, evidence links and public-safe wording. Keep historical records intact; distinguish planned work from validated outcomes. Verify navigation and deployment after changes.

## December 16 engineering planning update

[Journal](https://scott-renny.github.io/journal/consolidating-darkstar-engineering-labs.html) and [workstreams](https://github.com/scott-renny/darkstar-labs/blob/main/docs/engineering-workstreams.md) document the consolidated learning plan. No new runtime acceptance is claimed.

## December 17 OSINT case
[Beyond the Connection](https://scott-renny.github.io/journal/beyond-the-connection.html) documents recruitment verification, evidence handling and case closure. Fraud remains unconfirmed.

## December 17 planned AI-assisted SOC integration

[Integration plan](https://github.com/scott-renny/darkstar-labs/blob/main/docs/ai-assisted-soc.md) consolidates existing security operations, automation and AI labs without adding IDs or claiming implementation. The dashboard, governance page and engineering-workstreams journal addendum reflect the planned status; no new project or live deployment.

## December 18 engineering closeout

[LT-01 maintenance and telemetry journal](https://scott-renny.github.io/journal/validating-darkstar-lt-01-monitoring.html), the public dashboard, portfolio, governance methodology and journal addenda now distinguish verified scoped endpoint results from formal assurance and recovery gates. DARKSTAR-LABS centrally owns the curriculum; owning repositories retain implementation and operating evidence. Hermes is retired as a standalone initiative; LT-01 becomes the Windows framework successor. Daedalus and n8n are retired as active choices; shutdown is not verified. [Kestra Core OSS assessment](https://github.com/scott-renny/darkstar-labs/blob/main/docs/automation-platform.md) supports planned Debian 13 minimal bare-metal AUTO-01; the private repository foundation exists. BISHOP is in owner-led development: the laptop build is complete and it is moving to MAIN-01 ([journal entry](https://scott-renny.github.io/journal/building-bishop.html)); HOST-01 is the planned Ubuntu Server 26.04.1 LTS bare-metal host for all shared homelab services and the entire centralized SOC/security, including future whole-environment AI SOC. The AI SOC product and integration remain unselected. The 212-file Hermes source migration is Git-tree verified in LT-01 (commit `42e8b5d6ad06e86237f4d96049a8d76455a7008d`); the separate successor commit `5014b4eaee40bff5a562884337d853fbab854561` passed [isolated Windows CI](https://github.com/scott-renny/darkstar-lt-01/actions/runs/50336524218): Pester 6.3.0: 382 passed, 0 failed, 0 skipped; 77 PowerShell files and 15 module manifests validated. The 381 historical test result is not counted as new regression evidence. No live endpoint deployment or formal assurance implied. No physical shutdown or platform deployment claimed. No raw logs or credentials are published.

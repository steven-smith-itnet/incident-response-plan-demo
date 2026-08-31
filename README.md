# Incident Response Plan & Tabletop Simulation — Demonstration

A self-contained, single-page demonstration of an **incident response plan** and a
**tabletop simulation** for a fictional mid-size SaaS company, built around a
**CEO-impersonation phishing → Business Email Compromise (BEC)** scenario and
aligned to **NIST SP 800-61r2**, **ISO/IEC 27035**, and **SOC 2 CC7.1–CC7.5**:

- **IR program & environment**, **SEV1–SEV4 severity matrix** (criteria, SLA,
  escalation), and a **RACI** across Incident Commander, Technical, Comms, Legal,
  and Exec roles.
- **5-phase response runbooks** — Preparation → Detection & Analysis →
  Containment → Eradication & Recovery → Post-Incident — each an expandable,
  numbered sequence with the evidence artifacts it produces.
- **Tabletop simulation** — a 17-inject, minute-by-minute (T+00…) timeline of the
  BEC incident, with MTTD/MTTR metrics and an after-action improvement tracker.
- **Automation & evidence-as-code** — the same incident handled in **Bash (AWS
  CLI)**, **PowerShell (Microsoft 365 / Defender)**, **Python** (metrics + report
  generation), and **SQL** (SIEM analytics), plus lifecycle/escalation diagrams
  and spreadsheet tracker artifacts.

Methodology from **NIST SP 800-61r2**, **ISO/IEC 27035**, and the **SOC 2**
System Operations criteria (CC7.x).

## 🔗 Live demo

**https://itnet-steven-smith.github.io/incident-response-plan-demo/**

## About

The company (NovaCrest Cloud), the incident, the personnel, and all data are
**fictional** and included only to demonstrate methodology and deliverables.

## Tech

A single `index.html` — no build step, no dependencies. All styling and
interactivity (severity matrix, RACI, expandable phase runbooks, tabletop
timeline filter, code tabs, and inline SVG diagrams) are inline vanilla
HTML/CSS/JS, so it deploys anywhere static files are served.

## Run locally

```bash
python3 -m http.server 8080
# then visit http://localhost:8080
```

---

Part of the portfolio of Steven Smith — Information Security Consultant.

# Release & Maintenance Governance | Independent Portfolio Demo
**Author: Sagar | FICTIONAL TRAINING PROJECT | Not affiliated with EFACEC**

A simulated release for fictional industrial monitoring product **Grid Monitor v1.2.0**, showcasing cross-team release controls, maintenance Kanban, incident/SLA tracking, security finding escalation and a data-driven KPI report. No actual deployment or compliance audit has occurred. All data and results are synthetic.

## Recruiter walkthrough
1. [Release plan](docs/release-plan.md) → scope, team handoffs, approvals and rollback readiness.
2. [Security decision](docs/security-decision.md) → why a release is **NO-GO** pending risk review.
3. [Maintenance workflow](docs/kanban.md) → prioritisation and WIP limits.
4. [Operational incident](docs/incident.md) → response, recovery and communication.
5. [KPI report](reports/kpi-report.md) → derived from clearly labelled synthetic CSV data.
6. [NIS2/ISO 27001 awareness](docs/control-notes.md) → governance thinking, not a compliance claim.

## Reproduce report
Python 3.9+; no dependencies or network connections:
`python scripts/report.py`

## Role relevance
- ITIL-aligned change/release coordination, responsibilities and evidence
- Preventing release while security risks remain unassessed
- Kanban maintenance prioritisation and service-level monitoring
- Simple Python reporting, transparent inputs and repeatable calculations

**Limitations:** Not a real CI/CD pipeline, vulnerability scan, ISO 27001 certification, NIS2 compliance assessment or past client project. The simulated `DEMO-VULN-001` is **not a real CVE**. Do not characterise these metrics as professional achievements.

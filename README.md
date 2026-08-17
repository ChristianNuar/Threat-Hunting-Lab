# Threat-Hunting-Lab

This repository is a workspace for original, reproducible threat-hunting case studies. It does not yet contain a completed repository-local hunt.

## Repository status

No original KQL queries, telemetry excerpts, screenshots, or findings are committed here yet. The two scenarios previously listed in this README are externally authored learning references; they are not portfolio artifacts produced in this repository.

## Learning references

- [Data Exfiltration from Employee on PIP](https://github.com/PaulMiguelSec/Threat-Hunting-Projects/blob/main/Threat%20Hunt%20Scenario%3A%20Data%20Exfiltration%20from%20Employee%20on%20PIP.md), by PaulMiguelSec
- [Unauthorized TOR Usage](https://github.com/PaulMiguelSec/Threat-Hunting-Projects/blob/main/Threat%20Hunt%20Scenario%3A%20Unauthorized%20TOR%20Usage.md), by PaulMiguelSec

These links are retained as study material only. Their queries, evidence, and conclusions belong to the source repository.

## Acceptance criteria for an original hunt

A case study is ready to publish here only when it includes:

- A specific hunt question, hypothesis, and scope
- The real data source and collection prerequisites
- KQL checked against the current [Microsoft Defender XDR advanced hunting schema](https://learn.microsoft.com/en-us/defender-xdr/advanced-hunting-schema-tables)
- Sanitized evidence from an actual execution, with enough context to reproduce the analysis
- A timeline, findings, and a conclusion that distinguish observed facts from analyst inference
- A specific MITRE ATT&CK technique or sub-technique mapping
- Realistic false-positive scenarios and concrete tuning guidance
- Containment, response, or follow-up recommendations tied to the findings

The first local case study will be added when its query, evidence, and analysis meet these requirements.

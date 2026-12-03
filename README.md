# Splunk SOC Lab (Introductory)

Small lab showing basic SIEM detection work in Splunk.

## Contents
- `logs/` : sample Linux SSH, Windows authentication and web access logs (about 20 lines each, synthetic)
- `spl-queries/` : basic SPL searches for SSH brute force, failed logins and admin logins
- `detection-usecases/` : short descriptions of two detection use cases
- `dashboards/` : exported SOC Threat Monitoring dashboard (JSON)

## Limitations
Small synthetic dataset and simple threshold queries. The SSH search uses a fixed five-minute window and a lab threshold of five failures. Production tuning and MITRE ATT&CK mapping remain future work.


## Featured Investigation

[SSH Authentication Alert Triage](detection-usecases/ssh-alert-triage.md) documents the evidence, timeline, false-positive considerations, and escalation decision. Expected SPL results are based on manual review of the synthetic log. In-platform validation is pending.

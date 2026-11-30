# Splunk SOC Lab (Introductory)

Small lab showing basic SIEM detection work in Splunk.

## Contents
- `logs/` : sample Linux SSH, Windows authentication and web access logs (about 20 lines each, synthetic)
- `spl-queries/` : basic SPL searches for SSH brute force, failed logins and admin logins
- `detection-usecases/` : short descriptions of two detection use cases
- `dashboards/` : exported SOC Threat Monitoring dashboard (JSON)

## Limitations
Small synthetic dataset and simple threshold queries. No time windows, tuning, or MITRE ATT&CK mapping yet.

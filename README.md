# Splunk SOC Lab (Introductory)

A SIEM lab focused on detecting repeated SSH password failures and triaging suspicious authentication activity using synthetic logs.

**[Featured investigation: SSH Authentication Alert Triage](detection-usecases/ssh-alert-triage.md)** — Review the evidence, event timeline, and escalation decision.

## Quick Start

1. In Splunk, import [linux_ssh.log](logs/linux_ssh.log) into `index=security` with `sourcetype=linux_ssh`. Use a single import of the sample so earlier copies do not affect the count. In the import preview, check that each log line is a separate event.
2. With **All time** selected, run the search below. Confirm that it returns **19 events** and that each `_raw` entry corresponds to one line of the source log.

   ```spl
   index=security sourcetype=linux_ssh
   | table _time _raw
   ```

3. The source timestamps include Jan 17 and a clock time but omit the year and time zone. Interpret those timestamps as **2026** and **UTC** when importing the sample. Check the import preview and then compare the indexed `_time` values with the original timestamps using the search below. With UTC display, the expected first and last event times are **2026-01-17 09:10:01** and **2026-01-17 12:00:25**. Setting the display to UTC changes how timestamps are shown. Verify the indexed values to confirm how Splunk interpreted the source timestamps at import.

   ```spl
   index=security sourcetype=linux_ssh
   | sort 0 _time
   | streamstats count AS event_number
   | eventstats max(event_number) AS last_event
   | where event_number=1 OR event_number=last_event
   | table _time _raw
   ```

4. Once the event count and timestamps are verified, set the search range to cover the full sample day. With UTC display, use **2026-01-17 00:00:00** through **2026-01-18 00:00:00**. Run [brute-force.spl](spl-queries/brute-force.spl) in Search & Reporting.

## Expected Results

The detection counts failed password attempts per source IP and destination host in fixed five-minute windows. It returns a row when a group reaches five failures.

| Source IP | Window start (UTC) | Failed attempts | Targeted accounts |
| --- | --- | ---: | --- |
| `192.168.1.5` | No detection row | — | — |
| `192.168.1.10` | `10:00` | 7 | `admin`, `root` |
| `192.168.1.11` | `12:00` | 7 | `test` |

The successful authentication for `admin` at `10:01:32` is documented in the [investigation report](detection-usecases/ssh-alert-triage.md). The detection counts failed password attempts only, so the successful event is excluded from the totals.

These results are expected from a manual review of the synthetic log. In-platform Splunk validation is pending.

## Contents

- `logs/` — Synthetic Linux SSH, Windows authentication, and web access logs.
- `spl-queries/` — SPL searches for repeated SSH password failures, failed logins, and admin logins.
- `detection-usecases/` — Detection notes and the SSH alert-triage investigation.
- `dashboards/` — Exported SOC Threat Monitoring dashboard JSON that depends on Saved Searches outside this repository.

## Limitations

The sample is small and synthetic. The SSH detection uses fixed five-minute windows and a lab threshold of five failures. Attempts near a window boundary can fall into separate windows. Tuning the threshold for production requires additional testing.

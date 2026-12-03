# SOC Alert Triage and Incident Investigation — SSH Authentication

## Manual log review

The [synthetic SSH log](../logs/linux_ssh.log) and [SPL search](../spl-queries/brute-force.spl) are included in this lab. The search counts failed SSH password events by source IP (`ssh_src`) and destination host (`ssh_host`) in fixed five-minute windows. It keeps the list of attempted accounts (`ssh_account`) and flags five or more failures. Events close to a window boundary can fall in separate windows.

Import as `index=security` and `sourcetype=linux_ssh`. The source timestamps omit year and time zone. For a reproducible lab import, use 2026 and UTC as ingestion assumptions, verify `_time`, and search the imported Jan 17 range. The timeline below uses the clock times from the source.

| Jan 17 source time | Evidence on `server` from `192.168.1.10` |
| --- | --- |
| 10:01:11–10:01:14 | Two failed password attempts against `root`. |
| 10:01:17–10:01:29 | Five failed password attempts against `admin`. |
| 10:01:32 | SSH accepted password authentication for `admin` from the same source and destination. |

Possible benign explanations include an authorized test, scripted checks, and password mistakes. The excerpt establishes successful authentication. Authorization, account ownership, and activity after login require validation.

**Disposition:** Escalate for validation. Confirm source ownership and authorized activity, then review session and endpoint evidence around the successful authentication. **Status:** Suspicious authentication pending validation.

## Expected SPL results

| Source IP | Manual evidence | Expected result |
| --- | --- | --- |
| `192.168.1.5` | Successful authentication for `user1` at 09:10:01. | No alert. |
| `192.168.1.10` | Seven failures targeting `root` and `admin`, followed by accepted authentication for `admin`. | Seven failures in the 10:00 window. The later success is separate triage evidence. |
| `192.168.1.11` | Seven failures targeting `test` at 12:00:01–12:00:25. No later success from that source appears in the excerpt. | Seven failures in the 12:00 window. |

Results above are based on a manual log review. In-platform Splunk validation is pending.

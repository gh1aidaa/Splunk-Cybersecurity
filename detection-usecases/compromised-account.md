# Compromised Account Detection

## Description
Identifies suspicious successful logins after multiple failures.

## Data Source
Windows authentication logs.

## Detection Logic
Multiple failed logins followed by a successful login may indicate account compromise.

## MITRE ATT&CK
T1078 - Valid Accounts (Defense Evasion / Persistence / Initial Access)

## Query
`spl-queries/suspicious-admin.spl`

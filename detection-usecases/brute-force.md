# Brute Force Detection

## Description
Detects multiple failed login attempts from the same IP address.

## Data Source
Linux SSH authentication logs.

## Detection Logic
If the number of failed login attempts exceeds a defined threshold, it may indicate a brute force attack.

## MITRE ATT&CK
T1110 - Brute Force (Credential Access)

## Query
`spl-queries/brute-force.spl`

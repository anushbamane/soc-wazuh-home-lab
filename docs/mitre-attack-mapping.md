# MITRE ATT&CK Detection Mapping

## 1. Overview

This document maps the security detections implemented in the Wazuh Home SOC Lab to the MITRE ATT&CK framework.

The mapping connects observed Windows security events and custom Wazuh detection rules with relevant adversary techniques.

## 2. Detection Mapping

| Incident | Detection | Wazuh Rule ID | MITRE ATT&CK ID | Technique |
|---|---|---|---|---|
| 01 | Repeated Failed Login Attempts | 100101 | T1110 | Brute Force |
| 02 | Guest Account Enabled | 100100 | T1098 | Account Manipulation |
| 03 | Account Discovery | 92031 | T1087 | Account Discovery |
| 04 | Encoded PowerShell Execution | 92057 | T1059.001 | PowerShell |

## 3. Technique Details

### 3.1 T1110 — Brute Force

**Associated Incident:** Report 01 — Repeated Failed Login Attempts

Repeated authentication failures can indicate an attempt to gain access by guessing account credentials.

The custom Wazuh Rule 100101 detects repeated failed login events (Windows Event ID 4625) against the same account within a configured time window.

### 3.2 T1098 — Account Manipulation

**Associated Incident:** Report 02 — Guest Account Enabled

Adversaries may modify existing accounts to maintain access or obtain additional privileges.

Windows Security Event ID 4722 records when a user account is enabled. Custom Wazuh Rule 100100 detects enablement of the built-in Guest account.

### 3.3 T1087 — Account Discovery

**Associated Incident:** Report 03 — Account Discovery

Adversaries may enumerate local or domain accounts to understand the accounts available in an environment.

The investigation identified the execution of `net.exe` and its child process `net1.exe` with the `net user` command. Wazuh Rule 92031 identified the activity.

### 3.4 T1059.001 — PowerShell

**Associated Incident:** Report 04 — Encoded PowerShell Execution

Adversaries may use PowerShell to execute commands and scripts on Windows systems.

The investigation identified PowerShell execution using the `-EncodedCommand` parameter. Custom Wazuh Rule 92057 detected the encoded command execution.

## 4. Summary

The four documented investigations demonstrate detection coverage across multiple MITRE ATT&CK techniques.

The lab demonstrates how Windows Security logs, Sysmon events, and custom Wazuh rules can be used to identify behaviours associated with common adversary techniques.

All four activities were investigated as controlled lab exercises. Their detection does not establish that a real attack occurred.

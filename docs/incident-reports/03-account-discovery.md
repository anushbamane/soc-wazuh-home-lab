# Incident Report 03 — Account Discovery

## 1. Incident Overview

| Field | Details |
|---|---|
| Incident Type | Account Discovery |
| Severity | Low (Wazuh Level 3) |
| Affected Endpoint | DESKTOP-I1O9IFV |
| Executing User | NT AUTHORITY\SYSTEM |
| Process | net1.exe |
| Parent Process | net.exe |
| Windows Event ID | 1 (Sysmon) |
| Wazuh Rule ID | 92031 |
| MITRE Technique | T1087 – Account Discovery |
| Detection Status | Successfully Detected |

### Description

During the lab investigation, Wazuh detected account discovery activity on the Windows 11 endpoint.

Sysmon Event ID 1 recorded the execution of `net1.exe`, launched by its parent process `net.exe`, with the command `net1 user`.

Wazuh identified this activity using detection Rule 92031 and mapped it to the MITRE ATT&CK Account Discovery technique (T1087).

## 2. Detection Details

The activity was detected through Sysmon Process Creation monitoring (Event ID 1).

The recorded process execution was:

- **Parent Process:** `C:\Windows\SysWOW64\net.exe`
- **Parent Command Line:** `net user`
- **Child Process:** `C:\Windows\SysWOW64\net1.exe`
- **Child Command Line:** `C:\WINDOWS\system32\net1 user`
- **Executing User:** `NT AUTHORITY\SYSTEM`
- **Process ID:** `6976`
- **Parent Process ID:** `6920`
- **Detection Rule:** `92031`
- **Rule Description:** Discovery activity executed
- **MITRE ATT&CK:** T1087 – Account Discovery

### Process Relationship

The event shows that `net.exe` launched `net1.exe`.

The command `net user` is used to interact with local Windows user accounts. In this event, the child process executed the `user` argument, which can display information about user accounts.

This activity was detected and mapped to Account Discovery by Wazuh.

## 3. Investigation and Analysis

The investigation identified the following:

1. Sysmon recorded the execution of `net.exe` and its child process `net1.exe`.
2. The command line `net user` indicates an attempt to query local user-account information.
3. The process ran under the `NT AUTHORITY\SYSTEM` account.
4. Wazuh Rule 92031 generated an alert and mapped the activity to MITRE ATT&CK technique T1087.

**Assessment:** The event is consistent with account discovery activity. However, this command can also be used for legitimate administrative purposes. The available event evidence alone does not establish malicious intent.

## 4. Findings and Conclusion

The investigation identified the execution of Microsoft's legitimate Windows utilities, `net.exe` and `net1.exe`.

The command `net user` is a standard Windows command used to query local user-account information. Wazuh detected this activity through Rule 92031 and mapped it to MITRE ATT&CK technique T1087 (Account Discovery).

**Final Finding:** Wazuh successfully detected account discovery activity involving legitimate Windows utilities. No evidence in the available event establishes malicious activity.

## 5. Recommended Remediation

Since the observed activity involved legitimate Windows utilities and no malicious activity was established, the following actions are recommended:

1. No immediate remediation is required based on this event alone.
2. Continue monitoring unusual or repeated account enumeration activity.
3. Review related process creation events if additional suspicious behaviour is detected.
4. Investigate the execution context if similar activity occurs unexpectedly.
5. Maintain appropriate access controls for administrative accounts.

## 6. Investigation Evidence

### Wazuh Discover — Account Discovery Detection

The following screenshot shows the Wazuh alert generated for account discovery activity, associated with Rule 92031.

![Wazuh Discover - Rule 92031](../screenshots/03-account-discovery.png)

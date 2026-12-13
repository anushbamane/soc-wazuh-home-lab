# Incident Report 04 — Encoded PowerShell Execution

## 1. Incident Overview

| Field | Details |
|---|---|
| Incident Type | Encoded PowerShell Execution |
| Severity | High (Wazuh Level 12) |
| Affected Endpoint | DESKTOP-I1O9IFV |
| Executing User | DESKTOP-I1O9IFV\hecker |
| Process | powershell.exe |
| Parent Process | powershell.exe |
| Windows Event ID | 1 (Sysmon) |
| Wazuh Rule ID | 92057 |
| MITRE Technique | T1059.001 – PowerShell |
| Detection Status | Successfully Detected |

### Description

During the lab investigation, Wazuh detected a PowerShell process launched with the `-EncodedCommand` argument.

Sysmon Event ID 1 recorded the process creation event, including the encoded command-line argument and parent process information.

Wazuh generated a Level 12 alert using detection Rule 92057 and mapped the activity to MITRE ATT&CK technique T1059.001 (PowerShell).

## 2. Detection Details

The activity was detected through Sysmon Process Creation monitoring (Event ID 1).

The recorded process execution contained the following details:

- **Process:** `powershell.exe`
- **Parent Process:** `powershell.exe`
- **Command-Line Argument:** `-NoProfile -EncodedCommand`
- **Process ID:** `2744`
- **Parent Process ID:** `4832`
- **Executing User:** `DESKTOP-I1O9IFV\hecker`
- **Integrity Level:** Medium
- **Detection Rule:** `92057`
- **Alert Level:** 12
- **Rule Description:** Powershell.exe spawned a powershell process which executed a base64 encoded command.
- **MITRE ATT&CK:** T1059.001 – PowerShell

### Encoded Command Analysis

The Base64-encoded command was decoded during the investigation.

**Decoded Command:**

`Write-Output 'Wazuh PowerShell Detection Test'`

The command simply prints a test message to the PowerShell console. It does not modify system files or settings.

The use of `-EncodedCommand` demonstrates how PowerShell commands can be passed in encoded form, making their contents less immediately readable during basic log inspection.

## 3. Investigation and Analysis

The investigation identified the following:

1. Sysmon Event ID 1 recorded the creation of a PowerShell process.
2. The process was launched with the `-EncodedCommand` argument.
3. The encoded command was decoded and found to contain a harmless `Write-Output` statement.
4. The parent process was also `powershell.exe`, with no additional parent-process events found during the investigation.
5. Wazuh Rule 92057 successfully generated a Level 12 alert and mapped the activity to MITRE ATT&CK technique T1059.001.

**Assessment:** The activity was intentionally generated as a harmless detection test. Although encoded PowerShell commands can be used to conceal malicious instructions, the decoded command in this investigation did not perform malicious actions.

## 4. Findings and Conclusion

The investigation confirmed that Wazuh successfully detected PowerShell execution using the `-EncodedCommand` argument.

The decoded command was:

`Write-Output 'Wazuh PowerShell Detection Test'`

This command only printed a test message and did not modify the system.

**Final Finding:** Wazuh Rule 92057 successfully detected the encoded PowerShell execution. The activity was confirmed to be a harmless test, demonstrating the detection capability without performing malicious actions.

## 5. Recommended Remediation

Since this was a controlled and harmless test, no immediate remediation is required.

The following security recommendations are applicable:

1. Monitor PowerShell processes launched with encoded command-line arguments.
2. Inspect and decode encoded commands when suspicious PowerShell activity is detected.
3. Review parent-child process relationships and the executing user.
4. Investigate the command's behaviour and execution context before classifying it as malicious.
5. Maintain PowerShell logging and Sysmon process creation monitoring.

## 6. Investigation Evidence

### Wazuh Discover — Encoded PowerShell Detection

The following screenshot shows the Wazuh alert generated for encoded PowerShell execution, associated with Rule 92057.

![Wazuh Discover - Rule 92057](../screenshots/04-encoded-powershell.png)

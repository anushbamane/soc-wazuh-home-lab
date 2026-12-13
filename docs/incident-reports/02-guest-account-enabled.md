# Incident Report 02 — Guest Account Enabled

## 1. Incident Overview

| Field | Details |
|---|---|
| Incident Type | Guest Account Enabled |
| Severity | Medium (Lab Assessment) |
| Affected Endpoint | DESKTOP-I1O9IFV |
| Initiating Account | hecker |
| Target Account | Guest |
| Windows Event ID | 4722 |
| Wazuh Rule ID | 100100 |
| Detection Status | Successfully Detected |
| Environment | Windows 11 Home SOC Lab |

### Description

The built-in Guest account was enabled on the Windows 11 endpoint during a controlled lab simulation.

Windows Security Event ID 4722 recorded the account enablement. A custom Wazuh detection rule (100100) was configured to identify Guest account enablement and generate an alert.

## 2. Detection Details

The incident was detected using Windows Security event monitoring integrated with Wazuh.

- **Event Source:** Windows Security Logs
- **Event ID:** 4722
- **Event Description:** A user account was enabled.
- **Detection Mechanism:** Custom Wazuh detection rule
- **Rule ID:** 100100
- **Parent Rule ID:** 60109

The custom rule matches account enablement events where the target username is `Guest`.

## 3. Evidence Collection

The following evidence was collected from the Wazuh alert generated during the controlled simulation.

### 3.1 Alert Details

| Field | Value |
|---|---|
| Wazuh Rule ID | 100100 |
| Rule Level | 8 |
| Agent Name | Windows-11-victim |
| Agent IP | 10.0.2.4 |
| Computer | DESKTOP-I1O9IFV |
| Initiating Account | hecker |
| Target Account | Guest |
| Event ID | 4722 |
| Event Record ID | 117430 |
| MITRE Technique | T1098 – Account Manipulation |

### 3.2 Event Details

The Windows Security event recorded the following information:

- The Guest account was successfully enabled.
- The action was initiated by the local account `hecker`.
- The event originated from `DESKTOP-I1O9IFV`.
- Windows recorded the event with a successful audit status.

**Event Timestamp (UTC):** `2026-12-12 12:12:26.984`

### 3.3 Detection Result

Wazuh successfully identified the Guest account enablement event using Windows Security Event ID 4722.

The custom detection rule (100100) matched the standard Wazuh parent rule (60109) and generated a Level 8 alert.

The alert confirmed that the target account was `Guest` and the account change was initiated by `hecker`.

## 4. Investigation and Analysis

The Wazuh alert was investigated by examining the Windows Security Event ID 4722 record and the corresponding custom detection alert.

The investigation revealed:

- The Guest account was the target of the account enablement event.
- The action was initiated by the local user account `hecker`.
- The event originated from the monitored Windows 11 endpoint.
- The custom Wazuh Rule 100100 successfully matched the event.
- The alert was assigned Severity Level 8 by Wazuh.

This investigation demonstrates how Wazuh can monitor Windows account management events and identify changes to local user accounts.

## 5. Findings and Conclusion

The investigation confirmed that the built-in Guest account was successfully enabled during a controlled lab simulation.

The custom Wazuh detection rule (100100) correctly identified the account enablement event and generated an alert.

Enabling an unnecessary Guest account can introduce a security risk by creating an additional account that may be misused if left active.

**Conclusion:** The lab simulation successfully demonstrated Windows account enablement detection using Security Event ID 4722 and a custom Wazuh detection rule.

## 6. Recommended Remediation

The following measures are recommended:

1. Disable the Guest account when it is not required.
2. Regularly review local user accounts and their enabled status.
3. Monitor Windows Security Event ID 4722 for unexpected account enablement.
4. Investigate the initiating user when an account is enabled unexpectedly.
5. Review surrounding security events for additional suspicious activity.
6. Apply appropriate access controls and least-privilege practices.

## 7. Investigation Evidence

### Wazuh Discover — Custom Detection Rule

The following screenshot shows the generated alert associated with custom Wazuh Rule 100100 after the Guest account was enabled.

![Wazuh Discover - Rule 100100](../screenshots/02-guest-account-enabled.png)

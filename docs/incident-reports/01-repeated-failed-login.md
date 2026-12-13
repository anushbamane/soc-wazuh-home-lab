# Incident Report 01 — Repeated Failed Login Attempts

## 1. Incident Overview

| Field | Details |
|---|---|
| Incident Type | Repeated Failed Login Attempts |
| Severity | Medium (Lab Assessment) |
| Affected Endpoint | DESKTOP-I1O9IFV |
| Source IP | 127.0.0.1 |
| Target Account | hecker |
| Windows Event ID | 4625 |
| Wazuh Rule ID | 100101 |
| Detection Status | Successfully Detected |
| Environment | Windows 11 Home SOC Lab |

### Description

Multiple failed login attempts were generated against the
Windows 11 endpoint during a controlled lab simulation.

Windows Security Event ID 4625 recorded the failed
authentication attempts. A custom Wazuh correlation rule
(100101) was configured to detect repeated failures and
generate an alert when the configured threshold was reached.

## 2. Detection Details

The incident was detected using Windows Security event
monitoring integrated with Wazuh.

- **Event Source:** Windows Security Logs
- **Event ID:** 4625
- **Event Description:** An account failed to log on.
- **Detection Mechanism:** Custom Wazuh correlation rule
- **Rule ID:** 100101

The custom rule monitors repeated failed authentication
events and generates an alert when the configured
threshold is reached.

Five failed login events were observed during the
simulation. The fifth event triggered the custom
correlation alert.

## 3. Evidence Collection

The following evidence was collected from the Wazuh
alert generated during the controlled simulation.

### 3.1 Alert Details

| Field | Value |
|---|---|
| Wazuh Rule ID | 100101 |
| Rule Level | 10 |
| Agent Name | Windows-11-victim |
| Agent IP | 10.0.2.4 |
| Target Account | hecker |
| Event ID | 4625 |
| Logon Type | 2 (Interactive) |
| Source IP | 127.0.0.1 |
| Frequency | 5 |
| MITRE Technique | T1110 – Brute Force |

### 3.2 Failed Login Event Timeline

Five failed authentication events were observed.

| Attempt | Timestamp (UTC) |
|---|---|
| 1 | 07:51:29.938 |
| 2 | 07:51:31.496 |
| 3 | 07:51:32.920 |
| 4 | 07:51:34.708 |
| 5 | 07:51:36.520 |

The fifth event triggered the custom Wazuh
correlation rule (100101).

### 3.3 Detection Result

Wazuh successfully identified five failed login
attempts against the same account within the
configured two-minute detection window.

The generated alert was classified at Level 10
and identified the activity as a possible
brute-force attempt.

## 4. Investigation and Analysis

The Wazuh alert was investigated by examining the
Windows Security Event ID 4625 records and the
corresponding custom correlation alert.

The investigation revealed:

- Five failed authentication attempts targeted the
  same account, `hecker`.
- All attempts originated from the local machine,
  as indicated by source IP `127.0.0.1`.
- The attempts occurred within a short time window.
- The fifth failed attempt triggered custom Wazuh
  Rule 100101.
- The alert was assigned Severity Level 10 by Wazuh.

The repeated failures demonstrated how correlation
rules can identify suspicious authentication patterns
that individual event monitoring might not highlight.

## 5. Findings and Conclusion

The investigation confirmed that Wazuh successfully
detected repeated failed login attempts against the
Windows 11 endpoint.

The custom correlation rule (100101) identified the
repeated authentication failures and generated an
alert after the configured threshold was reached.

Since the recorded source IP was `127.0.0.1`, the
activity originated locally rather than from a
separate network device.

**Conclusion:** The lab simulation successfully
demonstrated repeated failed-login detection using
Windows Security logs and custom Wazuh correlation.

## 6. Recommended Remediation

The following measures are recommended:

1. Investigate the account associated with repeated
   authentication failures.
2. Verify whether the activity was authorized or
   unexpected.
3. Review surrounding Windows Security events for
   additional suspicious activity.
4. Monitor repeated authentication failures using
   Wazuh correlation rules.
5. Apply account lockout policies where appropriate.
6. Investigate the originating device if attempts
   originate from a remote IP address.

## 7. Investigation Evidence

### Wazuh Discover — Custom Detection Rule

The following screenshot shows the generated alert
associated with custom Wazuh Rule 100101.

![Wazuh Discover - Rule 100101](../screenshots/01-failed-login-alert.png)

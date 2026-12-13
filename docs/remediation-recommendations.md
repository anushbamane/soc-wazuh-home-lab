# Remediation Recommendations

## 1. Overview

This document outlines recommended investigation, remediation, and preventive measures for the security events detected in the Wazuh Home SOC Lab.

The recommendations are based on the four documented incident investigations and demonstrate how a SOC analyst can respond to suspicious endpoint activity.

## 2. Incident-Based Recommendations

### 2.1 Repeated Failed Login Attempts

**Associated Incident:** Report 01 — Repeated Failed Login Attempts

**Detection:** Windows Security Event ID 4625  
**Wazuh Rule ID:** 100101

Recommended actions:

1. Identify the account targeted by repeated authentication failures.
2. Verify whether the failed login attempts were expected or unauthorized.
3. Review the source IP address and determine whether the activity originated locally or remotely.
4. Examine surrounding authentication events for successful logins following repeated failures.
5. Review account lockout policies and ensure appropriate thresholds are configured.
6. Escalate suspicious authentication activity for further investigation.

### 2.2 Guest Account Enabled

**Associated Incident:** Report 02 — Guest Account Enabled

**Detection:** Windows Security Event ID 4722  
**Wazuh Rule ID:** 100100

Recommended actions:

1. Identify the account that initiated the account enablement.
2. Verify whether enabling the Guest account was authorized.
3. Disable the Guest account if it is not required.
4. Review local user accounts and their permissions.
5. Investigate surrounding account management events for additional changes.
6. Monitor future account enablement events using Wazuh.

### 2.3 Account Discovery

**Associated Incident:** Report 03 — Account Discovery

**Detection:** Sysmon Event ID 1  
**Wazuh Rule ID:** 92031

Recommended actions:

1. Examine the executed command and its purpose.
2. Review the parent and child process relationships.
3. Identify the user account responsible for executing the command.
4. Determine whether the account enumeration was part of legitimate administrative activity.
5. Investigate repeated or unexpected account discovery activity.
6. Review account permissions and apply least-privilege principles where necessary.

### 2.4 Encoded PowerShell Execution

**Associated Incident:** Report 04 — Encoded PowerShell Execution

**Detection:** Sysmon Event ID 1  
**Wazuh Rule ID:** 92057

Recommended actions:

1. Identify the PowerShell command and decode the Base64 content.
2. Examine the decoded command to understand its intended behaviour.
3. Review the parent process, executing user, and process command line.
4. Determine whether the execution was authorized or suspicious.
5. Investigate additional PowerShell activity and related endpoint events.
6. Restrict unnecessary PowerShell access and apply appropriate execution policies where required.
7. Escalate suspicious script execution for further investigation.

## 3. General Security Recommendations

The following measures can improve endpoint security and monitoring across the lab environment:

- Maintain updated operating systems and security software.
- Monitor Windows Security and Sysmon events through Wazuh.
- Regularly review local accounts and their permissions.
- Apply least-privilege access controls.
- Monitor suspicious authentication and process execution patterns.
- Maintain appropriate account lockout and password policies.
- Review Wazuh alerts and investigate unexpected activity.

## 4. Conclusion

The recommendations in this document provide a structured response approach for the four security detections implemented in the Wazuh Home SOC Lab.

The investigation process focuses on identifying the affected account or process, validating whether the activity is authorized, examining related events, and applying appropriate remediation measures.

These practices demonstrate the importance of effective security monitoring, alert investigation, and endpoint security management in a Security Operations Center (SOC).

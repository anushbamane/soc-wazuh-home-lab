# SOC Wazuh Home Lab — Security Monitoring & Incident Investigation

A hands-on Security Operations Center (SOC) home lab built using Wazuh SIEM, Windows 11, Sysmon, Ubuntu Server, and Kali Linux.

This project demonstrates endpoint security monitoring, centralized log collection, custom detection rules, security alert investigation, and MITRE ATT&CK mapping in a virtualized lab environment.

## Project Overview

The objective of this project is to build a practical SOC monitoring environment and investigate security events generated on a monitored Windows endpoint.

Using Wazuh as the SIEM platform, the lab collects and analyzes Windows Security and Sysmon events to identify potentially suspicious activity.

The project focuses on practical SOC workflows, including:

- Endpoint monitoring and log collection.
- File Integrity Monitoring (FIM).
- Windows authentication event investigation.
- Custom Wazuh detection rules.
- Process creation monitoring using Sysmon.
- Security alert analysis and incident documentation.
- MITRE ATT&CK technique mapping.
- Remediation recommendations.

## Lab Architecture

The environment consists of three virtual machines connected through a shared VirtualBox NAT Network.

| Machine | Operating System | IP Address | Purpose |
|---|---|---|---|
| SOC Server | Ubuntu Server | `10.0.2.5` | Wazuh Manager, Indexer, Dashboard |
| Monitored Endpoint | Windows 11 | `10.0.2.4` | Wazuh Agent, Sysmon |
| Testing Machine | Kali Linux | `10.0.2.15` | Security testing and attack simulation |

**Network:** VirtualBox NAT Network — `10.0.2.0/24`

For detailed architecture information, see [Lab Architecture](docs/lab-architecture.md).

## Technologies & Tools

| Technology | Purpose |
|---|---|
| Wazuh SIEM | Security monitoring, log analysis, and alert generation |
| Wazuh Agent | Endpoint event collection |
| Sysmon | Windows process and system activity monitoring |
| Windows 11 | Monitored endpoint |
| Ubuntu Server | SOC server |
| Kali Linux | Security testing environment |
| Oracle VirtualBox | Virtualized lab infrastructure |

## Detection & Investigation Capabilities

The following security activities were investigated and documented.

| # | Investigation | Event Source | Detection Rule |
|---|---|---|---|
| 01 | Repeated Failed Login Attempts | Windows Security — Event ID 4625 | Custom Rule 100101 |
| 02 | Guest Account Enabled | Windows Security — Event ID 4722 | Custom Rule 100100 |
| 03 | Account Discovery | Sysmon — Event ID 1 | Rule 92031 |
| 04 | Encoded PowerShell Execution | Sysmon — Event ID 1 | Custom Rule 92057 |

### Additional Monitoring

- File Integrity Monitoring (FIM) tested using file creation and modification events.
- Windows authentication events investigated.
- Process creation activity examined through Sysmon.
- Custom detection logic implemented and tested.

## Incident Investigation Reports

Each investigation includes detection details, evidence collection, analysis, findings, and remediation recommendations.

1. [Repeated Failed Login Attempts](docs/incident-reports/01-repeated-failed-login.md)
2. [Guest Account Enabled](docs/incident-reports/02-guest-account-enabled.md)
3. [Account Discovery](docs/incident-reports/03-account-discovery.md)
4. [Encoded PowerShell Execution](docs/incident-reports/04-encoded-powershell.md)

## Screenshots

Screenshots of the Wazuh alerts generated during the investigations are available below.

### 01 — Repeated Failed Login Attempts

![Repeated Failed Login Detection](docs/screenshots/01-failed-login-alert.png)

### 02 — Guest Account Enabled

![Guest Account Enabled Detection](docs/screenshots/02-guest-account-enabled.png)

### 03 — Account Discovery

![Account Discovery Detection](docs/screenshots/03-account-discovery.png)

### 04 — Encoded PowerShell Execution

![Encoded PowerShell Detection](docs/screenshots/04-encoded-powershell.png)

## MITRE ATT&CK Mapping

The investigated activities are associated with the following MITRE ATT&CK techniques.

| Technique ID | Technique Name | Associated Investigation |
|---|---|---|
| T1110 | Brute Force | Repeated Failed Login Attempts |
| T1098 | Account Manipulation | Guest Account Enabled |
| T1087 | Account Discovery | Account Discovery |
| T1059.001 | PowerShell | Encoded PowerShell Execution |

See [MITRE ATT&CK Detection Mapping](docs/mitre-attack-mapping.md) for details.

## Documentation

| Document | Description |
|---|---|
| [Lab Architecture](docs/lab-architecture.md) | Virtual machine and network architecture |
| [Incident Reports](docs/incident-reports/) | Detailed investigation reports |
| [MITRE ATT&CK Mapping](docs/mitre-attack-mapping.md) | Mapping detections to ATT&CK techniques |
| [Remediation Recommendations](docs/remediation-recommendations.md) | Recommended investigation and response actions |

## Project Status

The core lab deployment, detection testing, and SOC documentation have been completed.

The project demonstrates a practical home SOC environment for endpoint monitoring, security event investigation, and detection engineering fundamentals.

## Disclaimer

I developed this project in an isolated virtual lab environment for educational and portfolio purposes.

All documented security activities were controlled simulations that I performed on systems I own or manage. The detection of an event does not necessarily indicate malicious activity.

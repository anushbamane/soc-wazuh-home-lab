# Lab Architecture

## 1. Overview

This project uses a virtualized Security Operations Center (SOC) environment built using Oracle VirtualBox and Wazuh SIEM.

The lab consists of three virtual machines connected through a shared VirtualBox NAT Network. The environment is designed to simulate endpoint monitoring, security event collection, threat detection, and incident investigation.

### 1.1 Virtual Machines

| Machine | Operating System | IP Address | Role |
|---|---|---|---|
| SOC Server | Ubuntu Linux | 10.0.2.5 | Wazuh Manager, Indexer and Dashboard |
| Endpoint | Windows 11 | 10.0.2.4 | Monitored endpoint with Wazuh Agent and Sysmon |
| Testing Machine | Kali Linux | 10.0.2.15 | Security testing and attack simulation |

### 1.2 Network Configuration

- Virtualization Platform: Oracle VirtualBox
- Network Mode: NAT Network
- Network Subnet: 10.0.2.0/24
- Network Connectivity: All three virtual machines share the same NAT Network.

## 2. Architecture Diagram

```mermaid
flowchart TD
    subgraph NAT["VirtualBox NAT Network - 10.0.2.0/24"]
        K["Kali Linux - 10.0.2.15"]
        subgraph WIN["Windows 11 - 10.0.2.4"]
            S["Sysmon"]
            A["Wazuh Agent"]
            S --> A
        end
        subgraph UB["Ubuntu Wazuh Server - 10.0.2.5"]
            M["Wazuh Manager"]
            I["Wazuh Indexer"]
            D["Wazuh Dashboard"]
            M --> I --> D
        end
        K -->|"Security Testing"| WIN
        A -->|"Events - TCP 1514"| M
    end
```

## 3. Component Description

| Component | Responsibility |
|---|---|
| Kali Linux | Used to perform security testing and simulate attacks. |
| Windows 11 | Acts as the monitored endpoint. |
| Sysmon | Records detailed system activity and process events. |
| Wazuh Agent | Collects and forwards endpoint security events. |
| Wazuh Manager | Analyzes incoming events using detection rules. |
| Wazuh Indexer | Stores and indexes security alerts and event data. |
| Wazuh Dashboard | Provides a visual interface for security monitoring and investigation. |

## 4. Security Event Flow

1. Security testing is performed using Kali Linux.
2. Windows 11 generates security events.
3. Sysmon records detailed system activity.
4. Wazuh Agent collects and forwards the events.
5. Wazuh Manager analyzes the incoming events.
6. Wazuh Indexer stores the resulting security data.
7. Wazuh Dashboard displays alerts for investigation.

## 5. Network Communication

All three virtual machines communicate through the same VirtualBox NAT Network (10.0.2.0/24).

The following ports are relevant to the lab:

| Port | Protocol | Purpose |
|---|---|---|
| 1514 | TCP | Wazuh Agent communication with Manager |
| 1515 | TCP | Wazuh Agent enrollment |
| 55000 | TCP | Wazuh Server API |
| 443 | TCP | Wazuh Dashboard access |

The Wazuh Dashboard is accessed through a web browser using the Ubuntu server's IP address.

These ports were verified using the `ss -tulpen` command on the Ubuntu Wazuh Server.

## 6. Lab Purpose and Scope

The primary objectives of this lab are:

- Monitor Windows endpoint activity using Wazuh.
- Collect security events through the Wazuh Agent and Sysmon.
- Detect suspicious activities using built-in and custom Wazuh rules.
- Investigate security alerts and identify potential threats.
- Understand the incident detection and investigation workflow used in a SOC environment.

This lab is intended for educational purposes and controlled security testing within a virtual environment.

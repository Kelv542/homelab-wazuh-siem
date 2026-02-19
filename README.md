# Real-Time Security Intelligence Pipeline: Wazuh, Tines, and Slack Integration

##  Executive Summary
This project implements a comprehensive Security Information and Event Management (SIEM) pipeline designed to detect, enrich, and report security anomalies in real-time. By integrating Wazuh (SIEM) with Tines (SOAR) and Slack, the system transforms passive log data into actionable intelligence, reducing Mean Time to Detect (MTTD) and Mean Time to Respond (MTTR) for critical security events such as unauthorized access attempts, privilege escalation, and file integrity modifications.

##  Technical Architecture
The infrastructure is deployed in a hybrid Docker/Host environment on Ubuntu Linux, simulating a production edge node setup.

* **SIEM Core:** Wazuh Manager (Containerized via Docker)
* **Endpoint Monitoring:** Wazuh Agent (Host-level Daemon)
* **Orchestration:** Tines (Webhook receiver, VirusTotal API, & automated logic flow)
* **Alerting:** Slack (Real-time notification delivery)

**Data Pipeline:**
`Host System Calls/Logs -> Wazuh Agent (TCP/1514) -> Docker Gateway -> Wazuh Manager -> Analysis Engine -> Tines Webhook -> Slack API`

##  Active Defense & SOAR Integration

To move beyond passive monitoring, this pipeline incorporates **Security Orchestration, Automation, and Response (SOAR)** alongside **Intrusion Prevention (IPS)** capabilities. 

When a brute-force attack or unauthorized access attempt occurs, the system executes a fully automated response lifecycle in milliseconds:

1. **Detection:** Wazuh Agents monitor `auth.log` and system events, flagging repeated authentication failures (e.g., Rule 2502).
2. **Threat Intelligence Enrichment:** The alert payload is forwarded via webhook to **Tines**, which automatically queries the **VirusTotal API** to assess the source IP's malicious reputation.
3. **Automated Containment:** Simultaneously, Wazuh Manager triggers an **Active Response** command (`firewall-drop` / `host-deny`) to the targeted agent, dynamically updating the host's `iptables` to drop all packets from the attacker.
4. **Alerting:** A high-fidelity, enriched notification is pushed to a dedicated Slack channel for SOC visibility, confirming the threat has already been neutralized.

###  Proof of Concept: The Automated Alert
Below is an example of the enriched Slack notification generated after a simulated SSH brute-force attack from a rogue IP. Notice the threat intelligence enrichment and the automated mitigation action.

<img width="606" height="235" alt="image" src="https://github.com/user-attachments/assets/49b08305-2d70-4193-b81f-25eb668b9e21" />

> **Wazuh Security Alert**
> --------------------------------------
> **Threat Detected:** syslog: User missed the password more than one time
> **Agent:** Homelab-Ubuntu-01 (172.17.0.1)
> **Rule ID:** 2502
> **VirusTotal Score:** 0 / 90 engines
> --------------------------------------
> **Action Taken:** IP Blocked via Host-Deny

###  Automated Workflow Diagram
```mermaid
graph TD
    %% The Attack
    A[Attacker IP] -->|SSH Brute Force| B(Ubuntu Host: Wazuh Agent)
    
    %% Detection
    B -->|auth.log / syslog| C[Wazuh Manager Docker]

    %% SOAR Enrichment & Alerting Pipeline
    C -->|JSON Webhook Alert| D{Tines SOAR}
    D <-->|IP Query / Threat Score| E((VirusTotal API))
    D -->|Enriched Alert| F[Slack Channel]

    %% Active Response / Prevention Pipeline
    C -->|Active Response Command| B
    B -->|host-deny / firewall-drop| G[iptables Firewall]
    G -.->|Drop Packets| A

    %% Styling for visual impact
    classDef attacker fill:#ffe6e6,stroke:#cc0000,stroke-width:2px;
    classDef wazuh fill:#e6f2ff,stroke:#0066cc,stroke-width:2px;
    classDef soar fill:#f2e6ff,stroke:#6600cc,stroke-width:2px;
    classDef action fill:#e6ffe6,stroke:#009933,stroke-width:2px;

    class A attacker;
    class B,C wazuh;
    class D,E,F soar;
    class G action;

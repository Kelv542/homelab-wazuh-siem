Real-Time Security Intelligence Pipeline: Wazuh, Tines, and Slack Integration
Executive Summary
This project implements a comprehensive Security Information and Event Management (SIEM) pipeline designed to detect, enrich, and report security anomalies in real-time. By integrating Wazuh (SIEM) with Tines(SOAR) and Slack, the system transforms passive log data into actionable intelligence, reducing Mean Time to Detect (MTTD) for critical security events such as unauthorized access attempts, privilege escalation, and file integrity modifications.
Technical Architecture
The infrastructure is deployed in a hybrid Docker/Host environment on Ubuntu Linux, simulating a production edge node setup.
* SIEM Core: Wazuh Manager (Containerized via Docker)
* Endpoint Monitoring: Wazuh Agent (Host-level Daemon)
* Orchestration: Tines (Webhook receiver & automated logic flow)
* Alerting: Slack (Real-time notification delivery)
Data Pipeline:
Host System Calls/Logs -> Wazuh Agent (TCP/1514) -> Docker Gateway -> Wazuh Manager -> Analysis Engine -> Tines Webhook -> Slack API
Configuration and Implementation
1. Manager Configuration (Docker)
The Wazuh Manager is configured to filter noise and only forward high-fidelity alerts to the SOAR layer.
* Integration: Custom webhook integration to the Tines platform.
* Threshold Tuning: Alert level set to 10 (Critical) to eliminate false positives and alert fatigue.
XML

<integration>
  <name>custom-tines</name>
  <hook_url>https://api.tines.com/v1/webhooks/REDACTED</hook_url>
  <level>10</level>
  <alert_format>json</alert_format>
</integration>
2. Agent Configuration (Host)
The agent is configured to bypass standard loopback restrictions to communicate with the containerized manager.
* Network Strategy: Utilization of the Docker Bridge interface (docker0) to ensure reliable packet delivery between the host and container network.
XML

<client>
  <server>
    <address>172.17.0.1</address> <port>1514</port>
    <protocol>tcp</protocol>
  </server>
  <enrollment>
    <enabled>no</enabled> </enrollment>
</client>
Technical Challenges and Resolutions
During implementation, several infrastructure constraints required advanced troubleshooting and reconfiguration.
Challenge 1: Docker Bridge Network Isolation
Issue: The Wazuh Agent failed to connect (status='pending') when targeting 127.0.0.1, despite open ports.
Root Cause: Traffic originating from the host to the loopback interface was not correctly routed back through the Docker Gateway, resulting in dropped return packets (ACK).
Resolution: Reconfigured the agent to target the Docker Bridge IP (172.17.0.1), explicitly routing traffic through the container network interface to establish a successful TCP handshake.
Challenge 2: Agent Enrollment Race Condition
Issue: The manager rejected connections with ERROR: Duplicate agent name, preventing authentication.
Root Cause: The agent's auto-enrollment feature was active simultaneously with a pre-existing valid key. Upon service restart, the agent attempted to register a new ID for an existing hostname, triggering a security block.
Resolution:
1. Manually authenticated the agent using agent-auth.
2. Disabled the <enrollment> module in the client configuration to enforce the use of the static key.
3. Purged the stale session data from the manager's database via API.
Challenge 3: Service Recovery Strategy
Issue: The wazuh-db service failed to start (Error reading XML file), causing a complete service outage.
Root Cause: Corruption of the primary configuration file (ossec.conf) during hot-reloading operations inside the container.
Resolution: Executed an incident response procedure:
1. Accessed the container shell to assess file integrity.
2. Restored the configuration from the internal .sample backup.
3. Corrected file ownership and permission bits (chown root:wazuh).
4. Performed a full container restart to restore the database consistency.
Operational Value
This project demonstrates core competencies required for modern Security Operations:
1. Signal-to-Noise Management: Tuning alert thresholds from default (3) to critical (10) effectively manages analyst attention and prevents alert fatigue.
2. Container Networking: Navigating the complexities of host-to-container communication and bridge networking.
3. Infrastructure Resilience: The ability to diagnose service failures, restore configuration integrity, and maintain uptime in a distributed environment.
4. Automated Incident Response: Reducing the latency between detection and notification from minutes to milliseconds using SOAR integration.
Future Roadmap
* Enrichment: Implementation of VirusTotal API lookups within Tines to automatically scan source IPs.
* Active Response: Configuration of Wazuh Active Response to automatically block malicious IPs via iptables upon detection of Level 10 alerts.
* Visualization: Development of an OpenSearch dashboard for trend analysis of authentication failures.

# Threat-Intelligence-Analysis

# Threat Intelligence Analysis with MITRE
In this lab, you are working as a cybersecurity analyst investigating a cyber attack on a biotechnology firm. The attack has been attributed to APT10, a Chinese state-sponsored advanced persistent threat group known for targeting intellectual property and trade secrets. Your objective is to analyze the tactics, techniques, and procedures (TTPs) used in this attack, correlate findings with MITRE ATT&CK, and document your recommendations for mitigation strategies.

# Scenario
APT10 has launched a sophisticated attack on a biotechnology firm specializing in cancer research. The goal of the attack is to exfiltrate sensitive intellectual property, including experimental data and drug formulations. The attack proceeded in several stages.

# Attack Steps:
1: Initial Access
The attackers sent spearphishing emails with a malicious Excel document containing an embedded macro payload.

IOC: Email attachment: financial_report_2024.xlsm.

2. Execution
Once the malicious macro was executed, a PowerShell script downloaded and executed a remote access tool (RAT).

IOC: PowerShell command execution from hxxp://192.168.50.10/ratscript.ps1.

3. Credential Access
APT10 used a credential dumping tool to harvest administrator credentials from memory.

IOC: Memory dump file found in C:\Windows\Temp\dump.dat.

4. Lateral Movement
The attackers leveraged compromised administrator credentials to access secure research servers.

IOC: Unauthorized RDP sessions to 10.30.40.50 from 192.168.100.20.

5. Exfiltration
Sensitive data was compressed into a ZIP archive and exfiltrated via an encrypted connection to a command-and-control (C2) server.

IOC: Outbound HTTPS traffic to biotechsecure-update.com on port 8443.

# Tools & Resources
MITRE website

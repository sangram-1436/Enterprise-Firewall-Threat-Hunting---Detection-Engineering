🛡 Enterprise Firewall Threat Hunting & Detection Engineering Using Splunk
📌 Project Overview

This project simulates an enterprise Security Operations Center (SOC) investigation where firewall logs were ingested and analyzed in Splunk SIEM to detect:

Port scanning activity

Exposed services (RDP, SMB, SSH)

External reconnaissance behavior

Internal lateral movement indicators

Correlation-based attack patterns

The objective was to apply detection engineering principles and build real-time alerting logic similar to production SOC environments.

🏗 Environment & Tools

SIEM Platform: Splunk Enterprise

Log Type: Simulated FortiGate-style firewall logs

Dataset Size: 5,000 events

Detection Type: Threat Hunting + Correlation + Real-time Alerting

📊 Log Structure

The firewall logs contained the following fields:

src_ip

dest_ip

dest_port

action (allow / deny)

protocol

country

bytes_sent

bytes_received

_time

🔎 Investigation Workflow
1️⃣ Baseline Analysis

Established traffic baseline to understand environment behavior.

index=firewall_lab
| stats count
index=firewall_lab
| stats count by action
Findings:

Total Events: 5,000

Allow: 1,609

Deny: 3,391

TCP was dominant protocol

2️⃣ Port Scan Detection (Horizontal Scanning)

Used distinct port counting to detect scanning behavior.

index=firewall_lab action=deny
| stats dc(dest_port) as unique_ports count by src_ip
| where unique_ports > 5
| sort -unique_ports
Detection Logic:

If dc(dest_port) > 5 → possible horizontal port scan.

Findings:

Multiple IPs scanned 14 unique ports

Both external and internal IPs showed scanning behavior

3️⃣ Sensitive Port Monitoring (RDP Exposure)

Monitored high-risk services:

3389 (RDP)

445 (SMB)

22 (SSH)

index=firewall_lab dest_port IN (3389,445,22)
| stats count by src_ip dest_port
| sort -count
Findings:

External IP 91.189.88.152 showed highest successful connections

Repeated targeting of RDP (3389)

High risk of brute-force attempts

4️⃣ Correlation Detection (Scan → Allow Pattern)

Detected IPs that had both deny and allow activity.

index=firewall_lab
| stats values(action) as actions dc(dest_port) as ports by src_ip
| where ports > 5 AND mvcount(actions) > 1
Logic:

If an IP scans multiple ports (deny events) and later gets allowed access → potential exploitation attempt.

Insight:

Simulates attacker probing firewall until exposed service is found.

5️⃣ Internal Lateral Movement Indicator
index=firewall_lab src_ip="10.*"
| stats dc(dest_port) as ports count by src_ip
| where ports > 5
Finding:

Internal IP 10.0.0.5 scanned 14 ports.

Possible scenarios:

Compromised internal host

Malware spreading laterally

Misconfigured scanning tool

🚨 Real-Time Alert Engineering

Created a real-time detection rule in Splunk:

Detection Condition:

Trigger when:

dc(dest_port) > 5
Alert Type:

Real-time monitoring

Per-result trigger

SOC Action:

Generate triggered alert

Escalate for investigation

Block malicious IP at firewall

This simulates enterprise detection engineering workflow.

🎯 Risk Classification Logic
Port	Risk Level
3389 (RDP)	High
445 (SMB)	High
22 (SSH)	Medium
80 (HTTP)	Low

Used service criticality to prioritize alerts.

📌 Key Findings Summary

12+ IPs identified scanning 14 unique ports

Russia and China were highest sources of denied traffic

RDP (3389) was most targeted service

External IP 91.189.88.152 showed highest successful connections

Internal IP 10.0.0.5 demonstrated lateral movement-like behavior

Real-time port scan alert successfully implemented

🛡 Incident Response Simulation

If this were a real enterprise:

Block malicious external IPs at firewall

Investigate exposed RDP services

Review Windows Security Logs (4624 / 4625)

Check EDR telemetry on internal host

Monitor for persistence or re-attempts

📈 Skills Demonstrated

Firewall log analysis

Splunk SPL query development

Detection engineering

Correlation logic design

Threat hunting methodology

SOC alert creation

Risk-based prioritization

Incident response documentation

👨‍💻 Role

SOC Analyst (Detection Engineering & Threat Hunting)

📎 Project Artifacts

📊 Splunk Dashboard Screenshots

🚨 Alert Configuration Evidence

📄 Investigation Report (PDF)

🧠 Detection Queries

🏁 Conclusion

This project demonstrates enterprise-level firewall monitoring, threat hunting, detection engineering, and correlation-based analysis using Splunk SIEM.

It simulates a real SOC investigation workflow from baseline analysis to alert creation and response planning.

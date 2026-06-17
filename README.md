Incident Response: HealthSecure Systems Breach
Tools: Windows Event Logs, Zeek, Snort IDS, EDR Telemetry
Framework: NIST SP 800-61
Type: Incident Response | Threat Analysis | Digital Forensics


Overview
Completed a full incident response investigation for a simulated healthcare software company (HealthSecure Systems) facing an active security breach. The attack began with a phishing email targeting a Finance employee and escalated to attempted lateral movement toward a payroll database and proprietary source code.

This project was completed as part of the Cybersecurity Engineering program at Flatiron School.


Incident Summary
Detail
Description
Initial Vector
Phishing email targeting Finance department
Payload
Obfuscated PowerShell script
Vulnerability Exploited
Cached credentials from a deprovisioned former employee
Attacker Goal
Lateral movement to payroll database and development server
Data at Risk
Payroll records and proprietary source code



Attack Timeline
Phishing Email Delivered — Finance employee receives and opens malicious email
PowerShell Payload Executed — Obfuscated script runs on victim's workstation
Credential Harvesting — Attacker leverages cached credentials from former employee account
Lateral Movement Attempted — Attacker moves toward payroll database and dev server
Detection & Containment — Suspicious activity identified through log analysis and EDR alerts


Investigation Methodology
Evidence Sources Analyzed
Windows Event Logs — Authentication events, process creation, PowerShell execution
Zeek Network Traffic — Connection logs, DNS queries, data exfiltration indicators
Snort IDS Alerts — Signature-based detection of known attack patterns
EDR Telemetry — Endpoint behavior analysis and process lineage
Indicators of Compromise (IOCs)
Obfuscated PowerShell execution from Finance workstation
Authentication events using deprovisioned account credentials
Unusual lateral connection attempts to payroll and development servers
Anomalous outbound network connections


Incident Response Strategy (NIST SP 800-61)
1. 🔍 Detection & Analysis
Reconstructed full attack timeline from log correlation
Identified all affected systems and compromised accounts
2. 🛑 Containment
Isolated affected workstation from network
Disabled compromised legacy credentials immediately
Blocked attacker's network paths to sensitive servers
3. 🧹 Eradication
Removed PowerShell payload and associated artifacts
Audited all active accounts for similar vulnerabilities
Forced credential rotation across affected systems
4. 🔄 Recovery
Restored systems from clean backups
Verified integrity of payroll database and source code
Monitored for signs of re-infection
5. 📋 Lessons Learned
Automated AD offboarding to prevent orphaned accounts
MFA enforcement across all user accounts
SIEM deployment for centralized log monitoring
Linux EDR coverage expansion
Security awareness training for phishing prevention


Deliverables
Incident Response Report — Full technical documentation of the investigation, findings, and remediation steps written for executive stakeholders
IR Pitch Presentation — Professional presentation covering the breach, response strategy, and long-term security improvements


Demo
📹 Watch the IR Pitch presentation
https://www.youtube.com/watch?v=n7Ex_VBc-0w

📊 View project overview
https://www.linkedin.com/in/mac-coderre-562513214/overlay/Project/387441236/treasury/?profileId=ACoAADYuZFoBLN7msBREN-rSLg4H7qEaxXCrXq0

Skills Demonstrated
Incident Response Threat Analysis Digital Forensics Log Analysis Windows Event Logs Zeek Snort IDS EDR NIST SP 800-61 PowerShell Analysis Stakeholder Communication SIEM

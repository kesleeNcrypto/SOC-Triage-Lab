# Ticket ID: A-2703

**Alert Message:** SERVER-MAIL Phishing attempt, possible malware download  
**Severity:** Medium  
**Details:** The user may have opened a malicious email and clicked links or opened attachments.  
**Status:** Open  

## Ticket Comments


## Additional Information
Known malicious file hash: 54e6ea47eb04634d3e87fd7787e2136ccfbcc80ade34f246a12cf93bab527f6b  
Email: Def Communications <76tguyhh6tgftrt7tg.su> <114.114.114.114>  
Sent: Wednesday, December 20, 2025 09:50:14 AM  
To: hr@nc**ypt.com <192.168.125.93>  
Subject: Re: Infrastructure Engineer role  

delivery Vector:Email
Attachment: bfsvc.exe (password protected: ******)
Attachment Type: Executable (disguised as resume)


Indicators of Compromise (IOCs)
File Hash (SHA-256):
54e6ea47eb04634d3e87fd7787e2136ccfbcc80ade34f246a12cf93bab527f6b

Suspicious Indicators Identified:
Executable attachment posing as a document

Password-protected file delivery
Generic hiring-themed social engineering language

Triage Analysis
Validated attachment type mismatch (resume vs executable)
Identified phishing and malware delivery patterns
Reviewed alert context using established triage playbooks
Determined activity could not be classified as benign noise

Triage Outcome
Alert classified as potentially malicious
Relevant IOCs documented
Ticket escalated with clear context for further investigation
Non-actionable noise eliminated from queue

Actions Taken
Categorized alert for escalation
Added IOC details to ticket notes
Provided concise summary to support downstream investigation
Closed triage phase

Analyst Notes
This case demonstrates early-stage alert qualification, phishing detection, and effective noise reduction to support senior analysts in the investigation lifecycle.

Skills Demonstrated
Security Alert Triage
Phishing Detection
IOC Identification and Documentation
SOC Playbook Execution
Clear Escalation Communication

MITRE ATT&CK Mapping
T1566.001 – Phishing: Spearphishing Attachment

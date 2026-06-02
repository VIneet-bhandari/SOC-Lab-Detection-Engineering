\# SOC Lab Project with Splunk, Sysmon, Atomic Red Team \& SOAR Automation



\## Project Overview



This project is a practical SOC (Security Operations Center) lab designed to simulate real-world cyber attack detection, monitoring, and automated incident response workflows.



The main objective of this project is to detect suspicious activity occurring on endpoint systems, collect telemetry using Sysmon, analyze logs inside Splunk SIEM, simulate attacker behavior using Atomic Red Team, and automate alert enrichment and notifications using N8N and Google Gemini AI.



The project demonstrates practical understanding of:



\* SIEM technologies

\* Detection engineering

\* Endpoint monitoring

\* MITRE ATT\&CK framework

\* Attack simulation

\* SOAR automation

\* Security alerting workflows



\---



\# Technologies \& Tools Used



\* Splunk Enterprise

\* Splunk Universal Forwarder

\* Sysmon (System Monitor)

\* Atomic Red Team

\* MITRE ATT\&CK Framework

\* N8N Automation Platform

\* Google Gemini API

\* VMware Workstation

\* Windows 10 Virtual Machine

\* Ubuntu Linux Virtual Machines



\---



\# Project Architecture



```text

Windows Endpoint VM

&#x20;       ↓

Sysmon collects endpoint telemetry

&#x20;       ↓

Splunk Universal Forwarder forwards logs

&#x20;       ↓

Splunk Enterprise ingests and analyzes logs

&#x20;       ↓

Detection queries identify suspicious behavior

&#x20;       ↓

Splunk Alerts trigger webhook

&#x20;       ↓

N8N receives webhook alerts

&#x20;       ↓

Google Gemini enriches and summarizes incidents

&#x20;       ↓

Email notification generated automatically

```



\---



\# Virtual Lab Environment



The SOC lab environment consists of:



\## 1. Windows 10 VM



Used as the endpoint machine where:



\* suspicious activities were simulated,

\* attack simulations were executed,

\* Sysmon was installed for endpoint telemetry collection.



\## 2. Ubuntu Linux VM



Used as:



\* Splunk server,

\* N8N automation server.



\## 3. VMware Workstation



Used to create and manage the virtual lab environment.



\---



\# Sysmon Integration



Sysmon was installed on the Windows endpoint machine to provide deep endpoint visibility.



Sysmon captures:



\* process creation events,

\* PowerShell activity,

\* parent-child process relationships,

\* hashes,

\* user context,

\* command line arguments,

\* registry modifications,

\* network connections.



The generated telemetry was forwarded to Splunk using Splunk Universal Forwarder.



\---



\# Splunk SIEM Configuration



Splunk Enterprise was configured to:



\* receive logs from the Windows endpoint,

\* analyze endpoint telemetry,

\* perform log searches,

\* create detections,

\* generate alerts.



The following Windows logs were monitored:



\* Security Logs

\* System Logs

\* Application Logs

\* PowerShell Operational Logs

\* Windows Defender Logs

\* Sysmon Operational Logs



\---



\# Atomic Red Team Integration



Atomic Red Team was used to simulate real-world attacker behavior based on MITRE ATT\&CK techniques.



Example attack simulations performed:



\* System Information Discovery (T1082)

\* PowerShell Execution (T1059.001)

\* User Discovery (T1033)



These simulations generated realistic telemetry which was captured by Sysmon and analyzed inside Splunk.



\---



\# Detection Engineering



Detection queries were created in Splunk to identify suspicious behavior.



Example detections:



\## PowerShell Detection



```spl

index="mysocproject" EventCode=1 Image="\*powershell.exe"

```



MITRE ATT\&CK:



\* T1059.001 — PowerShell



\---



\## System Information Discovery Detection



```spl

index="mysocproject" EventCode=1 Image="\*systeminfo.exe"

```



MITRE ATT\&CK:



\* T1082 — System Information Discovery



\---



\## User Discovery Detection



```spl

index="mysocproject" EventCode=1 Image="\*whoami.exe"

```



MITRE ATT\&CK:



\* T1033 — System Owner/User Discovery



\---



\# Alerting \& SOAR Automation



Splunk alerts were configured to trigger in real time whenever suspicious behavior was detected.



The alerts were connected to N8N using webhooks.



The automation workflow performs:



1\. Alert reception

2\. Incident enrichment

3\. MITRE ATT\&CK classification

4\. AI-generated alert summarization

5\. Email notification delivery



Google Gemini AI was integrated to automatically:



\* summarize incidents,

\* classify attacker behavior,

\* provide investigation recommendations,

\* generate security analysis reports.



\---



\# MITRE ATT\&CK Mapping



The project maps suspicious activities to MITRE ATT\&CK techniques for professional detection classification.



Example mappings:



| Activity                 | MITRE Technique |

| ------------------------ | --------------- |

| PowerShell Execution     | T1059.001       |

| systeminfo.exe execution | T1082           |

| whoami.exe execution     | T1033           |

| cmd.exe execution        | T1059.003       |



\---



\# Key Features



\* Real-time endpoint monitoring

\* Sysmon telemetry collection

\* SIEM-based detection engineering

\* MITRE ATT\&CK mapping

\* Atomic Red Team attack simulation

\* Automated alert generation

\* AI-powered incident summarization

\* SOAR automation using N8N

\* Email-based incident notification



\---



\# Skills Demonstrated



This project demonstrates practical experience in:



\* SOC Operations

\* SIEM Management

\* Splunk Administration

\* Detection Engineering

\* Endpoint Monitoring

\* Threat Detection

\* Security Automation

\* Incident Response Workflow

\* MITRE ATT\&CK Mapping

\* Log Analysis

\* Security Alerting



\---



\# Future Improvements



Planned future improvements:



\* Advanced Splunk dashboards

\* Threat intelligence integration

\* Additional Atomic Red Team simulations

\* Custom detection rules

\* IOC enrichment

\* Automated incident response actions

\* Multi-endpoint monitoring



\---



\# Disclaimer



This project was created strictly for educational and cybersecurity learning purposes inside an isolated virtual lab environment.



No malicious activity was performed outside the controlled testing environment.




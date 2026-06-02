\# Architecture



\## SOC Lab Architecture Flow



```text

Windows 10 Endpoint VM

&#x20;       ↓

Sysmon collects endpoint telemetry

&#x20;       ↓

Splunk Universal Forwarder forwards logs

&#x20;       ↓

Splunk Enterprise SIEM ingests and analyzes logs

&#x20;       ↓

Detection queries identify suspicious behavior

&#x20;       ↓

Splunk Alerts trigger webhook

&#x20;       ↓

N8N automation workflow receives alert

&#x20;       ↓

Google Gemini enriches and summarizes incident

&#x20;       ↓

Email notification sent to analyst

```



\---



\# Workflow Explanation



\## 1. Windows Endpoint VM



The Windows virtual machine acts as the monitored endpoint system where suspicious activities and attack simulations are performed.



Examples:



\* PowerShell execution

\* Command prompt activity

\* Reconnaissance commands

\* Atomic Red Team simulations



\---



\## 2. Sysmon



Sysmon provides deep endpoint telemetry and logs:



\* process creation,

\* command line execution,

\* PowerShell activity,

\* hashes,

\* parent-child processes,

\* user context.



This improves visibility into attacker behavior on the endpoint.



\---



\## 3. Splunk Universal Forwarder



The Splunk Universal Forwarder collects Windows Event Logs and Sysmon logs from the endpoint machine and forwards them securely to the Splunk SIEM server.



\---



\## 4. Splunk Enterprise SIEM



Splunk acts as the central SIEM platform responsible for:



\* log ingestion,

\* log analysis,

\* threat detection,

\* alert generation,

\* detection engineering.



Custom detection queries are used to identify suspicious activity.



\---



\## 5. Detection Engineering



Detection rules identify attacker behavior such as:



\* PowerShell abuse,

\* reconnaissance activity,

\* suspicious command execution,

\* encoded commands.



These detections are mapped to MITRE ATT\&CK techniques.



\---



\## 6. Splunk Alerts



When a detection query matches suspicious activity, Splunk generates a real-time alert and sends the event data to N8N using webhooks.



\---



\## 7. N8N SOAR Automation



N8N receives the alert and automates the incident response workflow.



The workflow:



\* receives alert data,

\* processes event information,

\* sends data to Google Gemini AI,

\* generates enriched summaries,

\* automates notifications.



\---



\## 8. Google Gemini AI



Google Gemini is used for:



\* incident summarization,

\* MITRE ATT\&CK mapping,

\* severity analysis,

\* investigation recommendations,

\* security alert enrichment.



\---



\## 9. Email Notification



After analysis and enrichment, the final incident report is automatically sent through email notifications to the analyst.



This enables automated SOC-style incident reporting and response workflows.




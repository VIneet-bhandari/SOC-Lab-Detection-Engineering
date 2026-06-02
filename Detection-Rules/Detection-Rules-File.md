\# Detection Rules



\## 1. PowerShell Execution Detection



```spl

index="mysocproject" EventCode=1 Image="\*powershell.exe"

```



\### Purpose



Detects PowerShell execution activity which is commonly abused by attackers for:



\* script execution,

\* malware delivery,

\* credential dumping,

\* post-exploitation.



\### MITRE ATT\&CK



\* T1059.001 — PowerShell



\---



\# 2. System Information Discovery Detection



```spl

index="mysocproject" EventCode=1 Image="\*systeminfo.exe"

```



\### Purpose



Detects system reconnaissance activity where attackers gather:



\* OS details,

\* patch levels,

\* hardware information,

\* system configuration.



\### MITRE ATT\&CK



\* T1082 — System Information Discovery



\---



\# 3. User Discovery Detection



```spl

index="mysocproject" EventCode=1 Image="\*whoami.exe"

```



\### Purpose



Detects attempts to identify:



\* current logged-in user,

\* privilege level,

\* domain/user context.



\### MITRE ATT\&CK



\* T1033 — System Owner/User Discovery



\---



\# 4. Command Prompt Execution Detection



```spl

index="mysocproject" EventCode=1 Image="\*cmd.exe"

```



\### Purpose



Detects Windows Command Shell usage which is frequently used for:



\* command execution,

\* script launching,

\* lateral movement,

\* attacker operations.



\### MITRE ATT\&CK



\* T1059.003 — Windows Command Shell



\---



\# 5. WMIC Execution Detection



```spl

index="mysocproject" EventCode=1 Image="\*wmic.exe"

```



\### Purpose



Detects WMIC usage commonly associated with:



\* system enumeration,

\* remote execution,

\* reconnaissance activity.



\### MITRE ATT\&CK



\* T1047 — Windows Management Instrumentation



\---



\# 6. Encoded PowerShell Command Detection



```spl

index="mysocproject" EventCode=1 CommandLine="\*-enc\*"

```



\### Purpose



Detects Base64-encoded PowerShell commands often used to:



\* obfuscate malicious scripts,

\* evade detection,

\* execute hidden payloads.



\### MITRE ATT\&CK



\* T1027 — Obfuscated Files or Information



\---



\# 7. Suspicious Temp Directory Execution Detection



```spl

index="mysocproject" EventCode=1 CurrentDirectory="\*Temp\*"

```



\### Purpose



Detects processes executed from temporary directories which may indicate:



\* malware staging,

\* payload execution,

\* attacker tooling.



\### MITRE ATT\&CK



\* T1105 — Ingress Tool Transfer



\---



\# 8. Network Configuration Discovery Detection



```spl

index="mysocproject" EventCode=1 Image="\*ipconfig.exe"

```



\### Purpose



Detects network reconnaissance activity used to gather:



\* IP addresses,

\* network adapters,

\* DNS configuration,

\* gateway information.



\### MITRE ATT\&CK



\* T1016 — System Network Configuration Discovery



\---



\# 9. Account Enumeration Detection



```spl

index="mysocproject" EventCode=1 Image="\*net.exe"

```



\### Purpose



Detects use of the Windows net command for:



\* account enumeration,

\* group discovery,

\* share enumeration,

\* administrative actions.



\### MITRE ATT\&CK



\* T1087 — Account Discovery



\---



\# 10. Scheduled Task Creation Detection



```spl

index="mysocproject" EventCode=1 Image="\*schtasks.exe"

```



\### Purpose



Detects scheduled task creation activity commonly used for:



\* persistence,

\* malware execution,

\* automated attacker tasks.



\### MITRE ATT\&CK



\* T1053.005 — Scheduled Task




# Ivestigation01: Initial access via RDP:

Finding 1: Suspected RDP Brute-Force Attack
Investigation Overview
During my investigation of Windows Security Event Logs, I identified multiple failed login attempts targeting the Administrator account through Remote Desktop Protocol (RDP).

Using Windows Event Viewer, I analyzed Event ID 4625 (Failed Logon) and observed repeated authentication failures originating from multiple source IP addresses.

Key Findings
Event ID: 4625 (Failed Logon)
Target Account: Administrator
Logon Type: 10
Source IP Addresses: Multiple IP addresses
Activity: Repeated failed authentication attempts against the same privileged account
Potential Attack Technique: RDP brute-force or password spraying
Analysis
The repeated failed login attempts targeting the Administrator account from multiple IP addresses suggest a possible brute-force attack against the system's RDP service.

This activity may indicate that an attacker was attempting to guess the Administrator account password to gain unauthorized remote access.

However, further investigation is required to determine whether any login attempts were successful.

Assessment
The observed pattern is consistent with a suspected RDP brute-force attack targeting a privileged account.

To determine whether the attack succeeded, I would correlate the failed login events with Event ID 4624 (Successful Logon), particularly Logon Type 10, and examine the source IP addresses and timestamps.

Evidence
Screenshot 1: Windows Security Event ID 4625 showing repeated failed RDP login attempts targeting the Administrator account.
<img width="1907" height="962" alt="Task3_Failed_Logon_User-Administrator" src="https://github.com/user-attachments/assets/00ab46a9-d41e-456e-80e0-1decf056eeb2" />




Investigation Overview
Following the identification of multiple failed authentication attempts targeting the Administrator account, I continued investigating the Windows Security logs to determine whether any login attempts were successful.

Using Windows Event Viewer, I filtered for Event ID 4624 (Successful Logon) and identified a successful authentication event associated with the following source IP address:

203.205.34.107

Key Findings
Event ID: 4624 (Successful Logon)
Source IP Address: 203.205.34.107
Target Account: Administrator (identified during the investigation)
Logon Type: 10 (RemoteInteractive/RDP), as indicated by the lab context
Process Name: C:\Windows\System32\svchost.exe
Date: 20 May 2025
Potential Attack Technique: RDP brute-force leading to unauthorized access
Analysis
The successful authentication event was identified during an investigation involving repeated failed login attempts against the Administrator account from multiple source IP addresses.

The source IP address 203.205.34.107 was associated with the successful logon event, making it an important indicator for further investigation.

The sequence of failed authentication attempts followed by a successful login is consistent with a possible successful brute-force attack.

However, additional correlation is required to establish whether this IP address was responsible for earlier failed attempts and whether the successful authentication was unauthorized.

Assessment
The discovery of a successful logon event following repeated authentication failures raises concerns about possible compromise of the Administrator account.

Further investigation of Windows Security and Sysmon logs would help determine what activities occurred after the successful login, including suspicious process execution, privilege escalation, or persistence mechanisms.

Evidence
Screenshot 2: Windows Security Event ID 4624 showing successful authentication associated with source IP address 203.205.34.107.
<img width="1561" height="766" alt="Task3_Successful_logonType10_User-Admin" src="https://github.com/user-attachments/assets/2c772912-0688-4670-a823-6eab03a76b0d" />
<img width="1552" height="827" alt="Task3_Successful_logonType10_User-Admin png(2)" src="https://github.com/user-attachments/assets/4efd270c-51c6-4bbb-a46e-b4e9a7ddd6ce" />






Finding 3: Identification of Suspicious Workstation Name
Observation
While investigating successful authentication events in Windows Security logs, I examined Event ID 4624 (Successful Logon) and identified a workstation name associated with a network authentication event.

The following details were extracted:

Event ID: 4624 (Successful Logon)
Logon Type: 3 (Network Logon)
Authentication Package: NTLM
Logon Process: NtLmSsp
Workstation Name: DESKTOP-QNBC4UU
Date: 20 May 2025
Analysis
The workstation name DESKTOP-QNBC4UU was recorded in the successful authentication event.

This information provides an additional indicator that can be used to investigate the source of the suspicious login activity.

The use of NTLM authentication and Logon Type 3 indicates that the authentication occurred over the network.

However, the workstation name alone does not confirm that the device belonged to the attacker, since workstation names can be misleading or manipulated.

Assessment
The identification of the workstation name provides additional context for the suspected brute-force investigation.

Correlating this workstation name with the previously identified source IP address 203.205.34.107, authentication timestamps, and other Windows Security events could help determine whether the events are associated with the same suspicious activity.

Evidence
Screenshot 3: Windows Security Event ID 4624 showing the workstation name DESKTOP-QNBC4UU associated with a successful network logon.
<img width="1555" height="771" alt="Task3_Logon_WorkstationName" src="https://github.com/user-attachments/assets/862be70d-fed5-43a5-bd11-acc117d2a514" />



# Investigation02: Initial Acccess via Phishing:

Finding 4: Malicious LNK File Used for Second-Stage Malware Delivery
Observation
During my investigation of a suspected phishing attack, I identified a suspicious Windows shortcut (.lnk) file named Official Website.

Upon examining the shortcut's properties, I discovered that its target field contained a command referencing an external URL rather than a normal website shortcut.

The URL contained the following suspicious components:/wp16.hqywlqpa.thm:8000/cgi-bin/

Key Findings
File Name: Official Website
File Type: Windows Shortcut (.lnk)
Suspicious Target: External URL referencing a /cgi-bin/ path.
Port: 8000
Potential Attack Technique: Malicious shortcut execution and second-stage payload delivery.
Analysis

The shortcut appeared to be disguised as a legitimate website link, potentially encouraging the user to open it.

However, inspection of its target revealed a reference to an external server using port 8000 and a /cgi-bin/ endpoint.

This suggests that the shortcut may have been configured to initiate a command or request to retrieve additional malicious content.

The suspicious target is consistent with a possible multistage malware delivery technique.

MITRE ATT&CK Mapping
T1204.002: User Execution, Malicious File: The attack relies on a user opening a malicious shortcut.
T1105: Ingress Tool Transfer: Potential retrieval of additional malicious content from an external server.
Assessment

The suspicious shortcut target indicates a potential attempt to execute commands or retrieve a second-stage payload through user interaction.

However, the screenshot alone does not confirm that the download succeeded or that additional malware was executed.

Further analysis of Sysmon process creation and network connection events would help verify the execution chain.

Evidence

Screenshot 4: Properties of the suspicious "Official Website" shortcut showing an external URL in the target field.
<img width="1912" height="826" alt="Task4_MaliciousLink_DoawnloadNextStage" src="https://github.com/user-attachments/assets/1bda00a2-84db-4d63-85db-dc929573aa96" />
<img width="1912" height="826" alt="Task4_MaliciousLink_DoawnloadNextStage" src="https://github.com/user-attachments/assets/883faa14-f51e-4c89-970c-8046f6ca7dfa" />




# Investigation03: Initial access via Phishing:

User downloads malicious zip file via the browser, the user then unzips the file to the pictures folder, sysmon ID 11.
<img width="1917" height="827" alt="Task5_UserDoawnloadsMalicousPhishingZipFile" src="https://github.com/user-attachments/assets/a9a12ad7-2db5-4ce1-a7ed-e7b3656e7878" />
<img width="1916" height="822" alt="Task5_UnzipedFile_PicturesFolder" src="https://github.com/user-attachments/assets/115ffdd7-5213-4689-90aa-1fc74fda9be1" />

Malicious file the malware tried to connect to, sysmon ID 22:
<img width="1907" height="827" alt="Tak5_DNS " src="https://github.com/user-attachments/assets/29600554-28e7-4a28-bf44-1218df438f60" />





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

During my investigation of Windows Sysmon logs using Event Viewer, I identified suspicious activity involving a ZIP file downloaded through Microsoft Edge, followed by the creation of an executable file and suspicious DNS activity.

I correlated Sysmon Event IDs 11 and 22 to trace the sequence of events and identify potential indicators of malware execution.

1. Suspicious ZIP File Download (Sysmon Event ID 11)
I identified a file creation event associated with Microsoft Edge (msedge.exe), indicating that a ZIP archive named top-cats.zip had been downloaded.

Key findings:

Event ID: 11 (File Creation)
Process: msedge.exe
File: top-cats.zip
Location: C:\Users\Administrator\Downloads\
Timestamp: 20 May 2025, 18:58:28 UTC
The event showed the creation of a Zone.Identifier alternate data stream associated with the ZIP file, consistent with a file downloaded from an external source.

Evidence: Screenshot 1 showing Sysmon Event ID 11 and the downloaded ZIP archive.

2. Suspicious Executable Created in Pictures Directory
Further analysis of Sysmon Event ID 11 revealed that Windows Explorer (explorer.exe) created an executable file in the Pictures directory.

Key findings:

Event ID: 11 (File Creation)
Process: explorer.exe
File: best-cat.jpg.exe
Location: C:\Users\Administrator\Pictures\
Timestamp: 20 May 2025, 18:58:43 UTC
The filename used a suspicious double extension (.jpg.exe), potentially disguising an executable as an image file.

This behavior was consistent with a possible attempt to deceive the user into executing a malicious file.

Evidence: Screenshot 2 showing the creation of best-cat.jpg.exe.

3. Suspicious DNS Query (Sysmon Event ID 22)
I continued investigating Sysmon logs and identified DNS activity originating from the suspicious executable.

Key findings:

Event ID: 22 (DNS Query)
Process: best-cat.jpg.exe
Process ID: 5484
Queried Domain: rjj.store
Query Status: 9003 (NXDOMAIN)
Timestamp: 20 May 2025, 18:59:15 UTC
The DNS event confirmed that the executable attempted to resolve the domain rjj.store.

However, the query returned NXDOMAIN, indicating that the domain could not be resolved. Therefore, successful communication with the domain was not established.

Evidence: Screenshot 3 showing Sysmon Event ID 22 and the suspicious DNS query.

4. Analysis and Assessment
The investigation revealed a suspicious sequence of events involving:

A ZIP archive downloaded through Microsoft Edge.
An executable with a misleading .jpg.exe extension created in the Pictures directory.
A subsequent DNS query initiated by the executable.
The combination of these activities suggests a possible phishing-related malware infection involving file masquerading and attempted external communication.

Although the executable generated a DNS query, further investigation would be required to confirm successful command-and-control communication or determine the malware's capabilities.

5. MITRE ATT&CK Mapping
T1036.007: Masquerading, Double File Extension: The executable used a .jpg.exe extension to resemble an image.
T1204.002: User Execution, Malicious File: Potential user interaction with the suspicious executable.
6. Conclusion
This investigation demonstrated my ability to analyze and correlate Windows Sysmon events to identify suspicious file activity and potential malware behavior.

By examining file creation and DNS query logs, I identified a disguised executable and traced its attempt to communicate with an external domain.

The findings highlight the importance of correlating multiple event types when investigating potential phishing and malware incidents.

Screenshots
Screenshot 1: ZIP File Download

<img width="1917" height="827" alt="Task5_UserDoawnloadsMalicousPhishingZipFile" src="https://github.com/user-attachments/assets/35be954c-17e8-4ccb-bf01-fb6d49a3cfaa" />


Screenshot 2: Suspicious Executable Creation

<img width="1916" height="822" alt="Task5_UnzipedFile_PicturesFolder" src="https://github.com/user-attachments/assets/115ffdd7-5213-4689-90aa-1fc74fda9be1" />

Screenshot 3: Suspicious DNS Activity

<img width="1907" height="827" alt="Tak5_DNS " src="https://github.com/user-attachments/assets/29600554-28e7-4a28-bf44-1218df438f60" />








# Initial Access Via USB

During my investigation of Windows Sysmon logs, I identified suspicious activity involving an executable launched from a USB drive.

By correlating Sysmon Event ID 1 (Process Creation) and Event ID 11 (File Creation), I traced the execution of a suspicious file, the creation of another executable on the local system, and the propagation of a suspicious executable to a second USB drive.

1. Suspicious Executable Launched from USB Drive

Sysmon Event ID: 1 (Process Creation)

The investigation revealed that an executable was launched from the E: drive.

Key findings:

Event ID: 1 (Process Creation)
Executable: Open Sandisk 4GB USB.exe
File Path: E:\Open Sandisk 4GB USB.exe
Process ID: 1108
Timestamp: 20 May 2025, 19:34:06 UTC

The executable's name appeared to imitate a legitimate USB device, potentially misleading the user into believing it was required to access the drive.

This behavior is consistent with a possible social engineering technique used to encourage execution of malicious files.

Evidence: Screenshot 1 showing Sysmon Event ID 1 and the executable launched from the USB drive.

2. Suspicious Executable Dropped on the Local System

Sysmon Event ID: 11 (File Creation)

Further analysis revealed that the same process created an executable file in the Windows Public Documents directory.

Key findings:

Event ID: 11 (File Creation)
Source Process: E:\Open Sandisk 4GB USB.exe
Created File: winupdate.exe
File Path: C:\Users\Public\Documents\winupdate.exe
Timestamp: 20 May 2025, 19:34:06 UTC

The filename winupdate.exe resembles a legitimate Windows update-related executable, potentially indicating an attempt to disguise malicious activity.

The creation of this file suggests that the USB-launched executable was responsible for dropping an additional executable onto the system.

Evidence: Screenshot 2 showing Sysmon Event ID 11 and the creation of winupdate.exe.

3. Suspicious File Propagation to Another USB Drive

Sysmon Event ID: 11 (File Creation)

I also identified another file creation event involving the same source process, this time targeting the F: drive.

Key findings:

Event ID: 11 (File Creation)
Source Process: E:\Open Sandisk 4GB USB.exe
Created File: Open Data Traveler 32 GB USB.exe
Destination: F:\Open Data Traveler 32 GB USB.exe
Timestamp: 20 May 2025, 19:34:06 UTC

The creation of an executable on a second USB drive suggests that the suspicious program may have attempted to spread through removable storage devices.

The filename again imitates a USB device, potentially encouraging another user to execute the file.

Evidence: Screenshot 3 showing Sysmon Event ID 11 and the executable created on the F: drive.

4. Analysis and Assessment

The investigation revealed a suspicious sequence of activity:

An executable was launched from the E: USB drive.
The executable created winupdate.exe in the Public Documents directory.
The same process created another executable on the F: USB drive.

These findings are consistent with USB-based malware propagation, where malicious executables are copied between removable storage devices.

The use of device-related filenames and a Windows update-like filename suggests possible masquerading techniques intended to deceive users.

Although the logs confirm file creation on the second drive, additional investigation would be required to determine whether the newly created executable was subsequently executed.

5. MITRE ATT&CK Mapping
T1091: Replication Through Removable Media: The suspicious executable created another executable on a separate USB drive.
T1036: Masquerading: The executable filenames appeared to imitate legitimate USB devices and Windows update software.
T1204.002: User Execution, Malicious File: Potential user interaction with the suspicious executable.
6. Conclusion

This investigation demonstrated my ability to correlate Sysmon process creation and file creation events to identify suspicious activity involving removable storage devices.

By tracing the execution of a suspicious executable from one USB drive, I identified additional files created on the local system and a second USB drive.

The findings strongly suggest a possible USB-based malware propagation technique, highlighting the risks associated with executing untrusted files from removable media.

Evidence Screenshots

Screenshot 1: Suspicious USB Executable

<img width="1282" height="632" alt="Task6_MaliciousUSBFile" src="https://github.com/user-attachments/assets/a0284e35-3908-493f-8df2-ef81321f6104" />


Screenshot 2: Suspicious File Dropped on Disk

<img width="1562" height="772" alt="Task6_SuspiciousFileDrop" src="https://github.com/user-attachments/assets/ec31567d-dd54-400b-a36b-7899daedafac" />


Screenshot 3: Potential Malware Propagation

<img width="1562" height="766" alt="Task6_MalwarePropagateToFdrive" src="https://github.com/user-attachments/assets/3f9cac3c-a843-4e0a-ad89-a3f9a04aedd3" />







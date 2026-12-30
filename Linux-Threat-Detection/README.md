# Investigation01- Detecting SSH attacks
Investigation Overview

During my investigation of Linux authentication logs, I identified suspicious SSH login activity involving multiple source IP addresses attempting to authenticate against the system.

Using the /var/log/auth.log file, I discovered repeated failed authentication attempts targeting the root, roy, and sol accounts.

The suspicious activity began on 21 August 2025, with multiple IP addresses attempting to authenticate through the SSH service.

Further investigation revealed a successful SSH login to the privileged root account.

1. Identifying Failed SSH Login Attempts

I examined the Linux authentication logs using:

cat auth.log | grep 'Fail'

The results revealed multiple failed SSH authentication attempts originating from different IP addresses.

Key findings:

Log Source: /var/log/auth.log
Service: SSH (sshd)
Attack Date: 21 August 2025
Targeted Usernames: root, roy, sol
Activity: Repeated failed password authentication attempts
Potential Attack: SSH brute-force or distributed password guessing

The logs showed repeated attempts against the privileged root account, while roy and sol were recorded as invalid usernames.

Some entries also contained the message message repeated 2 times, indicating that additional failed authentication events had been grouped together in the logs.

The repeated failures from multiple source IP addresses are consistent with a suspected distributed SSH brute-force attack.

Evidence: Screenshot 1 showing multiple failed SSH authentication attempts.

2. Identifying Successful Root Authentication

After identifying the failed login attempts, I searched the authentication logs for successful SSH logins involving the root account.

Command used:

grep "sshd.*Accepted.*for root" /var/log/auth.log

The search revealed the following event:

2025-08-21T17:10:08.113644+00:00 thm-vm sshd[16876]: Accepted password for root from 91.224.92.79 port 51555 ssh2

Key findings:

Timestamp: 21 August 2025, 17:10:08 UTC
Target Account: root
Source IP Address: 91.224.92.79
Source Port: 51555
Authentication Method: Password
Authentication Result: Successful
Service: SSH

This event confirms that the root account was successfully authenticated through SSH from the identified IP address.

The successful login occurred after the previously observed failed authentication attempts.

However, the available evidence does not establish whether the successful login originated from the same attacker or was authorized.

Evidence: Screenshot 2 showing successful SSH authentication to the root account.

3. Analysis and Assessment

The investigation revealed several suspicious indicators:

Multiple failed SSH authentication attempts from different source IP addresses.
Repeated password attempts targeting the privileged root account.
Authentication attempts against invalid usernames, including roy and sol.
A subsequent successful SSH authentication to the root account from 91.224.92.79.

These findings are consistent with a possible distributed SSH brute-force campaign.

The successful authentication to the root account is particularly concerning because it provides access to a highly privileged Linux account.

Further investigation of user activity, command history, and system logs would be required to determine whether the login resulted in unauthorized access or malicious activity.

4. MITRE ATT&CK Mapping
T1110.001: Brute Force, Password Guessing: Repeated password authentication attempts against SSH accounts.
T1078: Valid Accounts: Potential use of valid credentials to authenticate successfully to the root account.
5. Conclusion

This investigation demonstrated my ability to analyze Linux authentication logs to identify suspicious SSH login activity.

By examining failed authentication attempts and correlating them with successful login events, I identified a potential brute-force attack targeting multiple user accounts.

The discovery of a successful root authentication event highlighted the possibility of privileged account compromise and the importance of investigating suspicious authentication patterns.

Evidence Screenshots

Screenshot 1: Failed SSH Authentication Attempts

<img width="1917" height="836" alt="Screenshot 2026-12-30 123301" src="https://github.com/user-attachments/assets/622bb0e8-b69b-451a-8d21-1c220876c710" />


Screenshot 2: Successful Root Authentication

<img width="1705" height="150" alt="Screenshot 2026-12-30 124527" src="https://github.com/user-attachments/assets/5380221d-d3dd-4f13-98ff-7597bd7a7a10" />





# Investigation02- Initial Access Via Services 

Investigation Overview

During my investigation of Linux web server logs, I analyzed the Nginx access logs located at /var/log/nginx/access.log and identified suspicious HTTP requests targeting the /ping endpoint.

The requests originated from the same source IP address and contained operating system commands embedded within the host parameter.

The activity suggests that an attacker was attempting to exploit a command injection vulnerability to execute unauthorized commands on the web server.

1. Identifying Suspicious HTTP Requests

Log Source: /var/log/nginx/access.log

Source IP: 10.14.105.255

Date: 26 August 2025

Target Endpoint: /ping

The attacker submitted multiple requests containing suspicious commands.

HTTP Request-Potential Purpose
/ping?host=whoami-Test whether the application executes operating system commands.
/ping?host=;whoami-Attempt to execute the whoami command using shell command separation.
/ping?host=;ls-List files and directories.
/ping?host=;pwd-Identify the current working directory.
/ping?host=;cat+/opt/trypingme/main.py-Attempt to read the application's Python source code.

The semicolon (;) is particularly important because it can be used to separate commands in a Linux shell.

If the application passes unsanitized user input to a shell, an attacker may be able to execute additional commands.

2. Evidence of Command Injection

The access logs showed several suspicious requests returning HTTP 200 (OK) responses.

For example:

GET /ping?host=;ls HTTP/1.1" 200
GET /ping?host=;pwd HTTP/1.1" 200
GET /ping?host=;cat+/opt/trypingme/main.py HTTP/1.1" 200

These responses suggest that the application processed the requests successfully.

However, HTTP 200 alone does not prove that the operating system commands executed successfully. Response content or host-level telemetry would be needed to confirm execution.

3. Suspected Reverse-Shell Attempt

Further analysis revealed a suspicious request containing URL-encoded Python code.

The payload included references to:

python3
socket
subprocess
os
pty.spawn
10.14.105.255
Port 1337

These components are consistent with a Python reverse-shell payload.

The request returned:

HTTP 504

An HTTP 504 Gateway Timeout indicates that the server acting as a gateway or proxy did not receive a timely response from its upstream service.

This may occur when a malicious command causes the application to hang or wait for an external connection.

However, the HTTP 504 response does not confirm that a reverse shell was established.

4. Analysis and Assessment

The investigation revealed a suspicious sequence of activity:

An attacker submitted crafted requests to the /ping endpoint.
The attacker attempted to inject operating system commands through the host parameter.
Several requests returned HTTP 200 responses.
The attacker attempted to read the application's Python source code.
A subsequent request contained a Python reverse-shell payload.

These findings strongly indicate an attempted command injection attack against the web application.

The attacker's activity suggests an attempt to move from initial exploitation toward remote command execution and potentially establish an interactive shell.

5. MITRE ATT&CK Mapping
T1190: Exploit Public-Facing Application: Attempted exploitation of a vulnerable web application.
T1059.004: Unix Shell: Attempted execution of Linux shell commands.
T1059.006: Python: Attempted execution of Python code associated with a reverse shell.
6. Conclusion

This investigation demonstrated my ability to analyze Nginx access logs and identify suspicious HTTP requests associated with command injection attacks.

By examining request parameters, HTTP response codes, and URL-encoded payloads, I identified attempts to execute operating system commands, access application source code, and potentially establish a reverse shell.

The findings are consistent with an attempted exploitation of a web application through command injection.

Further investigation would be required to confirm successful remote code execution or reverse-shell connectivity.

Evidence

Screenshot 1: Nginx Access Logs Showing Command Injection Attempts

<img width="1917" height="607" alt="Screenshot 2026-12-30 131545" src="https://github.com/user-attachments/assets/f9718bfd-c82a-4adb-8be1-a873a7c8a3c7" />



Audit logs investigation

Investigation Overview

Following the discovery of suspicious command injection attempts in the Nginx access logs, I investigated Linux process execution activity using ausearch and the audit logs located at /var/log/audit/audit.log.

The objective was to determine whether the suspicious commands observed in the HTTP requests were successfully executed on the web server.

By examining process IDs, parent process IDs, and command-line arguments, I identified evidence confirming successful operating system command execution through the vulnerable web application.

1. Confirming Successful Command Execution

I searched the Linux audit logs for execution of the whoami command.

Command used:

ausearch -i -x whoami

The results revealed:

type=PROCTITLE
proctitle=whoami
 
type=SYSCALL
syscall=execve
success=yes
exit=0
pid=1020
ppid=1018
exe=/usr/bin/whoami

Key findings:

Executed Command: whoami
Process ID: 1020
Parent Process ID: 1018
Execution Status: Successful
User: ubuntu
Working Directory: /opt/trypingme

This confirmed that the whoami command was successfully executed on the Linux system.

2. Identifying the Parent Process

To investigate how the command was executed, I searched for its parent process.

Command used:

ausearch -i --pid 1018

The results revealed:

proctitle=/bin/sh -c ping -c 2 ;whoami

Additional details showed:

pid=1018
ppid=577
exe=/usr/bin/dash
success=yes

Analysis:

The command was executed through /bin/sh, which processed the injected shell command:

ping -c 2 ;whoami

The semicolon (;) acted as a command separator, allowing whoami to execute independently of the intended ping operation.

This provides strong evidence that the application passed user-controlled input to a system shell without sufficient sanitization.

3. Tracing Execution Back to the Web Application

I continued investigating the parent process using:

ausearch -i --pid 577

The audit logs revealed:

proctitle=/usr/bin/python3 /opt/trypingme/main.py

Key findings:

Application: /opt/trypingme/main.py
Interpreter: Python 3
Process ID: 577
Parent Process ID: 1
Execution User: ubuntu

This established a process relationship between the vulnerable Python application, the shell, and the injected command.

Observed process chain:

python3 (PID 577) → sh (PID 1018) → whoami (PID 1020)

4. Identifying Additional Injected Commands

I investigated additional processes associated with the Python application.

Command used:

ausearch -i --ppid 577 | grep 'proctitle'

The results revealed multiple shell commands executed through the application:

ping -c 2 hello
ping -c 2 whoami
ping -c 2 ;whoami
ping -c 2 ;ls
ping -c 2 ;pwd
ping -c 2 ;cat /opt/trypingme/main.py

A later entry also showed a Python command containing:

python3 -c 'import socket,subprocess,os;...'

This command contained components consistent with a Python reverse-shell payload.

Analysis:

The attacker progressed from testing the application's behavior to executing system commands and attempting to establish remote shell access.

The audit logs confirmed shell process execution associated with the injected commands.

However, the available evidence does not establish whether the reverse-shell connection was successfully established.

5. Security Assessment

By correlating Nginx access logs with Linux audit logs, I confirmed that the suspicious HTTP requests resulted in operating system command execution.

The investigation established the following:

The attacker submitted crafted HTTP requests targeting the /ping endpoint.
The vulnerable Python application passed user-controlled input to a shell.
The shell executed injected operating system commands.
The attacker attempted to enumerate the system and read application source code.
A subsequent payload attempted to establish a Python reverse shell.

These findings confirm successful command injection and demonstrate how a vulnerable web application can provide an attacker with unauthorized command execution capabilities.

6. MITRE ATT&CK Mapping
T1190: Exploit Public-Facing Application: Exploitation of the vulnerable /ping endpoint.
T1059.004: Unix Shell: Execution of commands through /bin/sh.
T1059.006: Python: Attempted execution of Python code associated with a reverse shell.
7. Conclusion

This investigation demonstrated my ability to correlate web server access logs with Linux audit logs to confirm malicious command execution.

By tracing process IDs and parent-child relationships, I identified the vulnerable Python application responsible for launching shell processes and confirmed that attacker-controlled commands executed successfully.

The investigation also revealed an attempted Python reverse shell, highlighting the potential impact of command injection vulnerabilities.

Evidence Screenshots

Screenshot 1: Linux Audit Logs Confirming Command Execution

<img width="1917" height="810" alt="Screenshot 2026-12-30 160157" src="https://github.com/user-attachments/assets/a4aa4f3d-c47c-4969-a279-deec93d837be" />


Screenshot 2: Linux Audit Logs Showing Multiple Injected Commands

<img width="1917" height="321" alt="Screenshot 2026-12-30 160824" src="https://github.com/user-attachments/assets/c446e756-05a5-4271-8b82-d44943b88e3d" />







# Investigation02 

Investigation Overview
During a SOC investigation, I received a simulated SIEM alert indicating a spike in system discovery commands on a Linux endpoint.

I investigated the activity using Linux audit logs and the ausearch utility to identify the processes responsible for executing the commands.

The initial investigation revealed that the itsupport user executed the hostname command.

1. Initial Discovery Command
I searched the Linux audit logs using:



sudo ausearch -i -x hostname
The results revealed the following information:

User: itsupport
Executed Command: hostname
Process ID: 3772
Parent Process ID: 3771
Working Directory: /home/itsupport
Timestamp: 11 September 2025, 18:29:48 UTC
Execution Status: Successful
The hostname command is commonly used to identify the name of a Linux system.

Although this command is legitimate, its execution alongside multiple other discovery commands may indicate suspicious reconnaissance activity.

2. Investigating the Parent Process
To determine what launched the hostname command, I investigated its parent process.

Command used:



sudo ausearch -i --pid 3771
The results revealed:



proctitle=bash debug.sh
This indicated that the hostname command was launched by a Bash script named debug.sh.

Key findings:

Parent Process: bash
Script: debug.sh
Process ID: 3771
Parent Process ID: 3759
Execution User: itsupport
This finding suggested that the discovery activity was being performed through a script rather than individual manually entered commands.

3. Identifying Additional Discovery Commands
I continued investigating processes launched by the Bash script.

Command used:



sudo ausearch -i --ppid 3771 | grep 'proctitle'
The results revealed several system discovery commands:

Command	Purpose
hostname	Identifies the system hostname.
uname -a	Retrieves operating system and kernel information.
lscpu	Displays CPU architecture and hardware information.
uptime	Shows system uptime and load averages.
free -h	Displays available and used memory.
df -hT	Displays disk usage and filesystem types.
ps -eo ...	Lists running processes and resource usage.
The commands were executed within a short period, indicating automated system information gathering.

4. Process Tree Analysis
By correlating process IDs and parent process IDs, I identified the following execution chain:

bash debug.sh (PID 3771) → hostname (PID 3772)

Additional discovery commands, including uname, lscpu, free, df, and ps, were also launched by the same parent process.

This confirmed that the discovery activity originated from the Bash script.

5. Security Assessment
The investigation revealed that the itsupport account executed a Bash script responsible for gathering system information.

The rapid execution of multiple discovery commands is consistent with automated reconnaissance activity.

However, these commands can also be used legitimately by system administrators for troubleshooting and diagnostics.

Further investigation would be required to determine whether debug.sh was an authorized administrative script or part of malicious activity.

6. MITRE ATT&CK Mapping
The observed activity aligns with several MITRE ATT&CK Discovery techniques:

T1082: System Information Discovery: Commands such as hostname, uname -a, lscpu, and uptime.
T1057: Process Discovery: The ps command was used to enumerate running processes.
T1083: File and Directory Discovery: Potentially relevant to filesystem inspection, although df primarily reports filesystem capacity rather than enumerating files.
7. Conclusion
This investigation demonstrated my ability to investigate SIEM alerts by correlating Linux audit logs and tracing parent-child process relationships.

By identifying the debug.sh script and examining its child processes, I established the source of multiple system discovery commands.

The findings highlight the importance of investigating command execution patterns rather than treating individual commands as malicious without additional context.

Evidence
Screenshot 1: Linux Audit Logs Showing System Discovery Commands

<img width="1917" height="831" alt="Screenshot 2026-12-30 173009" src="https://github.com/user-attachments/assets/793ace1b-f3ab-42e5-8f70-e2bd0bd144d6" />



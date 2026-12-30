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


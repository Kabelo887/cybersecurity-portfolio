# Phishisng Analysis 
Email is trying to impersonate a reputable brand to legitimize its authenticity:
<img width="1917" height="827" alt="Task7-Phishing-Analysis" src="https://github.com/user-attachments/assets/a0175e84-54ce-4eb0-b982-345af42226f7" />

Finding: Suspicious From Header | Netflix Brand Impersonation

Observation:

During the analysis of a suspected Netflix phishing email, I identified several suspicious indicators within the From header.

The sender's email address was:

JGQ47wazXe1xYVBrkeDg-JOg7ODDQwWdR@JOg7ODDQwWdR-yVkCaBkTNp[.]gogolecloud[.]com

Key Findings:

Suspicious Display Name: The sender's display name contained UTF-8 encoded Unicode characters, potentially used to visually impersonate Netflix.
Unrelated Sender Domain: The email originated from an address using gogolecloud.com, which is unrelated to Netflix's official domain.
Possible Typosquatting: The domain gogolecloud.com closely resembles googlecloud.com, suggesting an attempt to imitate a legitimate cloud provider.
Randomized Email Address: The sender's username contained an unusual sequence of characters, further raising suspicion.

Assessment:

These findings indicate a possible phishing attempt involving brand impersonation and domain typosquatting. Further analysis of email authentication results and delivery headers is required to confirm the sending infrastructure.
<img width="1917" height="831" alt="Task7-Header-Analysis" src="https://github.com/user-attachments/assets/d5961a94-f929-45a7-abb1-718f1b10e8a2" />



Finding: Suspicious Return-Path Header

Observation:

During my investigation of a suspected Netflix phishing email, I identified a mismatch between the From and Return-Path headers.
The domain etekno.xyz differed from the sender domain gogolecloud.com, and neither domain appeared to be associated with Netflix.

Assessment:

This discrepancy raises suspicion of possible brand impersonation. Although legitimate email services can use different sender and return-path domains, the mismatch warrants further investigation.

The email's SPF, DKIM and DMARC authentication results should be examined to determine whether the message was authenticated and whether the relevant domains were aligned.
<img width="847" height="80" alt="Screenshot 2026-12-29 213455" src="https://github.com/user-attachments/assets/27cf1f96-78a9-4ab9-a618-6c726d4b4eba" />


Finding: Suspicious URL Redirect Chain and Phishing Detection
During my investigation of a suspected Netflix phishing email, I extracted a suspicious shortened URL embedded within the "Update Account" button.

The extracted URL was:

hxxps[://]t[.]co/yuxfZm8KPg?amp=1

I submitted the URL to VirusTotal for further analysis. The results revealed that the URL redirected to another shortened URL:

hxxps[://]bit[.]ly/2TiRpyj

Further investigation showed that both URLs were flagged as phishing by VirusTotal security vendors.

Key Findings
URL Shortening: The email used a t.co shortened URL, concealing the destination from the recipient.
Multiple Redirects: VirusTotal revealed that the initial URL redirected to another shortening service, bit.ly.
Phishing Detection: Both shortened URLs received phishing detections on VirusTotal.
Brand Impersonation: The URLs were embedded within a Netflix-themed email requesting that the recipient update their account information.
Potential Security Risk: The redirect chain could be used to direct recipients to a fraudulent website designed to steal login credentials or payment information.
Assessment
The combination of suspicious URL shortening, multiple redirects, and phishing detections strongly supports the assessment that the email is part of a phishing attempt impersonating Netflix.

Although both URLs were flagged as phishing, the ultimate landing page has not yet been confirmed.

Evidence

Screenshot 1: Extracted shortened URL from the email

<img width="1917" height="867" alt="image" src="https://github.com/user-attachments/assets/2206bc3b-af05-47de-8b63-b0097b1ca06b" />


Screenshot 2: VirusTotal analysis of the first URL

<img width="1917" height="867" alt="Screenshot 2026-12-29 215926" src="https://github.com/user-attachments/assets/699321eb-f5dc-426b-be20-b95abb74bd2f" />


Screenshot 3: VirusTotal analysis of the second URL

<img width="1915" height="877" alt="Screenshot 2026-12-29 220144" src="https://github.com/user-attachments/assets/635a2e2f-2803-4522-98f5-9a0bd5a13800" />




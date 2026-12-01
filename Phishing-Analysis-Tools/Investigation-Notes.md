# Phishing Analysis – Investigation Notes

## 1. Investigation Overview

**Platform:** TryHackMe  
**Room:** Phishing Analysis Tools  
**Role:** Level 1 SOC Analyst  
**Category:** SOC Analyst / Blue Team

### Objective

Investigate suspicious emails reported by users, identify phishing indicators, examine malicious attachments, and collect Indicators of Compromise (IOCs).

---

## 2. Case 1 – Netflix-Themed Phishing Email

### Scenario

Received a suspicious email impersonating Netflix. The email claimed that the recipient's account was on hold due to a billing issue and requested an immediate payment update.

### Email Header Investigation

| Artifact | Finding |
|---|---|
| Displayed brand | Netflix |
| Recipient | redacted@yahoo.com |
| Received-from IP | 10.197.37.234 |
| Return-Path domain | etekno[.]xyz |
| Subject | Your Netflix Account is on Hold |
| Shortened URL | hxxps://t[.]co/yuxfZm8KPg?amp=1 |

### Observations

- The email impersonated a reputable streaming service.
- The message used account suspension and payment urgency to encourage interaction.
- The Return-Path domain did not match the displayed brand.
- A shortened URL was embedded in the payment-update button.
- The sender infrastructure required further investigation.

### Analyst Assessment

The email exhibited multiple phishing characteristics, including brand impersonation, payment-related urgency, suspicious sender infrastructure, and a shortened hyperlink.

**Assessment:** Suspicious phishing email.

---

## 3. Case 2 – Malicious PDF Attachment Analysis

### Scenario

Investigated a suspicious PDF attachment named `Payment-updateid.pdf` using ANY.RUN.

### File Information

| Artifact | Finding |
|---|---|
| Filename | Payment-updateid.pdf |
| Sandbox classification | Suspicious activity |
| MD5 | `4A2775EAE2EBEF41901A3F08D3B857C8` |
| Extracted URL | hxxps://lihi1[.]com/JqdmJ |
| Resolved IP | 35.244.149.249 |

### Sandbox Investigation

The ANY.RUN report provided visibility into:

- Process execution.
- HTTP requests.
- DNS requests.
- Network connections.
- Suspicious URL activity.

### Observations

- The PDF was classified as suspicious activity by ANY.RUN.
- A suspicious URL was identified during process investigation.
- DNS/network analysis showed the associated IP address.
- Sandbox telemetry helped identify potentially malicious behavior.

### Analyst Assessment

The attachment required further investigation due to its suspicious classification and associated URL and network activity.

**Assessment:** Suspicious PDF attachment.

---

## 4. Case 3 – Malicious Excel Attachment Analysis

### Scenario

Investigated a suspicious Excel attachment using ANY.RUN to identify process execution, vulnerability exploitation, and network activity.

### File Information

| Artifact | Finding |
|---|---|
| Filename | CBJ200620039539.xlsx |
| Suspicious process | EQNEDT32.EXE |
| Vulnerability | CVE-2017-11882 |
| Download domain | biz9holdings[.]com |
| Network threat | ET INFO Suspicious GET Request with Possible COVID-19 URI M1 |

### Process Investigation

The sandbox identified the following executable:

`C:\Program Files\Common Files\Microsoft Shared\EQUATION\EQNEDT32.EXE`

The executable was associated with Microsoft Equation Editor.

### Vulnerability Investigation

**CVE-2017-11882**

This vulnerability affects Microsoft Office Equation Editor and is associated with memory corruption.

The sandbox investigation identified activity associated with this vulnerability.

### Network Investigation

The sandbox showed:

- HTTP GET requests.
- Suspicious network activity.
- Communication with the domain `biz9holdings[.]com`.
- A network threat identified by Suricata IDS.

**Detected network threat:**

`ET INFO Suspicious GET Request with Possible COVID-19 URI M1`

### Analyst Assessment

The Excel attachment demonstrated suspicious process and network activity associated with a known Microsoft Office vulnerability.

**Assessment:** Malicious attachment behavior observed in the sandbox.

---

## 5. Tools Used During Investigation

| Tool | Purpose |
|---|---|
| Mozilla Thunderbird | Email source inspection |
| Google Message Header Analyzer | Email header analysis |
| IPinfo | IP intelligence |
| URLScan.io | URL investigation |
| Cisco Talos | Reputation analysis |
| CyberChef | URL extraction |
| VirusTotal | File and URL reputation |
| ANY.RUN | Dynamic malware analysis |
| PhishTool | Phishing investigation |
| Linux sha256sum | SHA256 calculation |

---

## 6. Key Skills Developed

- Email header analysis.
- Email authentication investigation.
- Phishing identification.
- URL and domain investigation.
- File hash analysis.
- Malware sandbox investigation.
- Process tree analysis.
- Network traffic investigation.
- Vulnerability identification.
- IOC collection and documentation.

---

## 7. Conclusion

These investigations provided practical experience in handling suspicious emails from a Level 1 SOC Analyst perspective.

I learned how to inspect email headers, identify suspicious URLs, investigate attachments using malware sandboxes, analyze process activity, and identify network-based indicators.

The exercises strengthened my understanding of phishing investigation methodologies and the importance of collecting reliable evidence before classifying a security event.

**Lab Status:** Investigation exercises documented.

**Platform:** TryHackMe  
**Room:** Phishing Analysis Tools

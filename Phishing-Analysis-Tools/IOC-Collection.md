# IOC Collection & Threat Intelligence Report

## 1. Investigation Overview

**Platform:** TryHackMe  
**Room:** Phishing Analysis Tools  
**Category:** SOC Analyst / Blue Team  
**Investigation Type:** Threat Intelligence & IOC Collection  
**Role:** Level 1 SOC Analyst

## 2. Objective

The objective of this investigation was to extract and document Indicators of Compromise (IOCs) from suspicious phishing emails and malicious attachments.

The collected indicators include file hashes, IP addresses, domains, URLs, suspicious processes, and vulnerability references.

---

## 3. Case 1 – Netflix Phishing PDF

### File Indicators

| IOC Type | Value |
|---|---|
| Filename | Payment-updateid.pdf |
| MD5 | `4A2775EAE2EBEF41901A3F08D3B857C8` |

### Network Indicators

| IOC Type | Value |
|---|---|
| URL | hxxps://lihi1[.]com/JqdmJ |
| IP Address | 35.244.149.249 |

### Investigation Notes

- The attachment was analyzed using ANY.RUN.
- Sandbox classification: Suspicious activity.
- A suspicious URL was identified in the process information.
- DNS/network investigation identified the associated IP address.

---

## 4. Case 2 – Malicious Excel Attachment

### File Indicators

| IOC Type | Value |
|---|---|
| Filename | CBJ200620039539.xlsx |
| MD5 | `F7F4EC2A0ADC9CC33CDBC7D548A6BEF9` |

### Process Indicators

| IOC Type | Value |
|---|---|
| Process | EQNEDT32.EXE |
| Executable Path | C:\Program Files\Common Files\Microsoft Shared\EQUATION\EQNEDT32.EXE |

### Network Indicators

| IOC Type | Value |
|---|---|
| Domain | biz9holdings[.]com |
| Domain | findresults[.]site |
| HTTP Resource | /INVOICE/COVID19.exe |
| Network Detection | ET INFO Suspicious GET Request with Possible COVID-19 URI M1 |

### Vulnerability Indicator

| IOC Type | Value |
|---|---|
| CVE | CVE-2017-11882 |

### Investigation Notes

- The Excel attachment was associated with Trojan activity in the sandbox.
- EQNEDT32.EXE was identified during process investigation.
- The activity was associated with CVE-2017-11882.
- A suspicious HTTP GET request was observed.
- Suricata IDS identified potentially malicious COVID-19-themed network activity.

---

## 5. Consolidated IOC Summary

| Category | Indicator | Case |
|---|---|---|
| File Hash (MD5) | 4A2775EAE2EBEF41901A3F08D3B857C8 | PDF |
| File Hash (MD5) | F7F4EC2A0ADC9CC33CDBC7D548A6BEF9 | Excel |
| IP Address | 35.244.149.249 | PDF |
| URL | hxxps://lihi1[.]com/JqdmJ | PDF |
| Domain | biz9holdings[.]com | Excel |
| Domain | findresults[.]site | Excel |
| Process | EQNEDT32.EXE | Excel |
| Vulnerability | CVE-2017-11882 | Excel |

---

## 6. IOC Classification

| IOC Category | Purpose |
|---|---|
| File Hash | Identify and correlate suspicious files |
| IP Address | Investigate suspicious network infrastructure |
| Domain | Identify potentially suspicious destinations |
| URL | Identify suspicious web resources |
| Process | Investigate potentially malicious execution |
| CVE | Identify the vulnerability associated with observed activity |

---

## 7. Threat Intelligence Workflow

The investigation followed this basic workflow:

1. Collect suspicious email artifacts.
2. Extract file attachments and calculate hashes.
3. Identify embedded URLs and domains.
4. Analyze suspicious files using a malware sandbox.
5. Inspect process execution and network activity.
6. Collect relevant IOCs.
7. Document findings for further investigation and detection.

---

## 8. Important Security Notes

- All suspicious URLs and domains are defanged for safe documentation.
- The indicators represent historical lab observations.
- Sandbox detections should be validated before making production security decisions.
- File hashes and network indicators should be correlated with additional threat intelligence sources.
- IOC matches alone do not establish that a system is compromised.

---

## 9. Conclusion

IOC collection is an important part of phishing investigation and threat intelligence operations.

This exercise provided practical experience extracting file hashes, IP addresses, domains, URLs, process information, and vulnerability references from sandbox investigations.

The collected indicators can support threat hunting, detection engineering, incident investigation, and security monitoring.

**Platform:** TryHackMe  
**Room:** Phishing Analysis Tools  
**Tools:** ANY.RUN, Suricata IDS  
**Status:** IOC documentation completed

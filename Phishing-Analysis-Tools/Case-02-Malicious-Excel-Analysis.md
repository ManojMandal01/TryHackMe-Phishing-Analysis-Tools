# Case Study 02: Malicious Excel Attachment Analysis

## 1. Incident Overview

**Investigation Type:** Malicious Email Attachment Analysis  
**File Type:** Microsoft Excel (.xlsx)  
**Analysis Platform:** ANY.RUN  
**Category:** SOC Analyst / Malware Analysis  
**Environment:** TryHackMe Lab

### Objective

Investigate a suspicious Excel attachment using malware sandbox analysis to identify malicious process execution, exploitation attempts, network activity, and indicators of compromise.

## 2. Malicious File Information

| Attribute | Finding |
|---|---|
| Filename | CBJ200620039539.xlsx |
| File Type | Excel Spreadsheet |
| Operating System | Windows 7 32-bit |
| Sandbox | ANY.RUN |
| Threat Classification | Trojan |
| Associated CVE | CVE-2017-11882 |

## 3. Process Analysis

During sandbox investigation, the Excel attachment triggered suspicious process activity.

**Suspicious Process:**

`EQNEDT32.EXE`

**Full Binary Path:**

`C:\Program Files\Common Files\Microsoft Shared\EQUATION\EQNEDT32.EXE`

### Observations

- The Excel attachment triggered suspicious process execution.
- EQNEDT32.EXE was identified during the investigation.
- The activity was associated with CVE-2017-11882.
- The vulnerability is related to Microsoft Equation Editor.

![ANY.RUN process behavior showing EQNEDT32.EXE and CVE-2017-11882](Screenshots/05-anyrun-process-behavior.png)

## 4. Vulnerability Analysis

**CVE:** CVE-2017-11882

The malicious document attempted to exploit a vulnerability associated with Microsoft Equation Editor.

This vulnerability can allow remote code execution through specially crafted documents.

## 5. Network Analysis

The sandbox revealed suspicious network activity associated with the malicious attachment.

**Domain Identified:**

`biz9holdings.com`

**Observed HTTP Request:**

`/INVOICE/COVID19.exe`

**Network Threat:**

`ET INFO Suspicious GET Request with Possible COVID-19 URI M1`

### Observations

- The malicious process generated suspicious HTTP requests.
- A COVID-19-themed executable download was observed.
- Network threat detection identified potentially malicious traffic.

![ANY.RUN network threat details](Screenshots/07-anyrun-network-threat-details.png)

## 6. Indicators of Compromise (IOCs)

| Indicator | Value |
|---|---|
| Filename | CBJ200620039539.xlsx |
| Suspicious Process | EQNEDT32.EXE |
| CVE | CVE-2017-11882 |
| Domain | biz9holdings.com |
| Requested Resource | /INVOICE/COVID19.exe |
| Network Signature | ET INFO Suspicious GET Request with Possible COVID-19 URI M1 |

## 7. SOC Analyst Assessment

The Excel attachment exhibited suspicious behavior consistent with a malicious document exploiting a known Microsoft Equation Editor vulnerability.

The execution of EQNEDT32.EXE and subsequent suspicious network activity indicate a potential malware delivery chain.

The findings warrant incident escalation and further endpoint and network investigation.

## 8. Recommended Defensive Actions

- Block confirmed malicious infrastructure.
- Search endpoint telemetry for EQNEDT32.EXE activity.
- Identify systems that opened the suspicious attachment.
- Investigate related HTTP requests and DNS activity.
- Patch vulnerable Microsoft Office components.
- Search email gateways for similar attachments.
- Escalate findings to the incident response team.

## 9. Key Learning Outcomes

- Analyzing suspicious Office attachments.
- Understanding process execution chains.
- Recognizing CVE-2017-11882 exploitation attempts.
- Investigating suspicious HTTP requests.
- Identifying malware download infrastructure.
- Extracting IOCs from sandbox reports.
- Documenting findings for SOC incident escalation.

---

**Lab:** TryHackMe – Phishing Analysis Tools  
**Analysis Platform:** ANY.RUN  
**Status:** Investigation documented

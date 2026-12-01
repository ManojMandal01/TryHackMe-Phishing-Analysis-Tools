# TryHackMe – Phishing Analysis Tools

**SOC Analyst | Blue Team | Email Security | Threat Intelligence**

## Overview

This repository contains my hands-on practical work from the **Phishing Analysis Tools** room on TryHackMe.

The project focuses on investigating suspicious emails, analyzing email headers and bodies, identifying phishing indicators, examining malicious attachments, and using threat intelligence and malware sandbox tools.

The objective is to develop practical skills required by a Level 1 Security Operations Center (SOC) Analyst.

## Learning Objectives

- Understand the fundamentals of phishing investigation.
- Analyze suspicious email headers and authentication results.
- Identify suspicious email addresses, domains, and URLs.
- Extract and investigate email artifacts.
- Perform IP and domain reputation checks.
- Calculate file hashes using Linux.
- Understand malware sandbox analysis.
- Investigate suspicious processes and network activity.
- Identify Indicators of Compromise (IOCs).

## Tools & Technologies

| Tool | Purpose |
|---|---|
| Mozilla Thunderbird | Email investigation |
| Google Message Header Analyzer | Email header analysis |
| IPinfo | IP intelligence |
| URLScan.io | URL investigation |
| Cisco Talos | Threat reputation |
| CyberChef | URL extraction |
| VirusTotal | Threat intelligence |
| ANY.RUN | Malware sandbox analysis |
| PhishTool | Phishing investigation |
| Linux | File hash calculation |

## Practical Investigations

### 1. Netflix Phishing Email

Investigated a suspicious email impersonating Netflix.

Key activities:
- Analyzed email headers.
- Identified sender and recipient information.
- Examined the Return-Path field.
- Extracted suspicious shortened URLs.
- Identified potential phishing indicators.

### 2. Malicious PDF Analysis

Investigated a suspicious PDF attachment using ANY.RUN.

Key activities:
- Examined sandbox classification.
- Identified file metadata and MD5 hash.
- Investigated process activity.
- Extracted suspicious URLs.
- Examined DNS and network activity.

### 3. Malicious Excel Attachment Analysis

Investigated a suspicious Excel attachment using ANY.RUN.

Key activities:
- Analyzed process execution.
- Identified suspicious Equation Editor activity.
- Investigated CVE-2017-11882.
- Examined HTTP requests.
- Identified suspicious network activity.

## Key Technical Findings

- Identified phishing indicators in a Netflix-themed email.
- Investigated suspicious sender infrastructure.
- Analyzed malicious PDF and Excel attachments.
- Identified `EQNEDT32.EXE` during sandbox analysis.
- Identified the vulnerability `CVE-2017-11882`.
- Examined suspicious HTTP requests and DNS activity.

## Skills Demonstrated

- Phishing Email Analysis
- Email Header Analysis
- IOC Extraction
- Threat Intelligence
- IP and URL Reputation Analysis
- Malware Sandbox Investigation
- Process Analysis
- Network Traffic Analysis
- Security Incident Documentation

## Repository Structure

```text
TryHackMe-Phishing-Analysis-Tools/
│
├── README.md
│
└── Phishing-Analysis-Tools/
    ├── README.md
    ├── Investigation-Notes.md
    ├── Email-Header-Analysis.md
    ├── Malware-Sandbox-Analysis.md
    ├── Indicators-of-Compromise.md
    └── Screenshots/
```

## Learning Platform

- Platform: TryHackMe
- Room: Phishing Analysis Tools
- Learning Path: SOC Level 1
- Category: SOC Analyst / Blue Team

## Disclaimer

This repository is for educational and cybersecurity portfolio purposes.

All investigations were performed in the controlled TryHackMe lab environment using the provided resources and sandbox reports.

Potentially malicious indicators are documented for defensive analysis. Malicious URLs and domains should be defanged to prevent accidental access.

TryHackMe retains ownership of its platform content and learning materials.

---

**Author:** Cybersecurity Learner  
**Focus:** SOC Analysis | Blue Team | Threat Investigation

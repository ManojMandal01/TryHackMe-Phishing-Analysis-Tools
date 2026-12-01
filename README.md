# TryHackMe – Phishing Analysis Tools

![Category](https://img.shields.io/badge/Category-SOC%20Analyst-blue)
![Focus](https://img.shields.io/badge/Focus-Blue%20Team-green)
![Platform](https://img.shields.io/badge/Platform-TryHackMe-red)
![Status](https://img.shields.io/badge/Status-Documentation%20Published-success)

## Project Overview

This repository contains my practical learning, investigation notes, and case studies from the **Phishing Analysis Tools** room on TryHackMe.

The project focuses on phishing email investigation, email header and body analysis, threat intelligence, malware sandbox investigation, and identifying Indicators of Compromise (IOCs).

My objective is to develop practical SOC Analyst skills through hands-on phishing investigations and structured incident documentation.

## Objectives

- Analyze suspicious email headers and authentication results.
- Identify phishing indicators and social engineering techniques.
- Extract and investigate suspicious URLs.
- Analyze malicious email attachments.
- Perform file hash and reputation checks.
- Investigate malware behavior using sandbox environments.
- Collect and document Indicators of Compromise.
- Prepare structured security investigation reports.

## Tools & Technologies

| Tool | Purpose |
|---|---|
| Thunderbird | Email inspection and header analysis |
| CyberChef | Artifact and URL extraction |
| VirusTotal | File and URL reputation |
| Cisco Talos | Threat intelligence |
| IPinfo | IP address investigation |
| URLScan.io | Website and URL analysis |
| ANY.RUN | Interactive malware sandbox |
| Hybrid Analysis | Malware investigation |
| PhishTool | Phishing email investigation |

## Practical Investigations

### Case Study 01 – Netflix Phishing Investigation

Investigated a phishing email impersonating Netflix.

Key activities:
- Email header investigation.
- Suspicious sender infrastructure identification.
- Shortened URL analysis.
- PDF attachment investigation.
- ANY.RUN sandbox analysis.
- IOC collection.

### Case Study 02 – Malicious Excel Attachment

Investigated a suspicious Excel attachment using ANY.RUN.

Key activities:
- Process execution analysis.
- Identification of EQNEDT32.EXE.
- Investigation of CVE-2017-11882.
- Suspicious network activity analysis.
- Malware download identification.
- IOC documentation.

## Repository Structure

```text
TryHackMe-Phishing-Analysis-Tools/
│
├── README.md
│
└── Phishing-Analysis-Tools/
    ├── README.md
    ├── Email-Header-Analysis.md
    ├── Email-Body-Analysis.md
    ├── IOC-Collection.md
    ├── Investigation-Notes.md
    ├── Malware-Sandbox-Analysis.md
    ├── PhishTool-Analysis.md
    ├── Case-01-Netflix-Phishing.md
    ├── Case-02-Malicious-Excel-Analysis.md
    └── Screenshots/
        ├── 01-phishing-email.png
        ├── 02-email-header-raw.png
        ├── 03-anyrun-analysis-overview.png
        ├── 04-anyrun-network-requests.png
        ├── 05-anyrun-process-behavior.png
        ├── 06-anyrun-http-request-details.png
        ├── 07-anyrun-network-threat-details.png
        └── 08-tryhackme-room-progress.png
```

## Lab Completion Evidence

The following screenshot records the completed TryHackMe room progress.

![TryHackMe Phishing Analysis Tools room progress](Phishing-Analysis-Tools/Screenshots/08-tryhackme-room-progress.png)

## Skills Demonstrated

- Phishing Analysis
- SOC Alert Investigation
- Email Security
- Email Header Analysis
- Threat Intelligence
- Malware Sandbox Analysis
- IOC Extraction
- Network Traffic Investigation
- Incident Documentation

## Learning Platform

**TryHackMe Room:** [Phishing Analysis Tools](https://tryhackme.com/room/phishingtoolset)

**Category:** SOC Analyst / Blue Team

## Disclaimer

This repository is intended for educational and defensive cybersecurity purposes.

All investigations were performed using authorized learning environments and sandbox resources. Suspicious URLs, domains, and indicators are documented for analysis purposes only.

---

**Author:** Manoj Mandal  
**Focus:** Cybersecurity | SOC Analyst | Blue Team

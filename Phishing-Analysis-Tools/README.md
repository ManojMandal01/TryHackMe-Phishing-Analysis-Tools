# Phishing Analysis Tools – SOC Investigation

## Overview

This project documents my practical learning and investigations from the TryHackMe **Phishing Analysis Tools** room.

The project focuses on phishing email investigation, email header and body analysis, threat intelligence, malware sandbox analysis, and IOC identification.

## Learning Objectives

- Understand phishing email investigation methodology.
- Analyze email headers and authentication results.
- Extract suspicious URLs and attachments.
- Perform IP, domain, and file hash reputation checks.
- Investigate suspicious files using malware sandboxes.
- Identify Indicators of Compromise (IOCs).
- Prepare structured SOC investigation reports.

## Documentation

| Document | Description |
|---|---|
| [Email Header Analysis](Email-Header-Analysis.md) | Email headers, sender IP, SPF and Return-Path |
| [Email Body Analysis](Email-Body-Analysis.md) | Suspicious links and attachment investigation |
| [IOC Collection](IOC-Collection.md) | Collecting and documenting threat indicators |
| [Malware Sandbox Analysis](Malware-Sandbox-Analysis.md) | Analyzing suspicious files and behavior |
| [PhishTool Analysis](PhishTool-Analysis.md) | Phishing investigation using PhishTool |
| [Investigation Notes](Investigation-Notes.md) | Practical investigation notes |

## Practical Case Studies

### Case 01 – Netflix Phishing Investigation

Investigated a Netflix-themed phishing email, analyzed its headers, identified suspicious URLs, and reviewed PDF attachment behavior using ANY.RUN.

[Read Case Study 01](Case-01-Netflix-Phishing.md)

### Case 02 – Malicious Excel Attachment

Investigated a suspicious Excel attachment, identified EQNEDT32.EXE process execution, examined CVE-2017-11882 exploitation, and analyzed suspicious network activity.

[Read Case Study 02](Case-02-Malicious-Excel-Analysis.md)

## Tools Used

- Thunderbird
- Google Message Header Analyzer
- CyberChef
- VirusTotal
- Cisco Talos Intelligence
- IPinfo
- URLScan.io
- ANY.RUN
- Hybrid Analysis
- PhishTool

## Skills Demonstrated

- Phishing Analysis
- Email Security
- Email Header Investigation
- URL and Domain Analysis
- Threat Intelligence
- Malware Sandbox Investigation
- IOC Extraction
- SOC Incident Documentation

## Learning Platform

TryHackMe – [Phishing Analysis Tools](https://tryhackme.com/room/phishingtoolset)

**Project Type:** Blue Team / SOC Analyst Practical Lab

**Status:** Documentation and case studies published.

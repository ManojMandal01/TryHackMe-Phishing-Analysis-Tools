# Phishing Analysis Tools – Investigation Report

## 1. Introduction

This directory contains my practical investigation notes from the Phishing Analysis Tools room on TryHackMe.

The lab focuses on identifying phishing emails, extracting email artifacts, investigating malicious attachments, and analyzing suspicious network activity using security tools.

## 2. Investigation Objectives

- Identify suspicious email characteristics.
- Analyze email headers and authentication results.
- Extract sender IPs, domains, and URLs.
- Investigate file hashes and attachment reputation.
- Analyze malicious attachments using ANY.RUN.
- Identify suspicious processes and network connections.
- Extract Indicators of Compromise (IOCs).

## 3. Tools Used

| Tool | Investigation Purpose |
|---|---|
| Thunderbird | Email source analysis |
| Message Header Analyzer | Header investigation |
| IPinfo | IP intelligence |
| URLScan.io | URL analysis |
| Cisco Talos | Reputation checks |
| VirusTotal | Threat intelligence |
| CyberChef | Artifact extraction |
| ANY.RUN | Dynamic malware analysis |
| PhishTool | Phishing investigation |

## 4. Investigation Cases

### Case 1: Netflix-Themed Phishing Email

Investigated an email containing an account-hold notification and a payment-update request.

Focus areas:
- Sender and recipient identification.
- Email routing and authentication.
- Return-Path investigation.
- Suspicious link extraction.

### Case 2: Suspicious PDF Attachment

Investigated a PDF attachment using ANY.RUN.

Focus areas:
- File identification and hash analysis.
- Sandbox classification.
- Process activity.
- URL and DNS investigation.

### Case 3: Suspicious Excel Attachment

Investigated an Excel attachment using ANY.RUN.

Focus areas:
- Process tree investigation.
- Suspicious executable identification.
- CVE-2017-11882 investigation.
- HTTP request analysis.
- Network threat identification.

## 5. Investigation Documentation

Detailed findings are available in:

- `Investigation-Notes.md`
- `Email-Header-Analysis.md`
- `Malware-Sandbox-Analysis.md`
- `Indicators-of-Compromise.md`

## 6. Evidence

Screenshots from the controlled lab environment will be stored in the `Screenshots/` directory.

## 7. Conclusion

This practical exercise helped develop an understanding of phishing investigation workflows, threat intelligence, email artifact extraction, and malware sandbox analysis from a Level 1 SOC Analyst perspective.

**Platform:** TryHackMe  
**Room:** Phishing Analysis Tools  
**Category:** SOC Analyst / Blue Team

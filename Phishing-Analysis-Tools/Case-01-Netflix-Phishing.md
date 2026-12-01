# Case Study 01: Netflix Phishing Investigation

## 1. Incident Overview

**Investigation Type:** Email Phishing Analysis  
**Impersonated Brand:** Netflix  
**Analysis Tools:** Thunderbird, ANY.RUN  
**Category:** SOC Analyst / Blue Team  
**Environment:** TryHackMe AttackBox and ANY.RUN Sandbox

### Objective

Investigate a suspicious email impersonating Netflix and identify malicious indicators through email header analysis, URL investigation, attachment analysis, and sandbox behavior monitoring.

## 2. Email Analysis

### Email Details

| Attribute | Finding |
|---|---|
| Subject | Your Netflix Account is on Hold |
| Sender Display Name | Netflix |
| Recipient | redacted@yahoo.com |
| Sender IP (Received from) | 10.197.37.234 |
| Return-Path Domain | etekno.xyz |
| Impersonated Brand | Netflix |

![Original phishing email](Screenshots/01-phishing-email.png)

### Suspicious Indicators

- The email creates urgency by claiming the account is on hold.
- It requests users to update their payment information.
- The sender infrastructure uses a suspicious Return-Path domain.
- The email contains a shortened URL hiding its actual destination.

![Raw email headers](Screenshots/02-email-header-raw.png)

## 3. URL Investigation

**Shortened URL:**

`hxxps://t[.]co/yuxfZm8KPg?amp=1`

The URL was identified from the UPDATE ACCOUNT NOW button.

The link should be investigated in a controlled environment without directly opening it.

## 4. Attachment Analysis

**Attachment Name:** Payment-updateid.pdf

**MD5 Hash:**

`4a2775eae2ebef41901a3f08d3b857c8`

### ANY.RUN Analysis

![ANY.RUN analysis overview](Screenshots/03-anyrun-analysis-overview.png)

The provided ANY.RUN sandbox analysis classified the activity as:

**Verdict:** Suspicious activity

The PDF attachment contained a suspicious URL.

**Observed URL:**

`hxxps://lihi1[.]com/JqdmJ`

**Resolved IP Address:**

`35.244.149.249`

### Observations

- The PDF was associated with suspicious network activity.
- A URL was observed in the process command line.
- DNS/network activity showed communication involving the destination IP.

![ANY.RUN network requests](Screenshots/04-anyrun-network-requests.png)

![ANY.RUN HTTP request details](Screenshots/06-anyrun-http-request-details.png)

## 5. Indicators of Compromise (IOCs)

| Indicator | Value |
|---|---|
| Suspicious Domain | etekno[.]xyz |
| Shortened URL | t[.]co/yuxfZm8KPg |
| Observed URL | lihi1[.]com/JqdmJ |
| Destination IP | 35.244.149.249 |
| Attachment | Payment-updateid.pdf |
| MD5 | 4a2775eae2ebef41901a3f08d3b857c8 |

## 6. SOC Analyst Assessment

The email exhibits multiple phishing characteristics:

1. Brand impersonation using Netflix branding.
2. Urgent payment-update messaging.
3. Suspicious sender infrastructure.
4. Shortened hyperlink concealing its destination.
5. PDF attachment associated with suspicious network activity.

The sandbox findings provide additional evidence supporting escalation for further security investigation.

## 7. Recommended Defensive Actions

- Block confirmed malicious URLs and domains after validation.
- Search email gateways for similar messages.
- Identify users who received or interacted with the email.
- Check endpoint telemetry for related file execution and network activity.
- Submit attachment hashes to threat intelligence platforms.
- Escalate the incident for containment and remediation.

## 8. Key Learning Outcomes

- Extracting suspicious artifacts from email headers.
- Identifying brand impersonation and social engineering.
- Investigating shortened URLs.
- Calculating and analyzing file hashes.
- Interpreting malware sandbox results.
- Collecting and documenting IOCs.
- Preparing structured SOC investigation reports.

---

**Lab:** TryHackMe – Phishing Analysis Tools  
**Status:** Practical investigation documented

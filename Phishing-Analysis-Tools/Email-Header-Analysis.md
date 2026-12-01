# Email Header Analysis – Netflix Phishing Investigation

## 1. Investigation Overview

**Platform:** TryHackMe  
**Room:** Phishing Analysis Tools  
**Investigation Type:** Email Header Analysis  
**Role:** SOC Analyst – Level 1  
**Case:** Netflix Account on Hold

## 2. Investigation Objective

Analyze a suspicious email impersonating Netflix to identify sender information, email routing details, authentication results, and potential indicators of phishing.

The objective is to determine whether the email is legitimate or potentially malicious by examining its raw email headers.

## 3. Email Header Artifacts

| Artifact | Observed Value |
|---|---|
| Subject | Your Netflix Account is on Hold |
| Recipient | redacted@yahoo.com |
| Return-Path | postmaster@etekno.xyz |
| Received-from IP | 10.197.37.234 |
| X-Originating-IP | 209.85.167.226 |
| Sender domain | gogolecloud.com (as displayed in header) |
| Return-Path domain | etekno.xyz |

## 4. Email Authentication Analysis

The raw email source contains the following authentication indicators:

| Authentication Mechanism | Observed Result |
|---|---|
| SPF | None |
| DKIM | Unknown |
| DMARC | Unknown |

**Observations:**

- SPF authentication was reported as `none` in the displayed Authentication-Results header.
- DKIM authentication was reported as `unknown`.
- DMARC authentication was reported as `unknown`.
- The displayed sender domain and Return-Path domain do not match.

These results warrant further investigation and do not independently prove that the email is malicious.

## 5. Email Routing Analysis

The email headers contain multiple Received fields that help reconstruct the message's routing path.

Important observations:

- The message passed through the IP address `10.197.37.234`.
- The X-Originating-IP field contains `209.85.167.226`.
- The Return-Path references `etekno.xyz`.

Email routing information can help analysts identify suspicious infrastructure and investigate the origin of reported messages.

## 6. Suspicious Indicators

The following indicators were identified:

1. **Brand impersonation:** The email uses Netflix branding to appear legitimate.
2. **Suspicious Return-Path:** The Return-Path domain is `etekno.xyz`.
3. **Domain mismatch:** The displayed sender domain and Return-Path domain differ.
4. **Authentication concerns:** SPF, DKIM and DMARC results do not establish successful authentication.
5. **Social engineering:** The email creates urgency by claiming that the account is on hold.

## 7. Analyst Findings

The email contains several characteristics commonly associated with phishing campaigns.

The mismatch between sender-related domains, unusual Return-Path information, authentication results, and urgent payment-related messaging justify classifying the email as suspicious and conducting further investigation.

**Analyst Assessment:** Suspicious – Potential Phishing Email.

## 8. Tools Used

- Mozilla Thunderbird – Raw email source inspection.
- Google Message Header Analyzer – Header analysis.
- Manual inspection – Received fields and authentication results.

## 9. Key Learning Outcomes

- Understanding email header structure.
- Identifying sender and recipient information.
- Analyzing Received fields.
- Understanding SPF, DKIM and DMARC.
- Identifying suspicious Return-Path domains.
- Recognizing email spoofing and brand impersonation indicators.

## 10. Conclusion

Email header analysis is an important part of phishing investigation in a SOC environment.

This exercise demonstrated how to extract useful artifacts from raw email headers and identify suspicious sender infrastructure before proceeding with URL and attachment analysis.

**Lab:** TryHackMe – Phishing Analysis Tools  
**Investigation Status:** Documented


# PhishTool Analysis

## 1. Introduction

PhishTool is a phishing investigation platform that helps SOC analysts analyze suspicious emails, identify malicious indicators, and document investigation findings.

It combines email analysis, threat intelligence, OSINT, and VirusTotal integration.

## 2. Email Artifact Identification

During the investigation, the following artifacts can be extracted:

- Sender email address
- Recipient email address
- Subject line
- Sender IP address
- Reply-To address
- Email authentication results
- Embedded URLs
- Email attachments

## 3. Email Authentication Analysis

PhishTool provides authentication information that helps analysts evaluate email legitimacy.

Important authentication mechanisms:

- SPF (Sender Policy Framework)
- DKIM (DomainKeys Identified Mail)
- DMARC (Domain-based Message Authentication, Reporting and Conformance)

These checks help identify sender spoofing and authentication failures.

## 4. URL and Attachment Analysis

PhishTool allows analysts to investigate:

- Embedded URLs
- Suspicious hyperlinks
- Attachment information
- File hashes
- External threat intelligence results

VirusTotal integration provides additional reputation information for identified indicators.

## 5. Investigation Workflow

1. Upload the suspicious email (.eml).
2. Review the rendered email and raw message source.
3. Examine authentication results.
4. Investigate the transmission path.
5. Extract suspicious URLs.
6. Analyze attachment information.
7. Review VirusTotal intelligence.
8. Identify malicious indicators.
9. Add investigation notes.
10. Classify the email and resolve the case.

## 6. SOC Analyst Responsibilities

A Level 1 SOC analyst should:

- Identify suspicious email characteristics.
- Extract and validate IOCs.
- Determine whether an email is malicious, suspicious, or legitimate.
- Escalate confirmed threats when necessary.
- Maintain accurate investigation records.

## 7. Key Takeaways

PhishTool centralizes phishing investigation activities and reduces manual analysis effort.

It helps SOC analysts improve investigation efficiency, identify malicious indicators, and maintain structured incident documentation.

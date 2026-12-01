# Email Body Analysis

## 1. Overview

Email body analysis is an important part of phishing investigation. Attackers commonly use malicious hyperlinks, fake login pages, and infected attachments to compromise users.

During this investigation, I learned how to identify suspicious URLs, extract hidden hyperlinks, and safely examine email attachments.

## 2. URL Extraction

Important activities:
- Identify hyperlinks embedded in email content.
- Inspect the actual destination of buttons and hyperlinks.
- Identify shortened URLs.
- Detect suspicious or misleading domains.
- Avoid directly visiting suspicious links.

### Tools Used

- [CyberChef](https://gchq.github.io/CyberChef/)
- [URL Extractor](https://www.convertcsv.com/url-extractor.htm)
- [URLScan.io](https://urlscan.io/)

## 3. Attachment Analysis

Email attachments can contain malicious scripts, documents, or executable payloads.

Before analyzing an attachment, download it only within a controlled lab environment.

### SHA256 Hash Calculation

Linux command:

```bash
sha256sum filename.pdf
```

Example:

```bash
sha256sum shady_attachment.pdf
```

The generated hash can be used for reputation checks and threat intelligence investigation.

## 4. File Reputation Analysis

Tools used to investigate suspicious attachments:

- VirusTotal
- Cisco Talos Intelligence
- ANY.RUN
- Hybrid Analysis

These tools help identify malicious files, known threats, and suspicious indicators.

## 5. Security Observations

During email body analysis, I learned:

1. Visible hyperlink text may differ from its actual destination.
2. Shortened URLs can hide suspicious destinations.
3. Attachments should never be executed on a normal workstation.
4. File hashes help identify previously reported malicious files.
5. Reputation checks provide additional context during phishing investigations.

## 6. Key Takeaways

Email body analysis helps SOC analysts identify phishing attempts by examining URLs, attachments, and suspicious content.

Combining email body analysis with header analysis, threat intelligence, and sandbox investigation improves phishing detection and incident response.

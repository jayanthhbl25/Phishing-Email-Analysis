# Phishing Email Analysis

## Project Overview

This project focuses on analyzing a suspicious email to identify potential phishing characteristics. The investigation involves examining email headers, reviewing the sender's information, identifying suspicious links, and checking the URL using VirusTotal.

The objective is to understand common phishing techniques and learn how to recognize potentially malicious email communications.

## Objectives

- Identify suspicious sender information.
- Examine email headers and authentication results.
- Identify suspicious URLs and email content.
- Understand social engineering techniques used in phishing emails.
- Analyze URL reputation using VirusTotal.
- Document findings and observations.

## Tools Used

- **Email File (.eml):** For examining the original email.
- **Notepad:** For reviewing email content and documenting findings.
- **VirusTotal:** For checking the reputation of the suspicious URL.
- **GitHub:** For documenting and maintaining the project.

## Investigation Process

### 1. Email Header Analysis
Examined the sender address, recipient, subject, date, Return-Path, sending IP address, and email authentication results.

### 2. Identification of Suspicious Indicators
Reviewed the email content for urgency, reward-point expiration claims, unusual sender information, and suspicious links.

### 3. URL Analysis
Extracted the suspicious URL from the email and checked it using VirusTotal without directly visiting the website.

### 4. Documentation
Recorded the investigation details, authentication results, suspicious indicators, and URL analysis findings.

## Key Findings

- The email claimed to represent Banco Bradesco Livelo.
- The Return-Path differed from the displayed sender address.
- The email used urgency to encourage immediate redemption of reward points.
- The email contained an unverified external URL.
- No DKIM signature was found.
- SPF and DMARC checks returned temporary errors.
- Composite email authentication failed.
- VirusTotal reported **0 out of 93 security vendors** flagging the URL as malicious at the time of analysis.

**Note:** A VirusTotal result of 0/93 does not guarantee that a URL is safe. The email was treated as suspicious based on its combined indicators.

## Project Structure

```text
Phishing-Email-Analysis/
│
├── sample-1.eml
├── Investigation_Notes.txt
├── Screenshots/
│   └── VirusTotal-Result.png
└── README.md
```

## Conclusion

This investigation provided practical experience in examining suspicious email communications, understanding email authentication, identifying phishing indicators, and checking URL reputation using VirusTotal.

The findings demonstrate the importance of verifying sender information, carefully examining email links, and avoiding urgent or unexpected requests without independent verification.

## Disclaimer

This project is intended for educational and cybersecurity awareness purposes. The suspicious URL was analyzed using VirusTotal and was not intentionally opened in

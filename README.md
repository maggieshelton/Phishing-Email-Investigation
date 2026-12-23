
# Phishing Email Investigation

## Overview

I received a suspicious email claiming that my cloud storage
account had been blocked and that my personal photos and
videos would be deleted unless I updated my payment information.

I decided to investigate the email to determine where it came
from, what the embedded URL was doing, and what the potential
objective behind the email was.

## Tools Used

- Gmail Show Original
- VirusTotal
- CyberChef
- nslookup
- ICANN Lookup
- urlscan.io

## Investigation Process

1. Initial email and social engineering analysis
2. Email header and authentication analysis
3. IP reputation and DNS investigation
4. Domain registration research
5. Base64 decoding and HTML analysis
6. URL sandboxing and redirect analysis

## Key Findings

- SPF passed, but DMARC failed due to a lack of sender
  domain alignment.
- DNS research revealed an interesting discrepancy between
  historical and current domain registration records.
- The email contained unrelated text padding, potentially
  intended to evade spam filters.
- The embedded URL redirected through multiple domains.
- Historical sandbox reports showed different landing pages
  originating from the same Google Cloud Storage resource.
- The observed behavior suggests deceptive affiliate
  marketing and traffic generation.

My initial theory was that the email was designed to steal
payment information or credentials. However, the evidence
I collected increasingly pointed toward deceptive traffic
generation instead.

Credential theft and malware delivery were not confirmed.

## Full Investigation

[View the full investigation report](./Phishing_Email_Investigation.pdf)

## Skills Demonstrated

- Phishing analysis
- Email authentication (SPF, DKIM, DMARC)
- Open-source intelligence (OSINT)
- Threat intelligence research
- DNS and domain analysis
- Static HTML analysis
- Web sandbox analysis
- Security investigation and documentation

## Disclaimer

This investigation was conducted for educational and defensive
cybersecurity purposes. Suspicious URLs have been defanged
and personal information has been redacted.

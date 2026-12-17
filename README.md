# OWASP Juice Shop – Web Application VAPT

A hands-on Web Application Vulnerability Assessment and Penetration Testing (VAPT) project conducted against a local OWASP Juice Shop lab.

## Project Overview

This project documents practical web application security testing, vulnerability analysis, evidence collection, impact assessment, and remediation recommendations.

**Target:** OWASP Juice Shop  
**Environment:** Local testing lab  
**Tools:** Kali Linux, Burp Suite Community Edition, Firefox, Docker

## Security Findings

| ID | Finding | Severity |
|---|---|---|
| 01 | Basket IDOR / Broken Object Level Authorization (BOLA) | High (Provisional) |
| 02 | JWT Remains Valid After Logout | Medium (Provisional) |
| 03 | JWT Missing Expiration Claim | Medium (Provisional) |

Severity ratings are provisional and may change after further validation.

## Methodology

1. Application reconnaissance
2. Authentication and session testing
3. Access control testing
4. HTTP request and response analysis
5. JWT security analysis
6. Evidence collection
7. Vulnerability documentation
8. Remediation recommendations

## Tools Used

- Kali Linux
- Burp Suite Community Edition
- Firefox
- Docker
- Git and GitHub

## Repository Structure

```text
juice-shop-vapt/
├── findings/
│   ├── 01-basket-idor.md
│   ├── 02-jwt-logout-session.md
│   ├── 03-jwt-expiration-observation.md
│   └── evidence screenshots
└── README.md
```

## Disclaimer

All testing was performed against a locally hosted OWASP Juice Shop instance for educational and portfolio purposes.

No unauthorized systems were targeted.

## Project Status

Ongoing – Additional security tests, findings, and remediation analysis will be documented as the project progresses.

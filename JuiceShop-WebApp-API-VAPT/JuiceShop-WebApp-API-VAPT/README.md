# Web Application & API Penetration Testing — OWASP Juice Shop

![Scope](https://img.shields.io/badge/scope-authorized%20lab%20only-blue)
![Target](https://img.shields.io/badge/target-OWASP%20Juice%20Shop-red)
![Findings](https://img.shields.io/badge/findings-1%20Critical%20·%201%20High%20·%201%20Medium-orange)
![Tools](https://img.shields.io/badge/tools-Burp%20Suite%20·%20Kali-informational)
![Standard](https://img.shields.io/badge/aligned-OWASP%20Top%2010%20%2F%20WSTG-informational)

A manual Web Application and API penetration test of **OWASP Juice Shop**, performed in an isolated Kali lab using **Burp Suite (Proxy & Repeater)**. Structured as a real client engagement: application mapping, manual testing of OWASP Top 10 risks, reproducible proof-of-concept evidence, CVSS scoring, OWASP/CWE mapping, and developer-focused remediation.

> ⚠️ **Authorized testing only.** All testing targets a self-hosted Juice Shop instance (Podman) on an isolated machine.

---

## Project summary

> Conduct application mapping and manual security testing of OWASP Juice Shop, focusing on OWASP Top 10 risks such as injection, broken access control, authentication weaknesses, security misconfiguration and vulnerable API endpoints. Use Burp Suite Proxy and Repeater to inspect HTTP requests/responses, test input handling and access-control boundaries, reproduce findings, capture proof-of-concept evidence, and document business impact with developer-focused remediation guidance.

---

## Findings

| # | Finding | Category | Severity | CVSS | Evidence |
|---|---------|----------|----------|------|----------|
| F-01 | SQL injection — authentication bypass (admin login) | A03 Injection · CWE-89 | **Critical** | 9.8 | [proof](./evidence) |
| F-03 | Broken access control / IDOR — another user's basket | A01 / API01 · CWE-639 | **High** | 6.5 | [proof](./evidence) |
| F-02 | DOM-based XSS in product search | A03 Injection · CWE-79 | **Medium** | 6.1 | [proof](./evidence) |

Full write-up with steps, impact, and remediation: **[`report/VAPT_Report.md`](./report/VAPT_Report.md)**.

---

## Lab architecture

```
Kali Linux (Burp Suite · Firefox)  ──HTTP via proxy 127.0.0.1:8080──►  OWASP Juice Shop
                                                                        (Podman, localhost:3000)
                         Isolated host — no external exposure
```

---

## Repository structure

```
JuiceShop-WebApp-API-VAPT/
├── README.md
├── report/
│   ├── VAPT_Report.md            ← full report: findings, CVSS, OWASP/CWE, remediation
│   └── finding-template.md       ← reusable finding block
├── methodology/
│   ├── methodology.md            ← engagement workflow + commands
│   └── testing-playbook.md       ← per-category test procedures for Juice Shop
├── evidence/
│   ├── 01-target-juice-shop.png
│   ├── 02-burp-endpoint-mapping.png
│   ├── F-01-sqli-login-payload.png
│   ├── F-01-sqli-login-success.png
│   ├── F-02-xss-alert-fired.png
│   ├── F-02-xss-search-request.png
│   └── F-03-idor-basket-repeater.png
├── scans/
├── FINDINGS-TRACKER.md
├── .gitignore
└── LICENSE
```

---

## Confirmed findings — at a glance

**F-01 · SQL injection (Critical).** `' OR 1=1--` in the login email field bypasses authentication and logs in as administrator. → parameterized queries.

**F-03 · IDOR (High).** `GET /rest/basket/2` returns another user's basket; the endpoint authorizes by ID without an ownership check. → server-side object-level authorization.

**F-02 · DOM XSS (Medium).** `<iframe src="javascript:alert('xss')">` in product search executes script in the browser. → context-aware output encoding + CSP.

---

## Standards

OWASP WSTG · OWASP Top 10 (2021) · OWASP API Security Top 10 (2023) · CWE · CVSS 3.1.

## Author

**Lakshay Kumar** · Cyber Security student · web application & API penetration testing portfolio project.

*Educational, authorized testing only.*

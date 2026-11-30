# Findings & Progress Tracker

Last updated: 2026-11-28. **3 findings confirmed with evidence.**

## Setup
- [x] Podman installed · Juice Shop deployed (`localhost:3000`)
- [x] Firefox → Burp proxy configured
- [x] Burp confirmed capturing traffic
- [x] Reconnaissance + endpoint mapping

## Test cases
- [x] TC-01 SQL injection — **CONFIRMED (F-01, Critical)**
- [x] TC-02 Cross-site scripting (XSS) — **CONFIRMED (F-02, Medium)**
- [x] TC-03 Broken access control / IDOR — **CONFIRMED (F-03, High)**
- [ ] TC-04 Authentication & session (baseline reviewed)
- [ ] TC-05 API authorization & mass assignment
- [ ] TC-06 Broken function-level authorization
- [ ] TC-07 HTTP methods & input validation
- [ ] TC-08 Security misconfiguration (headers observed)
- [ ] TC-09 Sensitive data exposure
- [ ] TC-10 Rate limiting

## Finalization
- [x] CVSS 3.1 scoring + OWASP/CWE mapping
- [x] Remediation per finding
- [x] Evidence organized in /evidence
- [x] Executive summary
- [x] Demo video recorded
- [ ] Publish GitHub repository

## Confirmed findings index
| ID | Finding | Severity | CVSS |
|----|---------|----------|------|
| F-01 | SQLi authentication bypass (admin login) | Critical | 9.8 |
| F-03 | IDOR — another user's basket | High | 6.5 |
| F-02 | DOM-based XSS in product search | Medium | 6.1 |

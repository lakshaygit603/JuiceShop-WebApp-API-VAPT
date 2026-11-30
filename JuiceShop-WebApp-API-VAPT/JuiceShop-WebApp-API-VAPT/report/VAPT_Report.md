# Web Application & API VAPT Report — OWASP Juice Shop

| | |
|---|---|
| **Target** | OWASP Juice Shop (self-hosted, `http://localhost:3000`) |
| **Assessment type** | Grey-box manual web application & API penetration test |
| **Tester** | Lakshay Kumar |
| **Environment** | Podman container on an isolated Kali host |
| **Tools** | Burp Suite (Proxy, Repeater), Firefox, Nmap |
| **Standards** | OWASP WSTG · OWASP Top 10 (2021) · OWASP API Security Top 10 (2023) · CWE · CVSS 3.1 |
| **Date** | 2026-11-28 |

> Authorized testing against a self-owned instance only.

---

## 1. Executive summary

OWASP Juice Shop was assessed from an authenticated and unauthenticated perspective using manual testing with Burp Suite. Application mapping was performed first, followed by targeted testing of the OWASP Top 10 risk areas.

Three vulnerabilities were confirmed with reproducible proof-of-concept evidence: a **Critical** SQL injection that bypasses authentication and grants administrator access, a **High** broken-access-control (IDOR) flaw allowing one user to read another user's shopping basket, and a **Medium** DOM-based cross-site scripting issue in the product search. Together these show weaknesses in input handling and server-side authorization.

**Findings by severity:** Critical 1 · High 1 · Medium 1

| ID | Finding | Category | Severity | CVSS |
|----|---------|----------|----------|------|
| F-01 | SQL injection — authentication bypass (admin login) | A03 Injection | **Critical** | 9.8 |
| F-02 | DOM-based XSS in product search | A03 Injection | **Medium** | 6.1 |
| F-03 | Broken access control / IDOR — basket of another user | A01 / API01 | **High** | 6.5 |

---

## 2. Scope & methodology

- **In scope:** the Juice Shop application and its REST/API endpoints.
- **Out of scope:** host OS, container runtime, other systems, denial-of-service.
- **Approach:** manual testing aligned to OWASP WSTG. Traffic was proxied through Burp Suite; requests were inspected and replayed in Repeater to confirm and reproduce each finding.

**Application mapping.** The application was browsed with Burp recording to build an endpoint inventory of the REST/API surface (`/rest/*`, `/api/*`), including `/rest/user/login`, `/rest/products/search`, `/rest/basket/{id}`, and `/rest/admin/application-configuration`.
*Evidence:* `evidence/01-target-juice-shop.png`, `evidence/02-burp-endpoint-mapping.png`.

---

## 3. Detailed findings

### F-01 — SQL injection: authentication bypass (administrator login)
**Severity: Critical** · CVSS 3.1 = 9.8 (`AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H`) · **CWE-89** · OWASP A03:2021 Injection

**Description.** The login form (`POST /rest/user/login`) is vulnerable to SQL injection in the email field. Supplying a tautology-based payload bypasses authentication and logs the attacker in as the first user in the database — the administrator — without a valid password.

**Steps to reproduce.**
1. Browse to the Login page.
2. In the **Email** field enter: `' OR 1=1--`  and in **Password** enter any value.
3. Submit. The application authenticates the session as the administrator account.

**Evidence.**
- `evidence/F-01-sqli-login-payload.png` — payload `' OR 1=1--` in the login form.
- `evidence/F-01-sqli-login-success.png` — successful admin authentication (the "Login Admin" challenge is marked solved).

**Impact.** Complete authentication bypass and full administrative account takeover with no credentials. An attacker gains access to all administrator functionality and data.

**Remediation.**
- Use parameterized queries / prepared statements for all database access; never concatenate user input into SQL.
- Apply an ORM with safe query building and validate/allow-list input.
- Enforce least privilege on the database account used by the application.

---

### F-03 — Broken access control / IDOR: access another user's basket
**Severity: High** · CVSS 3.1 = 6.5 (`AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:N/A:N`) · **CWE-639** · OWASP A01:2021 / API01:2023

**Description.** The basket endpoint (`GET /rest/basket/{id}`) authorizes by object ID without verifying that the basket belongs to the authenticated user. By changing the basket ID in the request, the tester retrieved a basket belonging to a different user (UserId 2), demonstrating a horizontal access-control violation (IDOR).

**Steps to reproduce.**
1. Authenticate and capture a `GET /rest/basket/{id}` request in Burp.
2. Send it to Repeater and change the ID to another value (e.g. `2`).
3. The server returns `200 OK` with the other user's basket contents (UserId 2).

**Evidence.**
- `evidence/F-03-idor-basket-repeater.png` — Repeater request `GET /rest/basket/2` and the `200 OK` response showing `UserId: 2` and that user's products.

**Impact.** Any authenticated user can read other users' baskets by enumerating IDs, exposing other customers' data. The same missing-authorization pattern often extends to modifying others' data.

**Remediation.**
- Enforce server-side authorization on every object access: confirm the requested resource belongs to the authenticated user (ownership check).
- Use non-sequential, unpredictable identifiers as defense in depth (not a substitute for authorization).
- Add access-control tests to CI for object-level authorization (BOLA/IDOR).

---

### F-02 — DOM-based cross-site scripting (XSS) in product search
**Severity: Medium** · CVSS 3.1 = 6.1 (`AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:N`) · **CWE-79** · OWASP A03:2021 Injection

**Description.** The product search reflects the search term into the DOM without proper sanitization/encoding, allowing a crafted `iframe`/`javascript:` payload to execute script in the victim's browser (DOM-based XSS).

**Steps to reproduce.**
1. In the search bar submit: `<iframe src="javascript:alert('xss')">`
2. The injected script executes and an `xss` alert dialog appears.

**Evidence.**
- `evidence/F-02-xss-alert-fired.png` — the `xss` alert executing in the browser.
- `evidence/F-02-xss-search-request.png` — the corresponding `/rest/products/search?q=` request in Burp.

**Impact.** An attacker can run arbitrary JavaScript in a victim's session via a crafted link — session/token theft, UI redressing, or actions on behalf of the user.

**Remediation.**
- Context-aware output encoding when rendering user input into the DOM.
- Avoid sinks that execute markup/JS from input; use safe framework bindings (Angular sanitization) rather than bypassing them.
- Add a strong Content-Security-Policy to reduce XSS impact.

---

## 4. OWASP / CWE coverage

| Area tested | OWASP | CWE | Result |
|-------------|-------|-----|--------|
| Injection — SQLi | A03 | CWE-89 | **Confirmed (F-01)** |
| Injection — XSS | A03 | CWE-79 | **Confirmed (F-02)** |
| Broken access control / IDOR | A01 / API01 | CWE-639 | **Confirmed (F-03)** |
| Authentication & session | A07 | CWE-287 | Tested — baseline reviewed |
| Security misconfiguration | A05 | CWE-16 | Partially reviewed (headers observed) |

---

## 5. Risk overview

| Severity | Count | Findings |
|----------|-------|----------|
| Critical | 1 | F-01 |
| High | 1 | F-03 |
| Medium | 1 | F-02 |

**Overall application risk: Critical**, driven by the unauthenticated SQL-injection authentication bypass (F-01). Priority order for remediation: F-01 → F-03 → F-02.

---

## 6. Conclusion

The confirmed findings point to two systemic root causes: **unsafe handling of user input** (SQLi, XSS) and **missing server-side authorization** (IDOR). Addressing these at the framework level — parameterized queries, output encoding, and object-level authorization checks — would remediate all three findings and harden the application against the wider class of each issue.

---

*Prepared by Lakshay Kumar. Authorized lab testing only. All findings reproduced with the evidence in [`/evidence`](../evidence).*

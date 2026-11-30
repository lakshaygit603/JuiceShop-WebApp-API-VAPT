# Testing Playbook — OWASP Juice Shop

Concrete, manual test procedures for your **own authorized** Juice Shop instance. Each test case lists the objective, where to look, how to test, and what evidence to capture. Confirm each one by hand before writing it up — do **not** assume a result.

> These are test procedures, not confirmed findings. Record a finding only after you reproduce it and capture evidence.

Mapping legend: **A0x** = OWASP Top 10 (2021) · **API0x** = OWASP API Security Top 10 (2023) · **CWE** = weakness ID.

---

## TC-01 — SQL Injection: login bypass  ·  A03 · CWE-89
- **Where:** `POST /rest/user/login` (email + password fields).
- **How:** In Burp Repeater, set the email to a classic injection payload (e.g. an `' OR 1=1--` style string) and observe whether authentication is bypassed or an admin session is returned.
- **Capture:** the request/response showing bypass + the resulting authenticated session (JWT).
- **Also test:** product search (`/rest/products/search?q=`) for error-based or UNION-based injection.

## TC-02 — Cross-Site Scripting (XSS)  ·  A03 · CWE-79
- **Where:** product search field; any input reflected into the DOM; API fields rendered back in the UI.
- **How:** Submit a script/`<iframe>`-based payload into the search term and observe whether it executes in the browser (DOM-based XSS). Test stored XSS in profile/feedback fields that render to other users.
- **Capture:** the payload, the request, and a screenshot of the executed script (e.g. alert/iframe).

## TC-03 — Broken Access Control / IDOR  ·  A01 · API01 · CWE-639
- **Where:** basket access (`/rest/basket/{id}`), user data (`/api/Users`), orders/feedback.
- **How:** Authenticate as user A, then change the object ID in the request to user B's resource. Observe whether you can read/modify data that isn't yours.
- **Capture:** two requests (your ID vs. another ID) and the responses proving unauthorized access.

## TC-04 — Authentication & session security  ·  A07 · CWE-287 / CWE-384
- **Where:** login, JWT handling, password reset / security questions, OAuth flow.
- **How:** Inspect the JWT (algorithm, signature, expiry). Test weak/forgotten-password flows and security-question answers. Check for account lockout / rate limiting on login.
- **Capture:** decoded JWT (header/payload), the reset-flow requests, any weakness in token validation.

## TC-05 — API authorization & mass assignment  ·  API01 · API03 · CWE-915
- **Where:** user registration and profile update endpoints (`/api/Users`), role fields.
- **How:** Add unexpected fields to a JSON body (e.g. a role/`isAdmin`-style attribute) and check whether the server accepts them (mass assignment / excessive data binding). Test whether non-admin tokens can hit admin endpoints.
- **Capture:** the modified request body + response showing the privilege or field was accepted.

## TC-06 — Broken function-level authorization  ·  API05 · CWE-285
- **Where:** admin-only endpoints and the admin UI section.
- **How:** Enumerate admin endpoints from the site map; replay them with a normal user's token and with no token. Observe whether access is enforced server-side.
- **Capture:** request with low-privilege token + successful admin response.

## TC-07 — HTTP methods & input validation  ·  A05 · CWE-20
- **Where:** API endpoints supporting `GET/POST/PUT/DELETE/PATCH`.
- **How:** For each endpoint, test unexpected methods and malformed/oversized/type-mismatched input. Observe error handling and whether validation is server-side.
- **Capture:** the method/input and the server's response (accepted / error / stack trace).

## TC-08 — Security misconfiguration & info disclosure  ·  A05 · API08 · CWE-16 / CWE-200
- **Where:** response headers, error pages, `/ftp`, `/api-docs`, verbose errors.
- **How:** Check for missing security headers (CSP, HSTS, X-Content-Type-Options). Trigger errors and look for stack traces / framework versions. Test the `/ftp` path for exposed/confidential files and path traversal.
- **Capture:** header listing, any exposed file, and verbose error output.

## TC-09 — Sensitive data exposure  ·  A02 · CWE-311
- **Where:** exposed files (`/ftp`), API responses that over-return data, tokens in URLs/logs.
- **How:** Review API responses for excessive data returned to the client (e.g. password hashes, other users' fields). Attempt to retrieve confidential documents.
- **Capture:** the response showing data that should not be exposed.

## TC-10 — Rate limiting & anti-automation  ·  API04 · CWE-770
- **Where:** login, password reset, coupon/voucher logic.
- **How:** Use Burp Intruder (authorized, low volume) to check whether repeated requests are throttled. **Do not run high-volume/DoS traffic.**
- **Capture:** evidence that N rapid requests were all accepted without throttling.

---

## Severity & scoring (apply per confirmed finding)

Assign a **CVSS 3.1** vector and derive the score, e.g.:
- Login SQLi (unauth, full account takeover) → typically **Critical** (`AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H`).
- IDOR reading another user's basket → typically **High** depending on data sensitivity.
- Missing security header → typically **Low/Medium**.

Justify each vector in one sentence. Severity must match the **evidence**, not the category's reputation.

## OWASP / CWE mapping table (fill per finding)

| Finding | OWASP Top 10 | OWASP API Top 10 | CWE | CVSS | Severity |
|---------|--------------|------------------|-----|------|----------|
| *(populate as confirmed)* | | | | | |

# Methodology & Engagement Workflow

This engagement is aligned with the **OWASP Web Security Testing Guide (WSTG)** and a standard penetration-testing lifecycle. The emphasis is **manual, reproducible testing** — scanners are used only to surface candidates, never as the finding itself.

> Authorized testing against a self-hosted Juice Shop instance only.

---

## 0. Environment setup (do this first)

```bash
# Deploy Juice Shop in Podman
podman pull docker.io/bkimminich/juice-shop
podman run -d --name juice-shop -p 3000:3000 bkimminich/juice-shop
# Confirm it is up:
curl -s http://localhost:3000/rest/admin/application-version
```

**Proxy setup (critical — verify before testing):**
1. Firefox → Settings → Network → Manual proxy → `127.0.0.1:8080` (HTTP + HTTPS).
2. Burp Suite → Proxy → Intercept on. Install Burp's CA cert in Firefox (`http://burp`).
3. Browse to `http://localhost:3000` and confirm requests appear in **Burp → Proxy → HTTP history**.
4. If nothing appears, re-check the proxy and cert before continuing — this is the most common blocker.

**Tooling checklist:** Burp Suite (Community is fine) · OWASP ZAP · Nmap · Postman or curl · Firefox.

---

## 1. Professional workflow (applied to every finding)

1. **Reconnaissance** — fingerprint the stack, enumerate pages and API endpoints.
2. **Mapping** — build a full request/endpoint inventory in Burp (Target → Site map).
3. **Manual testing** — work the playbook category by category.
4. **Validation** — reproduce each candidate finding at least twice; capture request + response.
5. **Impact analysis** — describe a realistic attack scenario and business impact.
6. **Standards mapping** — OWASP Top 10 (2021), OWASP API Security Top 10 (2023), CWE.
7. **Scoring** — assign a CVSS 3.1 vector and justify it.
8. **Remediation** — specific, developer-actionable fix.
9. **Documentation** — add the finding to the report with evidence references.

---

## 2. Four-day execution plan

| Day | Focus | Deliverable |
|-----|-------|-------------|
| **Day 1** | Lab setup, app mapping, tech fingerprinting, API discovery | Reconnaissance report + endpoint inventory |
| **Day 2** | SQLi, XSS, authentication & access-control testing | Vulnerability evidence (web) |
| **Day 3** | API testing: authorization, mass assignment, session, business logic | API security assessment |
| **Day 4** | Validate findings, CVSS scoring, remediation, final report + GitHub + demo | Complete VAPT portfolio |

---

## 3. Reconnaissance commands

```bash
# Service / port confirmation (local target)
nmap -sV -p3000 localhost

# Technology fingerprinting
whatweb http://localhost:3000

# Version + obvious endpoints
curl -s http://localhost:3000/rest/admin/application-version
curl -s http://localhost:3000/ftp/            # directory listing?
curl -s http://localhost:3000/api-docs/       # Swagger/OpenAPI?

# Endpoint discovery (note: Juice Shop is a SPA — most routes are /api/ and /rest/)
# Use Burp's Site map + the app's own XHR calls rather than brute-forcing.
```

**API discovery tip:** browse the whole app with Burp recording. Every `/api/*` and `/rest/*` call the SPA makes becomes your API inventory. Export the site map as your endpoint list.

---

## 4. Evidence discipline

- Every finding needs: **a captured request/response** (Burp) + **a screenshot** + **repro steps**.
- Store evidence in [`/evidence`](../evidence) using the naming convention in its README.
- Never report something you cannot reproduce on demand.
- Keep raw scanner output (ZAP/Burp) in [`/scans`](../scans) as supporting material, clearly labelled as *unvalidated scanner output*.

---

## 5. Optional expert add-on (automation)

For an expert-level upgrade, add a small `scripts/` folder with Python (`requests`) scripts that reproduce 1–2 findings programmatically (e.g., automating the login-bypass request and asserting the response). This demonstrates reproducible validation and scripting ability. Keep scripts authorized-target-only and documented.

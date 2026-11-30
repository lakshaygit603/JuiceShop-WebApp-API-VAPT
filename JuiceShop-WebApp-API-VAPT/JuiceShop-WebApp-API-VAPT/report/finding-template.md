# Finding Template

Copy this block into the report for each **confirmed** finding. Give each an ID (F-01, F-02, …).

---

## F-0X — <concise finding title>

| Field | Detail |
|-------|--------|
| **Asset** | <endpoint / page / parameter> |
| **Category** | <OWASP Top 10 item> · <OWASP API Top 10 item, if applicable> |
| **CWE** | CWE-XXX |
| **Severity** | <Critical / High / Medium / Low> |
| **CVSS 3.1** | <score> (`<vector string>`) |
| **Status** | Confirmed |

**Description.**
<What the weakness is, in one or two plain sentences.>

**Steps to reproduce.**
1. <step>
2. <step>
3. <observed result>

**Evidence.**
- `evidence/F-0X-<name>-request.png` — captured request
- `evidence/F-0X-<name>-response.png` — captured response / result
<Reference the exact files; keep raw Burp items too.>

**Impact.**
<Realistic attack scenario and business impact — what an attacker gains.>

**Remediation.**
<Specific, developer-actionable fix (e.g. parameterized queries, server-side authorization checks, output encoding, security headers, allow-list input validation).>

---

# Evidence Collection Guide

Every confirmed finding needs captured evidence stored here. Consistent, well-named evidence is what makes the report look professional and reproducible.

## Naming convention

```
F-0X-<short-name>-request.png      # the request (Burp Repeater/Proxy)
F-0X-<short-name>-response.png     # the response / result
F-0X-<short-name>-browser.png      # browser screenshot of impact (if visual, e.g. XSS)
```

Example:
```
F-01-sqli-login-request.png
F-01-sqli-login-response.png
F-02-xss-search-browser.png
```

## What to capture per test case

| Test case | Capture |
|-----------|---------|
| TC-01 SQLi login bypass | Burp request with payload + response showing bypass/JWT |
| TC-02 XSS | Payload request + browser screenshot of execution |
| TC-03 IDOR | Your-ID request vs. other-ID request + responses |
| TC-04 Auth/session | Decoded JWT + reset-flow requests |
| TC-05 Mass assignment | Modified JSON body + response accepting the field |
| TC-06 Function-level authz | Low-privilege token request + admin response |
| TC-07 Methods/validation | Request with unexpected method/input + response |
| TC-08 Misconfiguration | Header listing / error output / exposed file |
| TC-09 Sensitive data | Response showing over-exposed data |
| TC-10 Rate limiting | Evidence of N rapid requests all accepted |

## Tips for clean evidence

- Crop to the relevant request/response; highlight the key line.
- Keep raw Burp items (Save item) alongside screenshots for authenticity.
- Redact nothing from your own lab data, but never include real third-party data.
- One folder per finding is fine if you prefer: `evidence/F-01/...`.

*(This folder is intentionally empty until you capture real evidence.)*

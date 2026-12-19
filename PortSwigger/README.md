# PortSwigger Web Security Academy

Hands-on write-ups of labs completed on the [PortSwigger Web Security Academy](https://portswigger.net/web-security).

**Platform:** PortSwigger Web Security Academy  
**Level:** Apprentice (and selected Practitioner where noted)  
**Period:** November – December 2026  

---

## Progress Overview

| Category | Labs | Status |
|----------|------|--------|
| [SQL Injection](./sql-injection/) | 2 | ✅ |
| [Cross-Site Scripting (XSS)](./cross-site-scripting-xss/) | 5 | ✅ |
| [Access Control](./access-control-vulnerabilities/) | 11 | ✅ |
| [Authentication](./authentication-vulnerabilities/) | 3 | ✅ |
| [CSRF](./cross-site-request-forgery-csrf/) | 2 | ✅ |
| [SSRF](./server-side-request-forgery-ssrf/) | 4 | ✅ |
| [OS Command Injection](./os-command-injection/) | 2 | ✅ |
| [File Upload](./file-upload-vulnerabilities/) | 1 | ✅ |
| **Total** | **30** | — |

---

## SQL Injection

| # | Lab | Key Technique |
|---|-----|---------------|
| 01 | [SQL injection vulnerability in WHERE clause allowing retrieval of hidden data](./sql-injection/01-where-clause-hidden-data/) | Boolean / filter bypass |
| 02 | [SQL injection vulnerability allowing login bypass](./sql-injection/02-login-bypass/) | Authentication bypass (`'--`) |

---

## Cross-Site Scripting (XSS)

| # | Lab | Key Technique |
|---|-----|---------------|
| 01 | [Stored XSS into HTML context with nothing encoded](./cross-site-scripting-xss/01-stored-xss-html-context/) | Stored XSS |
| 02 | [Reflected XSS into HTML context with nothing encoded](./cross-site-scripting-xss/02-reflected-xss-html-context/) | Reflected XSS |
| 03 | [DOM XSS in `document.write` sink using source `location.search`](./cross-site-scripting-xss/03-dom-xss-document-write-location-search/) | DOM XSS |
| 04 | [DOM XSS in jQuery anchor `href` attribute sink using `location.search`](./cross-site-scripting-xss/04-dom-xss-jquery-href-location-search/) | DOM XSS (jQuery) |
| 05 | [DOM XSS in `innerHTML` sink using source `location.search`](./cross-site-scripting-xss/05-dom-xss-innerhtml-location-search/) | DOM XSS |

---

## Access Control Vulnerabilities

| # | Lab | Key Technique |
|---|-----|---------------|
| 01 | [Unprotected admin functionality](./access-control-vulnerabilities/01-unprotected-admin-functionality/) | Discoverable admin path |
| 02 | [Unprotected admin functionality with unpredictable URL](./access-control-vulnerabilities/02-unprotected-admin-unpredictable-url/) | Hidden path in JS source |
| 03 | [Method-based access control can be circumvented](./access-control-vulnerabilities/03-method-based-access-control/) | HTTP method switch |
| 04 | [User role controlled by request parameter](./access-control-vulnerabilities/04-user-role-request-parameter/) | Role parameter tampering |
| 05 | [User role can be modified in user profile](./access-control-vulnerabilities/05-user-role-modifiable/) | Mass assignment / `roleid` |
| 06 | [URL-based access control can be circumvented](./access-control-vulnerabilities/06-url-based-access-control/) | Path / header tricks |
| 07 | [User ID controlled by request parameter](./access-control-vulnerabilities/07-user-id-controlled-by-parameter/) | Horizontal IDOR |
| 08 | [User ID controlled by request parameter, with unpredictable user IDs](./access-control-vulnerabilities/08-user-id-unpredictable/) | IDOR with GUID |
| 09 | [User ID controlled by request parameter with data leakage in redirect](./access-control-vulnerabilities/09-user-id-data-leakage-redirect/) | IDOR + redirect leak |
| 10 | [User ID controlled by request parameter with password disclosure](./access-control-vulnerabilities/10-user-id-password-disclosure/) | IDOR password disclosure |
| 11 | [Insecure direct object references](./access-control-vulnerabilities/11-insecure-direct-object-references/) | Classic IDOR |

---

## Authentication Vulnerabilities

| # | Lab | Key Technique |
|---|-----|---------------|
| 01 | [Username enumeration via different responses](./authentication-vulnerabilities/01-username-enumeration-different-responses/) | Response-based enumeration |
| 02 | [2FA simple bypass](./authentication-vulnerabilities/02-2fa-simple-bypass/) | Skip 2FA step |
| 03 | [Password reset broken logic](./authentication-vulnerabilities/03-password-reset-broken-logic/) | Broken reset flow |

---

## Cross-Site Request Forgery (CSRF)

| # | Lab | Key Technique |
|---|-----|---------------|
| 01 | [CSRF vulnerability with no defenses](./cross-site-request-forgery-csrf/01-csrf-no-defenses/) | Basic CSRF |
| 02 | [CSRF where token validation depends on request method](./cross-site-request-forgery-csrf/02-csrf-token-depends-on-method/) | Method-dependent token |

---

## Server-Side Request Forgery (SSRF)

| # | Lab | Key Technique |
|---|-----|---------------|
| 01 | [Basic SSRF against the local server](./server-side-request-forgery-ssrf/01-basic-ssrf-local-server/) | Localhost SSRF |
| 02 | [Basic SSRF against another back-end system](./server-side-request-forgery-ssrf/02-basic-ssrf-another-backend/) | Internal IP SSRF |
| 03 | [SSRF with blacklist-based input filter](./server-side-request-forgery-ssrf/03-ssrf-blacklist-filter/) | Blacklist bypass |
| 04 | [SSRF with filter bypass via open redirection vulnerability](./server-side-request-forgery-ssrf/04-ssrf-filter-bypass-open-redirect/) | Open redirect chain |

---

## OS Command Injection

| # | Lab | Key Technique |
|---|-----|---------------|
| 01 | [OS command injection, simple case](./os-command-injection/01-os-command-injection-simple/) | Direct command injection |
| 02 | [Blind OS command injection with time delays](./os-command-injection/02-blind-os-command-injection-time-delays/) | Time-based blind |

---

## File Upload Vulnerabilities

| # | Lab | Key Technique |
|---|-----|---------------|
| 01 | [Remote code execution via web shell upload](./file-upload-vulnerabilities/01-rce-web-shell-upload/) | Unrestricted file upload → RCE |

---

## Key Takeaways

### Injection
- Always use parameterized queries / prepared statements.
- Error-based and blind techniques remain highly practical.

### XSS
- Context matters (HTML, attribute, JavaScript, DOM sinks).
- Client-side encoding alone is not sufficient protection.

### Access Control
- Never trust client-supplied role, user ID, or object identifiers.
- Enforce authorization on every request on the server side.
- Hidden or “unpredictable” URLs are not a security control.

### Authentication
- Different error messages enable username enumeration.
- Multi-step flows (2FA, password reset) must be tightly bound to the authenticated session.

### CSRF / SSRF / Command Injection / File Upload
- State-changing requests need anti-CSRF protection.
- Server-side requests must validate and restrict destination URLs.
- User input must never reach a shell without strict sanitization.
- File uploads require type, content, and path validation.

---

## Structure

```
PortSwigger/
├── README.md
├── sql-injection/
├── cross-site-scripting-xss/
├── access-control-vulnerabilities/
├── authentication-vulnerabilities/
├── cross-site-request-forgery-csrf/
├── server-side-request-forgery-ssrf/
├── os-command-injection/
└── file-upload-vulnerabilities/
```

Each lab folder contains a detailed `README.md` with:
- Lab goal
- Vulnerability analysis
- Exploitation steps
- Prevention recommendations
- Screenshots

---

## References

- [PortSwigger Web Security Academy](https://portswigger.net/web-security)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [Burp Suite Documentation](https://portswigger.net/burp/documentation)

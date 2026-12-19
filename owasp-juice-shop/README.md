# OWASP Juice Shop

Hands-on write-ups of challenges solved in [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/) - a deliberately vulnerable web application for security training.

**Platform:** Local instance (Docker)  
**Period:** November-December 2026  
**Focus:** SQL Injection, XSS, Broken Access Control, Broken Authentication, CSRF

---

## Progress Overview

| Category | Challenges | Status |
|----------|------------|--------|
| [SQL Injection](./sql-injection/) | 3 | ✅ Completed |
| [XSS](./xss/) | 2 | ✅ Completed |
| [Broken Access Control](./broken-access-сontrol/) | 7 | ✅ 6 solved · 1 partial |
| [Broken Authentication](./broken-authentication/) | 4 | ✅ Completed |
| **Total** | **16** | - |

---

## SQL Injection

| # | Challenge | Difficulty | Key Technique |
|---|-----------|------------|---------------|
| 01 | [Login Admin](./sql-injection/01-login-admin-sqli/) | ★☆☆☆☆ | Authentication bypass (`' OR 1=1--`) |
| 02 | [Login Jim](./sql-injection/02-login-jim-sqli/) | ★★☆☆☆ | UNION SQLi + credential extraction |
| 03 | [Database Schema](./sql-injection/03-database-schema-sqli/) | ★★★☆☆ | UNION SQLi on `sqlite_master` |

Also triggered: **Error Handling** (unhandled 500 during SQLi testing).

---

## XSS (Cross-Site Scripting)

| # | Challenge | Difficulty | Key Technique |
|---|-----------|------------|---------------|
| 01 | [DOM XSS](./xss/01-dom-xss/) | ★★★☆☆ | DOM sink via search / `innerHTML` |
| 02 | [Bonus Payload](./xss/02-bonus-payload-dom-xss/) | ★★★☆☆ | Specific SoundCloud iframe payload |

---

## Broken Access Control

| # | Challenge | Difficulty | Key Technique | Status |
|---|-----------|------------|---------------|--------|
| 01 | [View Basket](./broken-access-сontrol/01-view-basket-idor/) | ★★☆☆☆ | IDOR on `/rest/basket/{id}` | ✅ |
| 02 | [Admin Section](./broken-access-сontrol/02-admin-section/) | ★★☆☆☆ | Client-side role check bypass | ✅ |
| 03 | [Five-Star Feedback](./broken-access-сontrol/03-five-star-feedback/) | ★★☆☆☆ | Mass DELETE of feedbacks | ✅ |
| 04 | [Forged Feedback](./broken-access-сontrol/04-forged-feedback/) | ★★★☆☆ | IDOR – forge `UserId` in feedback | ✅ |
| 05 | [Manipulate Basket](./broken-access-сontrol/05-manipulate-basket/) | ★★★☆☆ | IDOR – add item to foreign `BasketId` | ✅ |
| 06 | [Forged Review](./broken-access-сontrol/06-forged-review/) | ★★★☆☆ | Mass assignment of `author` field | ✅ |
| 07 | [CSRF](./broken-access-сontrol/07-csrf/) | ★★★☆☆ | CSRF form from external origin | ⚠️ Partial |

### CSRF – Partial Completion Note

- CSRF request successfully changed the username (`csrf_test`).
- Challenge verification failed because the request had `Origin: null`.
- Browser restricted headers due to isolated iframe / opaque origin behaviour.
- The vulnerability itself (missing anti-CSRF protection) was confirmed.

---

## Broken Authentication

| # | Challenge | Difficulty | Key Technique |
|---|-----------|------------|---------------|
| 01 | [Password Strength](./broken-authentication/01-password-strength/) | ★☆☆☆☆ | Default admin password (`admin123`) |
| 02 | [Bjoern's Favorite Pet](./broken-authentication/02-bjoerns-favorite-pet/) | ★★☆☆☆ | Security question answer (`Zaya`) |
| 03 | [GDPR Data Erasure](./broken-authentication/03-gdpr-data-erasure/) | ★★★☆☆ | Soft-delete bypass via SQLi (`deletedAt`) |
| 04 | [Reset Bender's Password](./broken-authentication/04-reset-benders-password/) | ★★★☆☆ | Security question answer (`Stop'n'Drop`) |

---

## Key Takeaways

### Injection
- Always use parameterized queries.
- Error messages and UNION-based techniques remain highly effective against poorly written SQL.

### XSS
- DOM-based sinks (`innerHTML`, `document.write`, Angular bypasses) are still common.
- Client-side sanitization alone is insufficient.

### Access Control
- Never trust client-supplied IDs (`UserId`, `BasketId`, `author`, etc.).
- Enforce ownership and role checks on the server side.
- Missing anti-CSRF tokens allow state-changing requests from third-party origins.

### Authentication
- Default / weak passwords and public security-question answers are still realistic risks.
- Soft-deleted accounts must be completely unusable for authentication.
- Security questions based on public or fictional knowledge provide almost no protection.

---

## Structure

```
owasp-juice-shop/
├── README.md                          ← this file
├── sql-injection/
│   ├── 01-login-admin-sqli/
│   ├── 02-login-jim-sqli/
│   └── 03-database-schema-sqli/
├── xss/
│   ├── 01-dom-xss/
│   └── 02-bonus-payload-dom-xss/
├── broken-access-сontrol/
│   ├── 01-view-basket-idor/
│   ├── 02-admin-section/
│   ├── 03-five-star-feedback/
│   ├── 04-forged-feedback/
│   ├── 05-manipulate-basket/
│   ├── 06-forged-review/
│   └── 07-csrf/
└── broken-authentication/
    ├── 01-password-strength/
    ├── 02-bjoerns-favorite-pet/
    ├── 03-gdpr-data-erasure/
    └── 04-reset-benders-password/
```

Each challenge folder contains:
- `README.md` - detailed write-up (goal, vulnerability, steps, prevention)
- Screenshots of the exploitation process

---

## References

- [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/)
- [Pwning OWASP Juice Shop (Companion Guide)](https://pwning.owasp-juice.shop/)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [PortSwigger Web Security Academy](https://portswigger.net/web-security) (related learning path)

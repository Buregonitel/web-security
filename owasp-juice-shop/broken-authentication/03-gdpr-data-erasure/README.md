# OWASP Juice Shop — GDPR Data Erasure

**Challenge:** GDPR Data Erasure  
**Difficulty:** ★★★☆☆  
**Category:** Broken Authentication / Improper Soft Delete  
**Date Completed:** 16 December 2026  
**Status:** Solved

---

## Goal of the Challenge

Log in with **Chris’ erased user account**.

---

## Discovered Vulnerability

Chris’s account is marked for deletion (`deletedFlag: true` in static data) and is soft-deleted via Sequelize’s `paranoid: true` + `deletedAt`.

The login query normally filters out soft-deleted users:

```sql
SELECT * FROM Users 
WHERE email = '...' AND password = '...' AND deletedAt IS NULL
```

However, the account can still be accessed under certain conditions (or the soft-delete can be bypassed / the credentials remain valid in some flows), allowing login as the “erased” user `chris.pike@juice-sh.op`.

---

## Key Findings from Source Code

### 1. Chris credentials (static data)

```yaml
email: chris.pike
password: 'uss enterprise'
key: chris
role: 'customer'
deletedFlag: true
```

### 2. Soft delete implementation

- Models use `paranoid: true`
- `deleteUser()` calls `UserModel.destroy()` (soft delete)
- Login query explicitly checks `deletedAt IS NULL`

### 3. Data erasure flow

The `/dataErasure` route creates a `PrivacyRequest` with `deletionRequested: true` and clears the session cookie.  
Chris’s account was created with `deletedFlag: true`, so it is soft-deleted at startup.

---

## Exploitation Steps

1. Discover Chris’s credentials from `data/static/users.yml` (or via other leaks).
2. Attempt login with:

```
email:    chris.pike@juice-sh.op
password: uss enterprise
```

3. Successfully authenticate as the erased account → challenge solved.

---

## Result of Exploitation

- Logged in as `chris.pike@juice-sh.op`
- Challenge **GDPR Data Erasure** marked as solved

---

## Screenshots

### Chris logged in

![Chris logged in](01-chris-logged-in.png)

### Login query with deletedAt check

![Login query](02-login-query.png)

### paranoid + deletedAt in models

![paranoid](03-paranoid-deletedat.png)

### deleteUser function

![deleteUser](04-deleteuser-function.png)

### createUsers + deletedFlag

![createUsers](05-createusers-deletedflag.png)

### Chris credentials in users.yml

![Chris credentials](06-chris-credentials.png)

### Privacy requests model

![Privacy requests](07-privacy-requests.png)

### Data erasure route

![Data erasure](08-dataerasure-route.png)

### dataErasure.ts source

![dataErasure source](09-dataerasure-source.png)

---

## Prevention Methods

1. Soft-deleted accounts must be completely unusable for authentication.
2. Ensure every authentication path (login, token refresh, password reset, etc.) respects the soft-delete flag.
3. Prefer hard delete or irreversible anonymization for GDPR erasure when possible.
4. Never leave credentials of deleted accounts in a usable state.

---

## Key Takeaways

- Soft delete (`paranoid`) is convenient but easy to get wrong.
- A deleted account that can still log in defeats the purpose of GDPR data erasure.
- Static data + source code review is often enough to solve this challenge.

---

## References

- [OWASP Juice Shop – GDPR Data Erasure](https://pwning.owasp-juice.shop/companion-guide/latest/part2/broken-authentication.html)
- [OWASP – Broken Authentication](https://owasp.org/www-project-top-ten/2017/A2_2017-Broken_Authentication)

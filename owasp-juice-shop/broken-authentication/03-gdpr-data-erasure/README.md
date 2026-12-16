# OWASP Juice Shop — GDPR Data Erasure

**Challenge:** GDPR Data Erasure  
**Difficulty:** ★★★☆☆  
**Category:** Broken Authentication / Improper Soft Delete + SQL Injection  
**Date Completed:** 16 December 2026  
**Status:** Solved

---

## Goal of the Challenge

Log in with **Chris’ erased user account**.

---

## What Happened (Root Cause)

1. In `users.yml` Chris has `deletedFlag: true`.
2. On application startup `datacreator.ts` creates the user, stores it in `datacache`, then calls `deleteUser()`.
3. `UserModel.destroy()` performs a **soft delete**: it sets `deletedAt` instead of physically removing the row.
4. The normal login SQL query excludes soft-deleted accounts:

```sql
SELECT * FROM Users 
WHERE email = '...' 
  AND password = '...' 
  AND deletedAt IS NULL
```

5. **SQL Injection** was used to bypass the `deletedAt IS NULL` condition.
6. After successful login, `verifyPostLoginChallenges()` compared the logged-in user’s ID with `users.chris.id` and marked the challenge as solved.

---

## Discovered Vulnerability

Combination of:

- Soft-delete implementation that still leaves the account data in the database
- Login query that can be manipulated via SQL Injection
- Challenge verification that only checks the user ID after authentication

---

## Exploitation Steps

1. Discover Chris’s credentials (from static data / source):

```
email:    chris.pike@juice-sh.op
password: uss enterprise
```

2. Use SQL Injection on the login form to bypass the `deletedAt IS NULL` filter (classic authentication bypass / comment-out technique or equivalent).

3. Successfully authenticate as the soft-deleted Chris account.

4. Challenge is automatically solved by the post-login verification logic.

---

## Key Findings from Source Code

### Soft delete

- Models use `paranoid: true`
- `deleteUser()` → `UserModel.destroy()` (sets `deletedAt`)

### Login query (vulnerable)

```ts
models.sequelize.query(
  `SELECT * FROM Users WHERE email = '${req.body.email || ''}' 
   AND password = '${security.hash(req.body.password || '')}' 
   AND deletedAt IS NULL`, 
  { model: UserModel, plain: true }
)
```

String concatenation → SQL Injection possible.

### Challenge verification

```ts
challengeUtils.solveIf(challenges.ghostLoginChallenge, () => { 
  return user.id === users.chris.id 
})
```

---

## Result of Exploitation

- Logged in as `chris.pike@juice-sh.op` (erased account)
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

1. **Use parameterized / prepared statements** instead of string concatenation.
2. Never rely only on client-side or query-level filters for authorization.
3. Always enforce account status (deleted / locked / disabled) on the server after authentication.
4. Thoroughly test authentication paths for soft-deleted and blocked accounts.
5. Prefer irreversible anonymization or hard delete for GDPR erasure when feasible.

---

## Key Takeaways

- Soft delete + vulnerable login query = deleted accounts can still be used.
- SQL Injection remains a powerful way to bypass additional WHERE conditions.
- Challenge logic that only checks user ID after login can be triggered once authentication succeeds.

---

## References

- [OWASP Juice Shop – GDPR Data Erasure](https://pwning.owasp-juice.shop/companion-guide/latest/part2/broken-authentication.html)
- [OWASP – Broken Authentication](https://owasp.org/www-project-top-ten/2017/A2_2017-Broken_Authentication)
- [OWASP – SQL Injection](https://owasp.org/www-community/attacks/SQL_Injection)

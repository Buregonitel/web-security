# OWASP Juice Shop - Password Strength

**Challenge:** Password Strength  
**Difficulty:** ★★☆☆☆  
**Category:** Broken Authentication / Weak Credentials  
**Date Completed:** 15 December 2026  
**Status:** Solved

---

## Goal of the Challenge

Log in with the administrator’s user credentials **without** previously changing them or applying SQL Injection.

---

## Discovered Vulnerability

The administrator account uses a **weak, hardcoded default password**:

```
email:    admin@juice-sh.op
password: admin123
```

The credentials are present in the application source code and can be discovered by reading the login route.

---

## How the Credentials Were Found

### 1. Source code inspection

The file `routes/login.ts` contains the challenge verification logic:

```ts
challengeUtils.solveIf(challenges.weakPasswordChallenge, () => { 
  return req.body.email === 'admin@' + config.get('application.domain') 
      && req.body.password === 'admin123' 
})
```

This clearly reveals the expected password for the admin account.

### 2. Alternative discovery methods

- Common default password lists (`admin123`, `password`, `admin`, etc.)
- Looking at other challenge verification functions in the same file
- Docker volume / source code mounted in the container

---

## HTTP Request Analysis

```http
POST /rest/user/login HTTP/1.1
Host: localhost:3000
Content-Type: application/json

{
  "email": "admin@juice-sh.op",
  "password": "admin123"
}
```

Response: `200 OK` + JWT for the administrator.

---

## Result of Exploitation

- Successfully logged in as `admin@juice-sh.op`
- Challenge **Password Strength** marked as solved
- Full administrative privileges obtained (without using SQL Injection)

---

## Screenshots

### Challenge solved

![Challenge solved](01-challenge-solved.png)

### Credentials in source code

![Source code credentials](02-source-code-credentials.png)

### login.ts source

![login.ts](03-login-ts-source.png)

### Routes listing

![Routes](04-routes-listing.png)

### Login attempt

![Login attempt](05-login-attempt.png)

---

## Prevention Methods

1. **Never ship default credentials** in production.
2. Force password change on first login.
3. Enforce strong password policy (length, complexity, no common passwords).
4. Remove challenge / debug verification code from production builds.
5. Do not hardcode passwords in source code.
6. Use proper secret management (environment variables, vaults).

---

## Key Takeaways

- Default / weak passwords are still one of the most common real-world issues.
- Source code review (especially challenge or test helpers) often reveals credentials.
- This challenge can be solved purely by reading the code — no exploitation required.

---

## References

- [OWASP Juice Shop – Password Strength](https://pwning.owasp-juice.shop/companion-guide/latest/part2/broken-authentication.html)
- [OWASP – Broken Authentication](https://owasp.org/www-project-top-ten/2017/A2_2017-Broken_Authentication)
- [OWASP – Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)

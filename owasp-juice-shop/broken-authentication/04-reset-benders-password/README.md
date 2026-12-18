# OWASP Juice Shop — Reset Bender's Password

**Challenge:** Reset Bender's Password  
**Difficulty:** ★★☆☆☆  
**Category:** Broken Authentication / Security Question  
**Date Completed:** 18 December 2026  
**Status:** Solved

---

## Goal of the Challenge

Reset Bender’s password via the Forgot Password mechanism using the **original answer** to his security question.

---

## Discovered Vulnerability

Bender’s security question answer is stored in the static user data and is publicly discoverable.

From `data/static/users.yml`:

```yaml
email: bender
password: 'OhG0dPleaseInsertLiquor!'
key: bender
role: 'customer'
securityQuestion:
  id: 10
answer: "Stop'n'Drop"   # http://futurama.wikia.com/wiki/Suicide_booth
```

- **Email:** `bender@juice-sh.op`
- **Security Question:** (the one corresponding to id 10)
- **Answer:** `Stop'n'Drop`

Anyone who knows (or looks up) the answer can reset the password.

---

## Exploitation Steps

1. Go to **Forgot Password** (`/#/forgot-password`).
2. Enter:

```
Email:             bender@juice-sh.op
Security Question: <the question shown>
Answer:            Stop'n'Drop
New Password:      <any strong password>
```

3. Submit → password is changed successfully.
4. Challenge **Reset Bender's Password** is marked as solved.

---

## Result of Exploitation

- Password of `bender@juice-sh.op` successfully reset.
- Full control over Bender’s account obtained.

---

## Screenshots

### Challenge solved

![Challenge solved](01-challenge-solved.png)

### Forgot Password form

![Forgot Password form](02-forgot-password-form.png)

### Bender credentials in users.yml

![Bender credentials](03-bender-credentials.png)

---

## Prevention Methods

1. Security questions are generally weak — prefer modern recovery methods (email link, TOTP, WebAuthn).
2. Never use answers that are publicly known, from fiction, or easily researchable.
3. Rate-limit password reset attempts.
4. Notify the user when a password reset occurs.
5. Consider removing classic security questions entirely.
6. Protect static data and avoid leaking security answers in source / configuration files.

---

## Key Takeaways

- Security questions with public or fictional answers provide almost no security.
- Static data files and source code review are common ways to obtain the required answer in lab environments.
- Same pattern as “Bjoern’s Favorite Pet” – knowledge-based authentication is discouraged.

---

## References

- [OWASP Juice Shop – Reset Bender's Password](https://pwning.owasp-juice.shop/companion-guide/latest/part2/broken-authentication.html)
- [OWASP – Forgot Password Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Forgot_Password_Cheat_Sheet.html)
- [OWASP – Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)

# OWASP Juice Shop - Bjoern's Favorite Pet

**Challenge:** Bjoern's Favorite Pet  
**Difficulty:** ★★☆☆☆  
**Category:** Broken Authentication / Security Question  
**Date Completed:** 16 December 2026  
**Status:** Solved

---

## Goal of the Challenge

Reset the password of **Bjoern’s OWASP account** via the Forgot Password mechanism using the **original answer** to his security question.

---

## Discovered Vulnerability

The security question answer for Bjoern Kimminich’s account is publicly known (from talks, videos, and static data).

- **Email:** `bjoern@owasp.org`
- **Security Question:** Name of your favorite pet?
- **Answer:** `Zaya`

Because the answer is guessable / publicly available, anyone can reset the password of this account.

---

## How the Answer Was Found

1. **YouTube / Conference talk**  
   In a public talk by Björn Kimminich the answer “Zaya” is visible when he demonstrates the registration form.

2. **Static data**  
   The answer also appears in the application’s static files / challenge hints.

---

## Exploitation Steps

1. Go to **Forgot Password** (`/#/forgot-password`)
2. Enter:

```
Email:             bjoern@owasp.org
Security Question: Name of your favorite pet?
Answer:            Zaya
New Password:      <any strong password>
```

3. Submit → password is changed successfully.
4. Challenge **Bjoern's Favorite Pet** is marked as solved.

---

## Result of Exploitation

- Password of `bjoern@owasp.org` successfully reset.
- Full control over Bjoern’s account obtained.

---

## Screenshots

### Password successfully changed

![Password changed](01-password-changed.png)

### Answer “Zaya” in the talk

![YouTube Zaya](02-youtube-zaya.png)

### Forgot Password form

![Forgot Password form](03-forgot-password-form.png)

---

## Prevention Methods

1. Security questions are generally weak — prefer more modern recovery methods (email link, TOTP, WebAuthn).
2. Never use answers that are publicly known or easily researchable.
3. Rate-limit password reset attempts.
4. Notify the user when a password reset occurs.
5. Consider removing classic security questions entirely.

---

## Key Takeaways

- Security questions with public or guessable answers provide almost no security.
- OSINT (conference talks, public profiles, etc.) is a valid and common way to break such mechanisms.
- This challenge demonstrates why knowledge-based authentication is discouraged.

---

## References

- [OWASP Juice Shop – Bjoern's Favorite Pet](https://pwning.owasp-juice.shop/companion-guide/latest/part2/broken-authentication.html)
- [OWASP – Forgot Password Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Forgot_Password_Cheat_Sheet.html)
- [OWASP – Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)

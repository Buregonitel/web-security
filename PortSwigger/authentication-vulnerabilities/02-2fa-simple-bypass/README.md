# 2FA simple bypass

**Platform:** PortSwigger Web Security Academy  
**Difficulty:** Apprentice  
**Date Completed:** 6 December 2026  
**Status:** Solved

---

## Lab Description

This lab has a login form that implements two-factor authentication (2FA).  
After entering the correct username and password, the user is redirected to a second page to enter a verification code.

The goal is to bypass the 2FA step and access the account of the user `carlos`.

---

## Tools Used

- Burp Suite Community Edition (Proxy + HTTP history)

---

## Solution Steps

### 1. Log in with known credentials

Use the provided credentials for your own account (or the victim if known) to complete the first login step.

### 2. Observe the 2FA flow

After a successful password check the application redirects to a page such as:

```
/login2
```

where the 2FA code is requested.

### 3. Bypass 2FA

Instead of entering the code, simply navigate directly to a protected page, for example:

```
/my-account
```

If the application only checks that the user has completed the first authentication step (and does not verify that 2FA was completed), you will be logged in.

In this lab the victim account is `carlos`. After bypassing 2FA you land on Carlos’s account page.

---

## Why the Payload Works

The application treats the completion of the password step as sufficient proof of identity.  
It does not enforce that the second factor has been successfully verified before granting access to protected resources.

This is a classic “broken 2FA” / “skip the second step” vulnerability.

---

## Screenshots

### Lab solved

![Lab solved](01-lab-solved.png)

### HTTP history showing access to /my-account

![HTTP history](02-http-history.png)

---

## Key Takeaways

- 2FA must be enforced on every sensitive action, not only on the login page.
- Never assume that reaching a protected page is only possible after completing all authentication steps.
- Always test whether you can skip the second factor by directly requesting the target page.

---

## References

- [PortSwigger – Authentication vulnerabilities](https://portswigger.net/web-security/authentication)
- [Lab link](https://portswigger.net/web-security/authentication/multi-factor/lab-2fa-simple-bypass)

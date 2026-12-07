# Password reset broken logic

**Platform:** PortSwigger Web Security Academy  
**Difficulty:** Apprentice  
**Date Completed:** 7 December 2026  
**Status:** Solved

---

## Lab Description

This lab has a password reset functionality that is vulnerable to broken access control / logic flaws.  
The application does not properly bind the password-reset token to the user who requested it.

The goal is to reset the password of the user `carlos` and log in as him.

---

## Tools Used

- Burp Suite Community Edition (Proxy + Repeater)

---

## Solution Steps

### 1. Request a password reset for your own account

Go to the “Forgot password” page and request a reset for the user you control (usually `wiener`).

### 2. Intercept the password-reset confirmation request

After clicking the link from the email (or the reset form), you will see a request similar to:

```http
POST /forgot-password HTTP/2
...
temp-forgot-password-token=...&username=wiener&new-password-1=...&new-password-2=...
```

### 3. Change the username parameter

Modify the request so that the `username` parameter points to the victim:

```http
temp-forgot-password-token=...&username=carlos&new-password-1=test123&new-password-2=test123
```

(You can also try an empty token in some variants of the lab.)

Send the modified request. The application accepts it and changes Carlos’s password.

### 4. Log in as carlos

Use the new password you set and log in as `carlos`.  
The lab is solved.

---

## Why the Payload Works

The application generates a reset token but fails to cryptographically bind it to a specific user account.  
When the final password-change request is processed, the server trusts the `username` parameter supplied by the client instead of the user associated with the token.

This is a classic example of broken access control / logic flaw in password-reset flows.

---

## Screenshots

### Lab solved

![Lab solved](01-lab-solved.png)

### Password reset request (modified username)

![Reset request](02-reset-request.png)

---

## Key Takeaways

- Password-reset tokens must be strongly bound to the user who requested the reset.
- Never trust a client-supplied username (or any other identifier) when processing a reset token.
- Always verify on the server side that the token belongs to the account being modified.

---

## References

- [PortSwigger – Authentication vulnerabilities](https://portswigger.net/web-security/authentication)
- [Lab link](https://portswigger.net/web-security/authentication/other/lab-password-reset-broken-logic)

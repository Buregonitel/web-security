# User ID controlled by request parameter with password disclosure

**Platform:** PortSwigger Web Security Academy  
**Difficulty:** Apprentice  
**Date Completed:** 6 December 2026  
**Status:** Solved

---

## Lab Description

This lab has a user account page that is vulnerable to IDOR.  
Changing the `id` parameter lets you view other users’ accounts.  
Additionally, the password of the `administrator` account is disclosed in the response.

The goal is to retrieve the administrator password, log in as administrator, and delete the user `carlos`.

---

## Tools Used

- Burp Suite Community Edition (Proxy + Repeater)

---

## Solution Steps

### 1. Log in as a normal user

Log in with the provided credentials (`wiener:peter`).

### 2. Change the id parameter

Go to **My account**. The URL contains:

```
/my-account?id=wiener
```

Change it to:

```
/my-account?id=administrator
```

### 3. Retrieve the password

In the HTML response the administrator’s password is visible (in a hidden field or in the page source).

### 4. Log in as administrator and delete carlos

Use the recovered password to log in as `administrator`, then delete the user `carlos` from the admin panel.

---

## Why the Payload Works

The application uses the `id` parameter from the request to decide which user account to display, without checking whether the current user is allowed to view that account.  
In addition, sensitive data (the password) is unnecessarily included in the response.

---

## Screenshots

### Lab solved

![Lab solved](01-lab-solved.png)

### Administrator account with password disclosure

![Administrator account](02-administrator-account.png)

---

## Key Takeaways

- Never trust a user-controlled parameter to select objects.
- Avoid returning sensitive fields (passwords, API keys, etc.) in responses that can be accessed by other users.
- Horizontal privilege escalation via IDOR is extremely common.

---

## References

- [PortSwigger – Access control vulnerabilities](https://portswigger.net/web-security/access-control)
- [Lab link](https://portswigger.net/web-security/access-control/lab-user-id-controlled-by-request-parameter-with-password-disclosure)

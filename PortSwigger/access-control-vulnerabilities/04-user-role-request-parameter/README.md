# User role controlled by request parameter

**Platform:** PortSwigger Web Security Academy  
**Difficulty:** Apprentice  
**Date Completed:** 2 December 2026  
**Status:** Solved

---

## Lab Description

This lab uses a request parameter (or cookie) to determine the user’s role.  
The goal is to gain administrator access and delete the user `carlos`.

---

## Tools Used

- Burp Suite Community Edition (Proxy + Repeater)

---

## Solution Steps

### 1. Log in as a normal user

Log in with `wiener:peter`.

### 2. Observe the role parameter

In the requests you will see a parameter or cookie that controls the role, for example:

```
Admin=false
```

or a similar field.

### 3. Change the value to administrator

Modify the parameter/cookie to:

```
Admin=true
```

(or the equivalent value used by the lab).

### 4. Access the admin panel and delete carlos

With the modified role you can now access `/admin` and delete the user `carlos`.

The lab is solved.

---

## Why the Payload Works

The application determines the user’s privileges based on a client-controlled parameter (cookie, header or form field) instead of a secure server-side session attribute.  
Changing the value is enough to escalate privileges.

---

## Screenshots

### Lab solved

![Lab solved](01-lab-solved.png)

### Admin cookie / parameter

![Admin parameter](02-admin-cookie.png)

---

## Key Takeaways

- Role / privilege decisions must never rely solely on client-controlled data.
- Cookies and parameters can be freely modified by the attacker.
- Always bind privileges to the authenticated server-side session.

---

## References

- [PortSwigger – Access control vulnerabilities](https://portswigger.net/web-security/access-control)
- [Lab link](https://portswigger.net/web-security/access-control/lab-user-role-controlled-by-request-parameter)

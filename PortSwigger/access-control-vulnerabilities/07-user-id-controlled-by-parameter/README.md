# User ID controlled by request parameter

**Platform:** PortSwigger Web Security Academy  
**Difficulty:** Apprentice  
**Date Completed:** 6 December 2026  
**Status:** Solved

---

## Lab Description

This lab has a user account page that trusts the `id` parameter from the request.  
By changing the parameter you can view other users’ accounts and obtain their API key.

The goal is to retrieve the API key of the user `carlos`.

---

## Tools Used

- Burp Suite Community Edition (Proxy + Repeater)

---

## Solution Steps

### 1. Log in as wiener

### 2. Change the id parameter

Go to **My account**. The URL looks like:

```
/my-account?id=wiener
```

Change it to:

```
/my-account?id=carlos
```

### 3. Retrieve Carlos’s API key

The page now shows Carlos’s account details, including his API key.

### 4. Submit the solution

Submit the API key to solve the lab.

---

## Why the Payload Works

The application uses the value of the `id` parameter to decide which user profile to return, without verifying that the currently authenticated user is allowed to access that profile.  
This is a classic horizontal privilege escalation / IDOR vulnerability.

---

## Screenshots

### Lab solved

![Lab solved](01-lab-solved.png)

### Solved banner in Burp

![Solved banner](02-solved-banner.png)

### Carlos account accessed via IDOR

![Carlos account](03-carlos-account.png)

---

## Key Takeaways

- Never rely solely on a client-supplied identifier for authorization.
- Always verify that the authenticated user has permission to access the requested object.
- Simple parameter tampering is still one of the most common real-world vulnerabilities.

---

## References

- [PortSwigger – Access control vulnerabilities](https://portswigger.net/web-security/access-control)
- [Lab link](https://portswigger.net/web-security/access-control/lab-user-id-controlled-by-request-parameter)

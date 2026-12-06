# User ID controlled by request parameter with data leakage in redirect

**Platform:** PortSwigger Web Security Academy  
**Difficulty:** Apprentice  
**Date Completed:** 6 December 2026  
**Status:** Solved

---

## Lab Description

This lab has a user account page vulnerable to IDOR.  
When you request another user’s account, the application redirects and leaks the API key in the response (or in the redirect).

The goal is to obtain the API key of the user `carlos`.

---

## Tools Used

- Burp Suite Community Edition (Proxy + Repeater)

---

## Solution Steps

### 1. Log in as wiener

### 2. Change the id parameter

Intercept the request to your own account:

```http
GET /my-account?id=wiener HTTP/2
```

Change it to:

```http
GET /my-account?id=carlos HTTP/2
```

### 3. Retrieve the leaked API key

The response (or the page after the redirect) contains Carlos’s API key.

### 4. Submit the solution

Submit the recovered API key to solve the lab.

---

## Why the Payload Works

The application selects the user account based on the client-supplied `id` parameter and does not verify ownership.  
Sensitive information (API key) is returned in the response, allowing an attacker to steal it.

---

## Screenshots

### Lab solved

![Lab solved](01-lab-solved.png)

### Carlos account with API key

![Carlos API key](02-carlos-api-key.png)

### Intercept – changing the id

![Intercept](03-change-id-intercept.png)

---

## Key Takeaways

- IDOR + information disclosure is a powerful combination.
- API keys, tokens and other secrets should never be returned to unauthorized users.
- Always perform authorization checks after identifying the requested object.

---

## References

- [PortSwigger – Access control vulnerabilities](https://portswigger.net/web-security/access-control)
- [Lab link](https://portswigger.net/web-security/access-control/lab-user-id-controlled-by-request-parameter-with-data-leakage-in-redirect)

# User ID controlled by request parameter, with unpredictable user IDs

**Platform:** PortSwigger Web Security Academy  
**Difficulty:** Apprentice  
**Date Completed:** 6 December 2026  
**Status:** Solved

---

## Lab Description

This lab uses unpredictable (GUID-style) user IDs.  
However, the application still allows you to access other users’ accounts by supplying their ID in the request.

The goal is to find the GUID of another user (usually found in the application’s public pages or blog posts) and retrieve their API key.

---

## Tools Used

- Burp Suite Community Edition (Proxy + Repeater)
- Browser (search for other users’ IDs on the site)

---

## Solution Steps

### 1. Log in as a normal user

### 2. Find another user’s ID

Browse the application (blog posts, comments, etc.).  
You will find a GUID belonging to another user (e.g. in a post author link).

Example:

```
4229340b-b1b0-4b9c-8171-98ace9d6c0db
```

### 3. Access the other user’s account

```http
GET /my-account?id=4229340b-b1b0-4b9c-8171-98ace9d6c0db HTTP/2
```

### 4. Retrieve the API key and submit it

The response contains the victim’s API key. Submit it to solve the lab.

---

## Why the Payload Works

Even though the IDs are unpredictable, the application still trusts the client-supplied `id` parameter and does not enforce proper authorization.  
Once an attacker obtains a valid GUID (from public pages, leaks, etc.), they can access the corresponding account.

---

## Screenshots

### Lab solved

![Lab solved](01-lab-solved.png)

### Accessing account by GUID

![GUID access](02-guid-access.png)

### Changing the id parameter

![Change to GUID](03-change-to-guid.png)

---

## Key Takeaways

- Unpredictable IDs alone do **not** provide security.
- Authorization checks are still required.
- GUIDs can often be found in public content, referrers, logs, etc.

---

## References

- [PortSwigger – Access control vulnerabilities](https://portswigger.net/web-security/access-control)
- [Lab link](https://portswigger.net/web-security/access-control/lab-user-id-controlled-by-request-parameter-with-unpredictable-user-ids)

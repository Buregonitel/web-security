# Method-based access control can be circumvented

**Platform:** PortSwigger Web Security Academy  
**Difficulty:** Apprentice  
**Date Completed:** 2 December 2026  
**Status:** Solved

---

## Lab Description

This lab implements access control based on the HTTP method.  
The goal is to exploit the flawed method-based control to gain access to the admin functionality and upgrade the user `carlos` (or achieve the lab objective).

---

## Tools Used

- Burp Suite Community Edition (Proxy, Repeater, HTTP history)
- Firefox with FoxyProxy

---

## Solution Steps

### 1. Log in as a normal user

Log in with the provided credentials (`wiener:peter`).

### 2. Observe the difference in methods

The application restricts certain actions (for example `/admin-roles`) when using the `POST` method, returning `401 Unauthorized`.

However, the same endpoint may be accessible (or behave differently) when using another HTTP method (commonly `GET`).

### 3. Circumvent the control

Change the request method from `POST` to `GET` (or vice versa, depending on the exact check) while keeping the same parameters:

```http
GET /admin-roles?username=carlos&action=upgrade HTTP/2
```

or the equivalent that the lab accepts.

Send the modified request. The lab is solved when the privileged action succeeds.

---

## Why the Payload Works

The application only enforces the access control check for one HTTP method.  
By switching the method, the security control is bypassed and the privileged action is executed.

This is a classic example of inconsistent access control between different HTTP methods.

---

## Screenshots

### Lab solved

![Lab solved](01-lab-solved.png)

### HTTP history

![HTTP history](02-http-history.png)

### Login intercept

![Login intercept](03-login-intercept.png)

### Attempt on admin-roles

![Admin roles attempt](04-admin-roles-attempt.png)

---

## Key Takeaways

- Access control must be consistent across **all** HTTP methods.
- Always test the same endpoint with GET, POST, PUT, DELETE, etc.
- Method-based checks are fragile and easy to bypass.

---

## References

- [PortSwigger – Access control vulnerabilities](https://portswigger.net/web-security/access-control)
- [Lab link](https://portswigger.net/web-security/access-control/lab-method-based-access-control-can-be-circumvented)

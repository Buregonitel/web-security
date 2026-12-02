# User role can be modified in user profile

**Platform:** PortSwigger Web Security Academy  
**Difficulty:** Apprentice  
**Date Completed:** 2 December 2026  
**Status:** Solved

---

## Lab Description

This lab allows users to update their own profile.  
The application includes a `roleid` parameter that can be modified by the user.

The goal is to change your role to administrator and then delete the user `carlos`.

---

## Tools Used

- Burp Suite Community Edition (Proxy + Repeater)

---

## Solution Steps

### 1. Log in as wiener

Use the provided credentials.

### 2. Update the profile and intercept the request

Go to **My account** and change the email address.  
Intercept the request:

```http
POST /my-account/change-email HTTP/2
...
{"email":"wiener2@normal-user.net"}
```

### 3. Add / modify the roleid parameter

Add the `roleid` field (or change its value) to the administrator role:

```json
{
  "email": "wiener2@normal-user.net",
  "roleid": 2
}
```

Send the request. You are now an administrator.

### 4. Delete carlos

Go to the Admin panel and delete the user `carlos`.

---

## Why the Payload Works

The application trusts the `roleid` value supplied by the client when updating the profile.  
There is no server-side validation that prevents a normal user from elevating their own privileges.

---

## Screenshots

### Lab solved

![Lab solved](01-lab-solved.png)

### Changing roleid in the request

![roleid modification](02-roleid-change.png)

---

## Key Takeaways

- Never trust client-supplied role / privilege parameters.
- Sensitive fields (role, isAdmin, privileges, etc.) must be protected and validated on the server.
- Mass-assignment / parameter pollution vulnerabilities are common in profile-update endpoints.

---

## References

- [PortSwigger – Access control vulnerabilities](https://portswigger.net/web-security/access-control)
- [Lab link](https://portswigger.net/web-security/access-control/lab-user-role-can-be-modified-in-user-profile)

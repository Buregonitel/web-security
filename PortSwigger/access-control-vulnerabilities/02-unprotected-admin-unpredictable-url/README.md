# Unprotected admin functionality with unpredictable URL

**Platform:** PortSwigger Web Security Academy  
**Difficulty:** Apprentice  
**Date Completed:** 1 December 2026  
**Status:** Solved

---

## Lab Description

This lab has an unprotected admin panel at an unpredictable URL.  
The goal is to delete the user `carlos`.

---

## Tools Used

- Burp Suite Community Edition (Proxy + HTTP history)
- Browser (View Page Source)

---

## Solution Steps

### 1. Find the hidden admin path

View the page source of the home page (or any page).  
Look for JavaScript that dynamically adds an admin link:

```javascript
var isAdmin = false;
if (isAdmin) {
    ...
    adminPanelTag.setAttribute('href', '/admin-jxckxe');
    adminPanelTag.innerText = 'Admin panel';
    ...
}
```

Even though `isAdmin` is `false` for normal users, the path itself is still present in the source code.

In this lab the path was:

```
/admin-jxckxe
```

### 2. Access the panel

Navigate to:

```
https://<lab-id>.web-security-academy.net/admin-jxckxe
```

### 3. Delete carlos

Click **Delete** next to `carlos` or send:

```http
GET /admin-jxckxe/delete?username=carlos HTTP/2
```

The lab is solved.

---

## Why the Payload Works

The application tries to hide the admin panel by using an unpredictable URL and only showing the link to administrators.  
However, the URL is still hardcoded in the client-side JavaScript, so anyone can discover it by viewing the source.

There is no real server-side access control protecting the panel.

---

## Screenshots

### Lab solved

![Lab solved](01-lab-solved.png)

### JavaScript source revealing the path

![JS source](02-js-source.png)

### Admin panel (solved banner)

![Admin panel](03-admin-panel-solved.png)

---

## Key Takeaways

- Hiding a URL is **not** a security control (“security through obscurity”).
- Always review client-side JavaScript for sensitive paths, API endpoints, and hidden features.
- View Source / DevTools is often enough to find these issues.
- Real protection requires proper authentication and authorization on the server.

---

## References

- [PortSwigger – Access control vulnerabilities](https://portswigger.net/web-security/access-control)
- [Lab link](https://portswigger.net/web-security/access-control/lab-unprotected-admin-functionality-with-unpredictable-url)

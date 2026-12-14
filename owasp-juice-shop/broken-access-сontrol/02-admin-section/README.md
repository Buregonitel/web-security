# OWASP Juice Shop — Admin Section

**Challenge:** Admin Section  
**Difficulty:** ★★☆☆☆  
**Category:** Broken Access Control / Privilege Escalation  
**Date Completed:** 14 December 2026  
**Status:** Solved

---

## Goal of the Challenge

Access the administration section of the store (`/#/administration`).

---

## Discovered Vulnerability

The administration page is protected mainly by a **client-side** role check in Angular:

```js
return t?.data && t.data.role === 'admin' ? true : (this.loginGuard.forbidRoute(), false);
```

If an attacker can obtain an admin JWT (via SQL injection, password reset, or other means) **or** bypass/modify the client-side guard, the admin panel becomes accessible.

In many solutions the user first becomes the administrator (Login Admin challenge) and then simply navigates to `/#/administration`.

---

## Exploitation Steps

1. Obtain an administrator session (most common path: SQL Injection on login → `admin@juice-sh.op`).
2. Navigate to:

```
http://localhost:3000/#/administration
```

3. The Administration panel loads, showing registered users and customer feedback.

---

## HTTP / Client-side Analysis

- Server may still return data if the token has the `admin` role.
- The main visible protection is the Angular route guard shown above.
- Changing the role in a forged/modified JWT or using a real admin token bypasses the check.

---

## Result of Exploitation

- Full access to the Administration section.
- Ability to view users and delete feedback (used for the Five-Star Feedback challenge).
- Challenge **Admin Section** is marked as solved.

---

## Screenshots

### Access denied (non-admin)

![Access denied](01-access-denied.png)

### Admin Section successfully accessed

![Admin Section solved](02-admin-section-solved.png)

---

## Prevention Methods

1. **Never rely on client-side role checks** — always enforce authorization on the server.
2. Protect every admin API endpoint with proper role verification.
3. Use short-lived tokens and strong session management.
4. Implement server-side rendering or additional checks for sensitive pages when possible.

---

## Key Takeaways

- Client-side route guards are easily bypassed.
- Real security must be enforced on the backend for every sensitive operation.
- Once admin access is obtained, many other challenges (deleting feedback, viewing users, etc.) become trivial.

---

## References

- [OWASP Juice Shop – Admin Section](https://pwning.owasp-juice.shop/companion-guide/latest/part2/broken-access-control.html)
- [OWASP – Broken Access Control](https://owasp.org/Top10/A01_2021-Broken_Access_Control/)

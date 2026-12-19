# OWASP Juice Shop - CSRF

**Challenge:** CSRF  
**Difficulty:** ★★★☆☆  
**Category:** Cross-Site Request Forgery  
**Date:** 18 December 2026  
**Status:** Partially completed

---

## Goal of the Challenge

Change the username of a logged-in user via a Cross-Site Request Forgery attack from an external origin.

---

## What Was Achieved

- The CSRF request successfully changed the profile (username → `csrf_test`).
- The state-changing request without a CSRF token worked as expected.

## Why the Challenge Was Not Marked as Solved

The challenge condition check **failed** for the following reasons:

1. **`Origin: null`**  
   The request arrived with `Origin: null` (or without the expected Origin/Referer).  
   The challenge verification code checks that Origin or Referer contains the allowed URL from the config:

   ```ts
   challengeUtils.solveIf(challenges.csrfChallenge, () => {
     const url = config.get<string>('challenges.overwriteUrlForCsrfChallenge')
     return ((req.headers.origin?.includes('://' + url.replace(/^https?:\/\//, '')) ??
             (req.headers.referer?.includes('://' + url.replace(/^https?:\/\//, '')))) &&
             req.body.username !== user.username)
   })
   ```

2. **Browser restrictions due to isolated iframe**  
   The browser restricted request headers because of the characteristics of an isolated iframe (sandbox / opaque origin).  
   As a result, Origin became `null`, and the condition `origin/referer includes allowed URL` was not satisfied.

**Outcome:** The profile was changed, but the automatic challenge verification did not pass.

---

## Discovered Vulnerability

The profile update endpoint (`POST /profile`) accepts a username change without any CSRF token / anti-CSRF protection.  
The application only checks that the request comes from a specific allowed origin (configured in `overwriteUrlForCsrfChallenge`) and that the username actually changed.

Default allowed origin in config:

```yaml
overwriteUrlForCsrfChallenge: 'http://html-edit.squarefree.com'
```

---

## Exploitation Steps (Performed)

1. Log in to Juice Shop and open the User Profile page (`/#/profile`).
2. Create a simple HTML form on an allowed external origin (e.g. http://html-edit.squarefree.com):

```html
<form action="http://localhost:3000/profile" method="POST">
  <input type="hidden" name="username" value="csrf_test">
  <button type="submit">Submit</button>
</form>
```

3. While authenticated in Juice Shop (same browser), submit the form from the external page.
4. The request carries the session cookie → username is changed to `csrf_test`.

For the challenge to be fully counted, Origin/Referer must contain the allowed URL (not `null`).

---

## Screenshots

### Username changed to csrf_test

![Username changed](01-username-changed.png)

### CSRF form on external site

![CSRF form](02-csrf-form.png)

### Config – allowed origin

![Config](03-config-overwrite-url.png)

### updateUserProfile.ts - challenge check

![Source code](04-update-user-profile-source.png)

### Related routes source

![Routes](05-routes-source.png)

---

## Prevention Methods

1. Implement anti-CSRF tokens (synchronizer token pattern or double-submit cookie).
2. Validate Origin / Referer headers strictly (but do not rely on them alone).
3. Use SameSite cookie attribute (`Strict` or `Lax`).
4. Prefer state-changing operations via JSON APIs with custom headers (which trigger preflight).
5. Never trust that a request coming with a valid session cookie was intentionally initiated by the user.

---

## Key Takeaways

- Classic CSRF still works when state-changing endpoints lack proper protection (the profile was actually changed).
- Juice Shop’s automatic challenge check additionally inspects Origin/Referer.
- Isolated iframes / sandbox can produce `Origin: null` and break such checks.
- For a full solution, a correct Origin/Referer from the allowed domain is required.

---

## References

- [OWASP Juice Shop – CSRF](https://pwning.owasp-juice.shop/companion-guide/latest/part2/broken-access-control.html)
- [OWASP – Cross-Site Request Forgery](https://owasp.org/www-community/attacks/csrf)
- [OWASP CSRF Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html)

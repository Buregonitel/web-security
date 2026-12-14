# OWASP Juice Shop - Five-Star Feedback

**Challenge:** Five-Star Feedback  
**Difficulty:** ★★☆☆☆  
**Category:** Broken Access Control  
**Date Completed:** 14 December 2026  
**Status:** Solved

---

## Goal of the Challenge

Delete all 5-star customer feedback entries.

---

## Discovered Vulnerability

Once an attacker has access to the Administration section (or can call the API directly), the feedback deletion endpoint does not properly restrict who can delete feedback:

```http
DELETE /api/Feedbacks/{id}
```

Any authenticated user who can reach this endpoint (or an admin) can remove feedback entries, including all 5-star reviews.

---

## Exploitation Steps

1. Gain access to the Administration panel (see **Admin Section** challenge) **or** call the API directly with a valid token.
2. Identify feedback entries that have a 5-star rating.
3. Send `DELETE` requests to `/api/Feedbacks/{id}` for each of them.

Example:

```http
DELETE /api/Feedbacks/10 HTTP/1.1
Authorization: Bearer <token>
```

---

## Result of Exploitation

- All 5-star feedback entries are removed.
- Challenge **Five-Star Feedback** is marked as solved.

---

## Screenshots

### Challenge solved + DELETE request

![Five-Star Feedback solved](01-five-star-solved.png)

---

## Prevention Methods

1. Restrict feedback deletion to administrators only (proper role check on the server).
2. Even for admins, consider soft-delete + audit logging.
3. Never expose destructive endpoints without strong authorization.

---

## Key Takeaways

- Destructive actions (DELETE) must be tightly controlled.
- Client-side hiding of the admin UI is not security - the API must enforce authorization.

---

## References

- [OWASP Juice Shop – Five-Star Feedback](https://pwning.owasp-juice.shop/companion-guide/latest/part2/broken-access-control.html)
- [OWASP – Broken Access Control](https://owasp.org/Top10/A01_2021-Broken_Access_Control/)

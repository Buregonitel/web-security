# Username enumeration via different responses

**Platform:** PortSwigger Web Security Academy  
**Difficulty:** Apprentice  
**Date Completed:** 6 December 2026  
**Status:** Solved

---

## Lab Description

This lab is vulnerable to username enumeration.  
The login form returns different responses (or different content lengths / status codes) depending on whether the username exists.

The goal is to enumerate a valid username and then brute-force its password.

---

## Tools Used

- Burp Suite Community Edition (Intruder)

---

## Solution Steps

### 1. Capture a login request

```http
POST /login HTTP/2
...
username=...&password=...
```

### 2. Enumerate usernames

Send the request to **Intruder**.  
Mark the `username` parameter as the payload position and use a list of common usernames.

Look for responses that differ in:

- Status code
- Response length
- Error message content

In this lab the username `test` produced a different response length / behaviour, indicating it is valid.

### 3. Brute-force the password

Keep the discovered username (`test`) and mark the `password` parameter as the payload position.  
Use a password list.

In this lab the correct password was `trustno1` (status code 302 → redirect to the account page).

### 4. Log in

Log in with the recovered credentials (`test:trustno1`).  
The lab is solved.

---

## Why the Payload Works

The application reveals whether a username exists by returning a different error message, status code or response length.  
Once a valid username is known, a straightforward password brute-force becomes possible.

---

## Screenshots

### Lab solved

![Lab solved](01-lab-solved.png)

### Username enumeration results

![Username enum results](02-username-enum-results.png)

### Username enumeration setup

![Username enum setup](03-username-enum-setup.png)

### Password brute-force results

![Password results](04-password-bruteforce-results.png)

### Password brute-force setup

![Password setup](05-password-bruteforce-setup.png)

---

## Key Takeaways

- Always return identical responses for invalid username and invalid password.
- Different response lengths, status codes or error messages enable username enumeration.
- Combine enumeration with password brute-forcing once a valid account is found.

---

## References

- [PortSwigger – Authentication vulnerabilities](https://portswigger.net/web-security/authentication)
- [Lab link](https://portswigger.net/web-security/authentication/password-based/lab-username-enumeration-via-different-responses)

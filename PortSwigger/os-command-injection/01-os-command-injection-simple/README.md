# OS command injection, simple case

**Platform:** PortSwigger Web Security Academy  
**Difficulty:** Apprentice  
**Date Completed:** 7 December 2026  
**Status:** Solved

---

## Lab Description

This lab contains an OS command injection vulnerability in the product stock checker.  
The application executes a shell command containing user-supplied input and returns the output.  
The goal is to execute the `whoami` command and submit the result.

---

## Tools Used

- Burp Suite Community Edition (Proxy + Repeater)

---

## Solution Steps

### 1. Capture the stock check request

```http
POST /product/stock HTTP/2
...
productId=1&storeId=1
```

### 2. Inject a command

Modify the `storeId` (or another parameter) to include a command injection payload:

```
productId=2&storeId=1|whoami
```

### 3. Observe the output

The response contains the output of the injected command (in this case the current user name, e.g. `peter-i0V4uQ`).

### 4. Submit the solution

Submit the returned username to solve the lab.

---

## Why the Payload Works

The application passes the user-controlled `storeId` value directly into a system command without sanitization.  
The `|` character allows us to chain an additional command (`whoami`) whose output is returned in the HTTP response.

---

## Screenshots

### Lab solved

![Lab solved](01-lab-solved.png)

### whoami payload and response

![whoami payload](02-whoami-payload.png)

---

## Key Takeaways

- Never concatenate user input into system commands.
- Use parameterized interfaces or libraries that avoid the shell whenever possible.
- Simple command injection is still extremely common and high-impact.

---

## References

- [PortSwigger – OS command injection](https://portswigger.net/web-security/os-command-injection)
- [Lab link](https://portswigger.net/web-security/os-command-injection/lab-os-command-injection-simple-case)

# Blind OS command injection with time delays

**Platform:** PortSwigger Web Security Academy  
**Difficulty:** Apprentice  
**Date Completed:** 7 December 2026  
**Status:** Solved

---

## Lab Description

This lab contains a blind OS command injection vulnerability in the feedback form.  
The application executes a shell command containing user-supplied input but does not return the output.  
The goal is to trigger a time delay to prove that arbitrary commands can be executed.

---

## Tools Used

- Burp Suite Community Edition (Proxy + Repeater)

---

## Solution Steps

### 1. Capture the feedback submission request

```http
POST /feedback/submit HTTP/2
...
csrf=...&name=...&email=...&subject=...&message=...
```

### 2. Inject a time-delay payload

Inject a command that causes a noticeable delay (e.g. 10 seconds) into one of the parameters (commonly the `email` field):

```
x||ping+-c+10+127.0.0.1||
```

or the URL-encoded variant:

```
x%7C%7Cping+-c+10+127.0.0.1%7C%7C
```

### 3. Observe the delay

When the request is sent, the server takes significantly longer to respond (approximately 10 seconds).  
This confirms that the injected command was executed.

---

## Why the Payload Works

The application concatenates user input into a system command without proper sanitization.  
Because the output is not returned to the user, we use a time-based technique (`ping -c 10`) to detect successful injection.

---

## Screenshots

### Lab solved

![Lab solved](01-lab-solved.png)

### Time-delay payload

![Time delay payload](02-time-delay-payload.png)

### Normal request (for comparison)

![Normal request](03-normal-request.png)

---

## Key Takeaways

- Blind command injection can still be detected and exploited using time delays.
- Always use parameterized APIs or strict input validation when constructing system commands.
- Time-based techniques are useful when output is not reflected.

---

## References

- [PortSwigger – OS command injection](https://portswigger.net/web-security/os-command-injection)
- [Lab link](https://portswigger.net/web-security/os-command-injection/lab-blind-os-command-injection-with-time-delays)

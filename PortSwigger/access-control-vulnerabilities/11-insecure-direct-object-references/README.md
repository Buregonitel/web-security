# Insecure direct object references

**Platform:** PortSwigger Web Security Academy  
**Difficulty:** Apprentice  
**Date Completed:** 6 December 2026  
**Status:** Solved

---

## Lab Description

This lab has a live chat feature.  
Chat transcripts are stored and can be downloaded. The application uses sequential or predictable identifiers for the transcripts.

The goal is to find the password of the user `carlos` and log in as him.

---

## Tools Used

- Burp Suite Community Edition (Proxy + Repeater)

---

## Solution Steps

### 1. Use the live chat

Open the **Live chat** page and send a few messages.

### 2. Download your own transcript

Click **View transcript**.  
The application downloads a file such as:

```
/download-transcript/1.txt
```

### 3. Access other transcripts (IDOR)

Change the number in the URL to access other users’ transcripts:

```http
GET /download-transcript/1.txt HTTP/2
```

In one of the transcripts you will find a conversation where a user reveals a password (in this lab it belonged to `carlos`).

### 4. Log in as carlos

Use the recovered password to log in as `carlos`.  
The lab is solved.

---

## Why the Payload Works

The application does not verify that the requested transcript belongs to the currently authenticated user.  
Anyone who knows (or can guess) the transcript ID can download it — a classic Insecure Direct Object Reference (IDOR).

---

## Screenshots

### Lab solved

![Lab solved](01-lab-solved.png)

### Live chat

![Live chat](02-live-chat.png)

### Transcript containing the password

![Transcript](03-transcript-password.png)

---

## Key Takeaways

- Sequential / predictable IDs are dangerous when combined with missing authorization checks.
- Always enforce access control on every object the user can request by ID.
- Transcripts, files, invoices, messages, etc. are common IDOR targets.

---

## References

- [PortSwigger – Access control vulnerabilities](https://portswigger.net/web-security/access-control)
- [Lab link](https://portswigger.net/web-security/access-control/lab-insecure-direct-object-references)

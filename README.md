# web-security

Personal learning repository focused on **web application security**, network reconnaissance, and traffic analysis.

Hands-on write-ups, lab notes, and practical exercises from:

- [PortSwigger Web Security Academy](https://portswigger.net/web-security)
- [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/)
- [TryHackMe](https://tryhackme.com/) (Nmap, Burp Suite rooms)
- [malware-traffic-analysis.net](https://www.malware-traffic-analysis.net/)

**Period:** November – December 2026  

---

## Repository Structure

```
web-security/
├── PortSwigger/              # Web Security Academy labs
├── owasp-juice-shop/         # OWASP Juice Shop challenges
├── Nmap/                     # TryHackMe Nmap series
├── Wireshark-tcpdump/        # Packet capture & malware traffic analysis
└── Burp-Suite/               # Burp Suite practice (TryHackMe)
```

---

## Progress Overview

| Section | Content | Labs / Exercises | Status |
|---------|---------|------------------|--------|
| [PortSwigger](./PortSwigger/) | SQLi, XSS, Access Control, Auth, CSRF, SSRF, Command Injection, File Upload | **30** | ✅ |
| [OWASP Juice Shop](./owasp-juice-shop/) | SQLi, XSS, Broken Access Control, Broken Authentication, CSRF | **16** | ✅ (1 partial) |
| [Nmap](./Nmap/) | Live Host Discovery, Basic Port Scans, Further Nmap | **3** rooms | ✅ |
| [Wireshark-tcpdump](./Wireshark-tcpdump/) | tcpdump practice + malware traffic analysis exercises | **4** | ✅ |
| Burp Suite | Proxy, Repeater, Intruder basics | - | In progress / notes |

---

## Sections

### PortSwigger Web Security Academy

Detailed write-ups of Apprentice-level labs (and selected Practitioner).

| Category | Labs |
|----------|------|
| SQL Injection | 2 |
| Cross-Site Scripting (XSS) | 5 |
| Access Control | 11 |
| Authentication | 3 |
| CSRF | 2 |
| SSRF | 4 |
| OS Command Injection | 2 |
| File Upload | 1 |

→ [PortSwigger README](./PortSwigger/README.md)

---

### OWASP Juice Shop

Local instance challenges covering common web vulnerabilities.

| Category | Challenges |
|----------|------------|
| SQL Injection | 3 |
| XSS (DOM + Bonus Payload) | 2 |
| Broken Access Control | 7 (1 partial - CSRF) |
| Broken Authentication | 4 |

Includes source-level analysis (soft-delete bypass, security questions, mass assignment, IDOR).

→ [OWASP Juice Shop README](./owasp-juice-shop/README.md)

---

### Nmap (TryHackMe)

Full progression through the free Nmap rooms:

1. **Nmap Live Host Discovery** - ARP, ICMP, TCP/UDP host discovery
2. **Nmap Basic Port Scans** - Connect, SYN, UDP scans + port states
3. **Further Nmap** - NULL/FIN/Xmas, NSE, firewall evasion, practical enumeration

→ [Nmap README](./Nmap/README.md)

---

### Wireshark & tcpdump

- **tcpdump-practice** - local labs (HTTP capture, TCP flags, RST, timeouts, DNS)
- **malware-traffic-analysis** - 3 real exercises from malware-traffic-analysis.net  
  (Kongtuke ClickFix, Natureforce / CNCmachineRMS, NetSupport RAT)

→ [Wireshark-tcpdump README](./Wireshark-tcpdump/README.md)

---

## Learning Focus

| Area | Skills Practised |
|------|------------------|
| **Reconnaissance** | Host discovery, port scanning, service enumeration (Nmap) |
| **Traffic Analysis** | Packet capture, BPF filters, protocol analysis, IOC extraction |
| **Web Vulnerabilities** | Injection, XSS, Access Control, Authentication flaws, CSRF, SSRF |
| **Tools** | Burp Suite Community, Wireshark, tcpdump, Nmap, browser DevTools |
| **Methodology** | Structured write-ups, evidence collection, prevention recommendations |

---

## How Write-ups Are Structured

Most lab folders contain:

- Goal of the challenge
- Discovered vulnerability / root cause
- Step-by-step exploitation
- Relevant HTTP requests / payloads / commands
- Screenshots
- Prevention recommendations
- Key takeaways

---

## Disclaimer

All work was performed in controlled lab environments (PortSwigger Academy, local OWASP Juice Shop, TryHackMe AttackBox, and public malware traffic analysis exercises).  

No testing was conducted against systems without explicit permission.

---

## References

- [PortSwigger Web Security Academy](https://portswigger.net/web-security)
- [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/)
- [TryHackMe](https://tryhackme.com/)
- [malware-traffic-analysis.net](https://www.malware-traffic-analysis.net/)
- [Nmap Reference Guide](https://nmap.org/book/man.html)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)

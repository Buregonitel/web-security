# Nmap

Practical notes and write-ups from Nmap rooms on TryHackMe.

**Platform:** TryHackMe  
**Series:** Nmap (Live Host Discovery → Basic Port Scans → Further Nmap)  
**Period:** November 2026  

---

## Progress Overview

| Room | Path | Status |
|------|------|--------|
| [Nmap Live Host Discovery](./TryHackme/Nmap-Live-Host-Discovery/) | Host discovery (ARP, ICMP, TCP/UDP) | ✅ |
| [Nmap Basic Port Scans](./TryHackme/Nmap-Basis-Port-Scans/) | TCP Connect, SYN, UDP scans | ✅ |
| [Further Nmap](./TryHackme/Further-Nmap/) | Advanced scans, NSE, firewall evasion | ✅ |

> Note: **Nmap Advanced Port Scans** (room 3 in the official series) requires a premium subscription and was skipped.

---

## Rooms Summary

### 1. Nmap Live Host Discovery

**Focus:** Finding live hosts *before* port scanning.

| Technique | Flag | Notes |
|-----------|------|-------|
| ARP scan | `-PR` | Local subnet only (link-layer) |
| ICMP Echo | `-PE` | Classic ping |
| ICMP Timestamp | `-PP` | |
| ICMP Address Mask | `-PM` | |
| TCP SYN Ping | `-PS<ports>` | Useful when ICMP is blocked |
| TCP ACK Ping | `-PA<ports>` | |
| UDP Ping | `-PU<ports>` | |

Key ideas:
- `-sn` → host discovery only (no port scan)
- `-Pn` → skip host discovery (treat all targets as online)
- ARP works only inside the same broadcast domain

→ [Full write-up](./TryHackme/Nmap-Live-Host-Discovery/)

---

### 2. Nmap Basic Port Scans

**Focus:** Core port scanning techniques.

| Scan type | Flag | Privileges | Behaviour |
|-----------|------|------------|-----------|
| TCP Connect | `-sT` | No root | Full 3-way handshake |
| TCP SYN (stealth) | `-sS` | Root | Half-open (default for privileged users) |
| UDP | `-sU` | Root | Slow; silence often means open\|filtered |

Also covered:
- TCP flags (SYN, ACK, RST, FIN, …)
- Port states: `open`, `closed`, `filtered`, `unfiltered`, `open|filtered`, `closed|filtered`
- Scope & performance: `-p`, `-F`, `-r`, timing templates

→ [Full write-up](./TryHackme/Nmap-Basis-Port-Scans/)

---

### 3. Further Nmap

**Focus:** Advanced techniques and practical enumeration.

Topics:
- NULL (`-sN`), FIN (`-sF`), Xmas (`-sX`) scans
- Firewall behaviour and “no response” states
- Nmap Scripting Engine (NSE)
- Output formats (`-oA`, `-oN`, `-oG`)
- Service/version detection (`-sV`) and OS detection (`-O`)

Practical results (example target):
- ICMP blocked → required `-Pn`
- 5 open TCP ports (21, 53, 80, 135, 3389)
- Anonymous FTP confirmed with `ftp-anon` script

→ [Full write-up](./TryHackme/Further-Nmap/)

---

## Essential Commands Cheatsheet

```bash
# Host discovery only
nmap -sn 10.10.0.0/24
sudo nmap -PR -sn 192.168.1.0/24
sudo nmap -PE -sn 10.10.0.0/24
sudo nmap -PS22,80,443 -sn 10.10.0.0/24

# Basic port scans
nmap -sT <IP>                    # Connect (no root)
sudo nmap -sS <IP>               # SYN (stealth)
sudo nmap -sU --top-ports 10 <IP>

# Scope & speed
nmap -p 22,80,443 <IP>
nmap -p- <IP>
nmap -F <IP>
sudo nmap -sS -Pn -T4 <IP>

# Advanced / stealth
sudo nmap -sX -Pn <IP>
sudo nmap -sN -Pn <IP>
sudo nmap -sF -Pn <IP>

# Service, OS, scripts
sudo nmap -sS -sV -O -Pn <IP>
sudo nmap -p 21 --script ftp-anon <IP>
sudo nmap --script=vuln <IP>

# Save results
sudo nmap -sS -Pn -oA scan_results <IP>
```

---

## Key Takeaways

- Always start with **host discovery** when possible; use `-Pn` on filtered networks (common on TryHackMe).
- Prefer **SYN scan (`-sS`)** over Connect scan — faster and less noisy.
- UDP scanning is slow; use `--top-ports` or `-F` first.
- NULL / FIN / Xmas scans help when SYN is blocked by a firewall.
- NSE scripts (especially `vuln` and service-specific ones) greatly speed up enumeration.
- Save every important scan (`-oA`) for later analysis and reporting.

---

## Structure

```
Nmap/
├── README.md                    ← this file
└── TryHackme/
    ├── Nmap-Live-Host-Discovery/
    ├── Nmap-Basis-Port-Scans/
    └── Further-Nmap/
```

---

## References

- [TryHackMe – Nmap Live Host Discovery](https://tryhackme.com/room/nmap01)
- [TryHackMe – Nmap Basic Port Scans](https://tryhackme.com/room/nmap02)
- [TryHackMe – Further Nmap](https://tryhackme.com/room/furthernmap)
- [Official Nmap Reference Guide](https://nmap.org/book/man.html)
- [Nmap Scripting Engine](https://nmap.org/book/nse.html)

# Wireshark & tcpdump

Practical packet capture and traffic analysis notes for web security and SOC work.

**Tools:** Wireshark, tcpdump  
**Period:** November – December 2026  

---

## Progress Overview

| Section | Content | Status |
|---------|---------|--------|
| [tcpdump-practice](./tcpdump-practice/) | Local lab exercises with BPF filters | ✅ |
| [malware-traffic-analysis](./malware-traffic-analysis/) | 3 exercises from malware-traffic-analysis.net | ✅ |
| **Total exercises** | **4** | — |

---

## tcpdump Practice

Local hands-on exercises capturing traffic on loopback and documentation IP ranges.

| Case | Topic | Key Skills |
|------|-------|------------|
| 1 | Cleartext HTTP traffic (`-A`) | Three-way handshake, plaintext GET/response |
| 2 | TCP connection lifecycle | SYN / SYN-ACK / FIN flags |
| 3 | Closed port behaviour | Immediate RST response |
| 4 | Connection timeout | SYN retransmissions (no reply) |
| 5 | DNS queries (port 53) | Stub resolver, A / AAAA records |

**Useful commands covered:**

```bash
sudo tcpdump -D
sudo tcpdump -i lo -nn -c 20 -A 'tcp port 8080'
sudo tcpdump -i lo -nn 'tcp[tcpflags] & (tcp-syn|tcp-rst|tcp-fin) != 0'
sudo tcpdump -i any -nn 'udp port 53 or tcp port 53'
sudo tcpdump -i lo -nn -w capture.pcap 'tcp port 8080'
```

All experiments used `127.0.0.1` and RFC 5737 documentation ranges (`192.0.2.0/24`). No real credentials or production traffic were captured.

→ [Full write-up](./tcpdump-practice/)

---

## Malware Traffic Analysis

Exercises from [malware-traffic-analysis.net](https://www.malware-traffic-analysis.net/).  
Focus: identifying infected hosts, extracting IOCs, and answering SOC-style incident questions.

| # | Exercise | Date | Malware / Campaign | Key Findings |
|---|----------|------|--------------------|--------------|
| 01 | [Kongtuke Rebuke!](./malware-traffic-analysis/2026-09-11-traffic-analysis-exercise-kongtuke-rebuke!/) | 2026-09-11 | Kongtuke ClickFix | IP, MAC, hostname, user account + full name via Kerberos/SAMR |
| 02 | [Natureforce](./malware-traffic-analysis/2026-10-01-traffic-analysis-exercise-natureforce/) | 2026-10-01 | CNCmachineRMS RAT + EXE over unusual port | Infected host, C2, SHA-256 of downloaded EXE |
| 03 | [The Lucky Turkey](./malware-traffic-analysis/2026-11-10-traffic-analysis-exercise-the-lucky-turkey/) | 2026-11-10 | NetSupport RAT | Start time of C2, host/user identification |

### Common investigation workflow

1. **Statistics → Endpoints** — identify top talkers / infected client
2. **Ethernet** — extract MAC address
3. **NBNS / BROWSER / DNS / LLMNR** — recover hostname
4. **Kerberos** (`kerberos.CNameString`) — recover logged-in user account
5. **HTTP / TCP** — locate C2, downloads, and export objects
6. Hash extracted files (SHA-256) for threat intelligence

### Useful Wireshark display filters

```
ip.addr == <client_ip>
ip.addr == <client_ip> && kerberos.CNameString
ip.addr == <client_ip> && (dns || llmnr || nbns || browser)
ip.addr == <c2_ip>
http.request or http.response
tcp.flags.syn == 1 && tcp.flags.ack == 0
```

---

## Key Takeaways

### tcpdump
- BPF filters let you capture exactly what you need with minimal noise.
- Control flags (`SYN`, `RST`, `FIN`) reveal port state and connection lifecycle without looking at payloads.
- Capture on a remote/headless host with `-w`, then analyse locally in Wireshark.

### Malware traffic analysis
- An infected host is usually the loudest internal endpoint.
- Windows protocols (Kerberos, NBNS, BROWSER, SAMR) leak identity information even when application traffic is encrypted.
- Always export and hash suspicious HTTP objects for further analysis.
- Document IP, MAC, hostname, user, and C2 indicators for the incident report.

---

## Structure

```
Wireshark-tcpdump/
├── README.md                          ← this file
├── tcpdump-practice/
│   ├── README.md
│   └── screenshots...
└── malware-traffic-analysis/
    ├── README.md
    ├── 2026-09-11-traffic-analysis-exercise-kongtuke-rebuke!/
    ├── 2026-10-01-traffic-analysis-exercise-natureforce/
    └── 2026-11-10-traffic-analysis-exercise-the-lucky-turkey/
```

---

## References

- [Wireshark](https://www.wireshark.org/)
- [tcpdump man page](https://www.tcpdump.org/manpages/tcpdump.1.html)
- [malware-traffic-analysis.net](https://www.malware-traffic-analysis.net/)
- [BPF Syntax](https://biot.com/capstats/bpf.html)

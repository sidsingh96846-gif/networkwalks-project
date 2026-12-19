# DG Interns Hub — Week 5: Reconnaissance and Nmap Fundamentals

**Internship:** VAPT Intern  
**Practical environment:** Kali Linux running in Oracle VirtualBox  
**Practical date recorded in report:** 16 December 2026  
**Status:** Completed

## Objectives

- Review basic reconnaissance concepts and DNS resolution.
- Inspect the Kali VM's IP configuration and default route.
- Verify network connectivity.
- Perform basic Nmap scans against the local loopback interface.

## Environment and observed results

| Check | Observed result |
|---|---|
| Network interface | `eth0` — UP |
| IPv4 address | `10.0.0.3/24` |
| Broadcast | `10.0.0.255` |
| Default gateway | `10.0.0.1` |
| Connectivity test | 4 packets transmitted, 4 received, 0% packet loss |
| DNS test | `nslookup example.com` returned IPv4 and IPv6 records |
| Nmap version | 7.99 |
| Local scan | `nmap 127.0.0.1` — host up; 1,000 TCP ports scanned, all closed |
| Service/version scan | `nmap -sV 127.0.0.1` — host up; 1,000 TCP ports scanned, all closed |

The DNS lookup used resolver `10.244.173.74`. The returned IPv4 addresses were `104.20.23.154` and `172.66.147.243`.

## Commands practised

```bash
ip addr
ip route
ping -c 4 example.com
nslookup example.com
nmap 127.0.0.1
nmap -sV 127.0.0.1
```

## Key learning

This practical reinforced IP/interface inspection, default-gateway identification, basic connectivity testing, DNS lookup, and interpretation of Nmap scan output. The localhost scans showed no open TCP ports in the scanned range.

## Scope and ethical-use note

The Nmap commands documented here target only the local loopback address (`127.0.0.1`). Scan only systems and networks that you own or have explicit permission to test.

## Evidence

The detailed practical report and screenshots are maintained separately. This public portfolio page records a concise, sanitized summary; it does not claim that screenshots or a PDF are stored in this repository.

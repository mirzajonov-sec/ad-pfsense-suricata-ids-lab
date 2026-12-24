# AD + pfSense + Suricata IDS Lab

A hands-on network security lab: Active Directory protected behind a pfSense firewall with network segmentation, and Suricata IDS detecting a real network scanning attack in real time.

**License:** MIT · **Purpose:** education & awareness only · **Suricata:** 7.0.8_1 · **Ruleset:** ET Open

> ⚠️ Educational and security-awareness purposes only. All activity analyzed here was generated in an isolated home lab (VirtualBox, Host-only network, no internet-facing systems). See [Legal & Ethical Use](#legal--ethical-use).

## Architecture

```
Kali Linux (attacker, WAN)
        │
        ▼
   pfSense Firewall
   ├── WAN (em0)
   └── LAN (em1) ── Suricata IDS enabled
        │
        ▼
Windows Server AD (protected, LAN)
```

| Component | Role | Address |
|---|---|---|
| pfSense | Firewall / IDS host | 192.168.56.104 |
| Windows Server AD | Protected server | 192.168.56.103 |
| Kali Linux | Attacker (scanning) | 192.168.56.1 |

## What was done

1. Installed pfSense inside VirtualBox and configured WAN/LAN interfaces
2. Connected the AD server to the LAN segment with a static IP and gateway configuration
3. Installed the Suricata IDS package on pfSense
4. Disabled hardware offloading (required for Suricata to inspect packets correctly)
5. Downloaded and enabled the ET Open (Emerging Threats Open) ruleset
6. Launched an nmap scan from Kali against the protected network
7. Confirmed the attack was detected in real time via Suricata Alerts

## Result

An `nmap -sS -A -p-` scan launched from Kali was successfully detected by Suricata:

- **Signature:** `ET SCAN Possible Nmap User-Agent Observed` (SID: 2024364)
- **Class:** Web Application Attack
- **Src → Dst:** 192.168.56.1 → 192.168.56.104:80
- `SURICATA ICMPv4 unknown code` and protocol-decode alerts were also logged

See [WRITEUP.md](WRITEUP.md) for the full technical breakdown.

## Screenshots

All screenshots are in the `screenshots/` folder, numbered in order (01-12).

## Legal & Ethical Use

This project was carried out entirely in an isolated home lab (VirtualBox Host-only network, no internet-facing systems). No real or unauthorized systems were targeted.

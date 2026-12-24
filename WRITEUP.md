# Writeup: AD + pfSense + Suricata IDS Lab

## Objective

Protect an Active Directory server behind a pfSense firewall using network segmentation, and use Suricata IDS to detect incoming network scanning attacks in real time.

## Environment

- **Virtualization:** Oracle VirtualBox, Host-only network (192.168.56.0/24)
- **Firewall/IDS:** pfSense Community Edition + Suricata 7.0.8_1
- **Protected server:** Windows Server (Active Directory)
- **Attacker machine:** Kali Linux

## Step-by-step process

### 1. Network topology and pfSense configuration
pfSense was configured with two interfaces: WAN (external/attacker side) and LAN (internal, protected AD side). The LAN interface was given a static IP (192.168.56.104/24), and a DHCP range was defined.

### 2. Connecting the AD server to the LAN
The AD server's network adapter was attached to the same Host-only network as pfSense's LAN interface. An initial gateway misconfiguration was identified (wrong NextHop in the routing table) and fixed using `New-NetRoute`. Connectivity between AD and pfSense was confirmed via `ping 192.168.56.104` (0% packet loss).

### 3. Installing Suricata IDS
The `pfSense-pkg-suricata` package was installed via **System → Package Manager**. The interface was initially set to WAN, and later also added on the LAN interface (since real traffic was actually passing through LAN).

### 4. Hardware Offloading issue
For Suricata to correctly inspect packets, three offloading settings (Checksum, TCP Segmentation, Large Receive) were disabled under **System → Advanced → Networking** — otherwise Suricata could misinterpret certain packets.

### 5. Ruleset configuration
The ET Open (Emerging Threats Open) ruleset was selected and downloaded via **Services → Suricata → Global Settings → Updates** (result: `success`). The following key rule categories were then enabled under **WAN/LAN Categories**:

- `emerging-attack_response.rules`
- `emerging-botcc.rules`
- `emerging-ciarmy.rules`
- `emerging-compromised.rules`
- `emerging-current_events.rules`
- `emerging-dos.rules`
- `emerging-exploit.rules`
- `emerging-exploit_kit.rules`

### 6. Testing — Nmap scan
Two scans were run from Kali:

```bash
nmap -sV 192.168.56.104              # First attempt — no alerts triggered
sudo nmap -sS -A -p- 192.168.56.104  # Second, more aggressive scan
```

**Problem:** The first scan produced no alerts. Root cause: Suricata was only enabled on the WAN interface, but the actual test traffic was passing through the LAN interface.

**Fix:** Suricata was added to the LAN interface and started there as well.

### 7. Successful detection
After re-scanning, dozens of entries appeared under **Services → Suricata → Alerts** (LAN instance):

| Time | Src | Dst | Signature |
|---|---|---|---|
| 10:03:48 | 192.168.56.1 | 192.168.56.104:80 | ET SCAN Possible Nmap User-Agent Observed (1:2024364) |
| 10:03:47 | 192.168.56.104 | 192.168.56.1 | SURICATA ICMPv4 unknown code (1:2200025) |

Over 1,000 alert entries were logged in total, the majority matching the "ET SCAN Possible Nmap User-Agent Observed" signature (Web Application Attack class, priority 1).

## Conclusion

- Network segmentation (pfSense WAN/LAN) was successfully implemented
- Suricata IDS detected a real attack (port scanning) once configured on the correct interface
- Key lesson learned: IDS placement matters — if it isn't watching the segment the traffic actually crosses, no alerts will ever fire, regardless of how good the ruleset is

## Next steps (ideas for further development)

- Switch Suricata to **Blocking Mode (IPS)** — automatically block, not just detect
- Add pfSense firewall rules to restrict allowed LAN↔WAN traffic
- Integrate Suricata logs with Splunk or another SIEM

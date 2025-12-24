# pfsense-suricata-lab# pfSense Firewall with Suricata IDS/IPS Lab

## Goal
Deploy pfSense as firewall with Suricata in Inline IPS mode for threat detection and blocking.

## Tools
- pfSense CE 2.7.2
- Suricata with ETOpen rules
- Inline IPS mode enabled

## Setup
- WAN: DHCP
- LAN: 192.168.1.1/24
- Suricata on WAN/LAN with IPS
- Test: EICAR file blocked (curl output shows redirect instead of download)

## Results
- Blocked test malicious file
- Screenshots show configuration and block evidence
<img width="1852" height="919" alt="Screenshot from 2025-12-24 18-26-33" src="https://github.com/user-attachments/assets/0f491a1d-757e-4a0a-ad32-cf8c3eec61e9" />

This demonstrates real-world IDS/IPS in a lab environment.

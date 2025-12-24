# pfsense-suricata-lab# pfSense Firewall with Suricata IDS/IPS Lab

## Goal
Deploy pfSense as firewall with Suricata in Inline IPS mode for threat detection and blocking.

## Tools
- pfSense CE 2.7.2
- Suricata with Emergimg Threats open (ET OPEN) rules
- Inline IPS mode enabled

## Setup
- WAN: DHCP (Internet-facing)
- LAN: 192.168.1.1/24 (internal-network)
- Suricata on WAN and LAN interfaces
- inline IPS mode enabled with automatic blocking
- Test performaed using EICAR test string via curl
- Malicious download attempt was blocked by suricata
- Browser/curl received redirect/block response instead of file 

## Results
- successfully blocked known malicious test payload 
- suricata alerts generated and traffic dropped in IPS mode
- screenshots provided for configuration and block evidence
<img width="1852" height="919" alt="Screenshot from 2025-12-24 18-26-33" src="https://github.com/user-attachments/assets/0f491a1d-757e-4a0a-ad32-cf8c3eec61e9" />

This project demonstrates hands-on experience with firewall deployment,
inline IDS/IPS configuration, rule management, and real-time threat prevention
in a simulated enterprise lab environment.

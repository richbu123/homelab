# Cybersecurity Homelab
 
A virtualized cybersecurity homelab built in VMware Workstation Pro on a 32GB RAM host machine. Designed to practice penetration testing, network administration, and defensive security in a realistic, segmented environment.
 
---
 
## Architecture Overview
 
```
Physical Host (VMware Workstation Pro)
│
├── pfSense VM ◄── Firewall / Router / DHCP / DNS / IDS
│         │
│    ┌────┴──────────────────────────────┐
│    │                                   │
│  VLAN 10 - Management       VLAN 20 - Targets        VLAN 30 - Servers
│  192.168.10.0/24            192.168.20.0/24           192.168.30.0/24
│    │                            │                          │
│  Kali Linux                 Metasploitable 2           Windows Server 2022
│                             WIN10-01 (domain)          Ubuntu Server
│                             WIN10-02 (standalone)      Wazuh SIEM
```
 
---
 
## Network Design
 
| VLAN | Subnet | Purpose | Key Machines |
|---|---|---|---|
| Management | 192.168.10.0/24 | Attack & admin | Kali Linux |
| Targets | 192.168.20.0/24 | Vulnerable machines | Metasploitable 2, WIN10-01, WIN10-02 |
| Servers | 192.168.30.0/24 | Infrastructure | DC01, Ubuntu, Wazuh |
 
### Firewall Rules Summary
 
- **Management → Targets:** Allow (Kali attacks targets)
- **Management → Servers:** Allow (Kali attacks/manages servers)
- **Targets → Management:** Block (targets can't reach Kali)
- **Targets → Servers:** Allow for domain join ports only
- **Targets → Internet:** Block (isolated by default)
- **Servers → Targets:** Block
- **Servers → Internet:** Block (toggle on for updates)
---
 
## Virtual Machines
 
### pfSense (Firewall/Router)
- **OS:** pfSense CE 2.8.1 (FreeBSD)
- **RAM:** 1GB | **Disk:** 20GB
- **Interfaces:** WAN (NAT), LAN (VMnet2), OPT1 (VMnet3), OPT2 (VMnet4)
- **Services:** DHCP, DNS, Suricata IDS
### Kali Linux (Attack Machine)
- **Network:** VMnet2 — Management VLAN
- **IP:** 192.168.10.100 (DHCP)
- **Purpose:** Penetration testing, enumeration, exploitation
### Metasploitable 2 (Vulnerable Target)
- **Network:** VMnet3 — Targets VLAN
- **IP:** 192.168.20.100 (DHCP)
- **Purpose:** Linux exploitation practice, web app attacks (DVWA, Mutillidae)
### Windows Server 2022 — DC01 (Domain Controller)
- **Network:** VMnet4 — Servers VLAN
- **IP:** 192.168.30.10 (Static)
- **RAM:** 4GB | **Disk:** 60GB
- **Services:** Active Directory, DNS, DHCP
- **Domain:** lab.local
### WIN10-01 (Domain Workstation)
- **Network:** VMnet3 — Targets VLAN
- **IP:** 192.168.20.x (DHCP)
- **RAM:** 4GB | **Disk:** 60GB
- **Purpose:** Domain-joined AD attack target, lateral movement practice
### WIN10-02 (Standalone Workstation)
- **Network:** VMnet3 — Targets VLAN
- **IP:** 192.168.20.x (DHCP)
- **RAM:** 4GB | **Disk:** 60GB
- **Purpose:** Non-domain rogue device simulation, local privilege escalation
---
 
## Active Directory Setup
 
- **Domain:** lab.local
- **Forest/Domain Functional Level:** Windows Server 2016
- **Domain Controller:** DC01 (192.168.30.10)
### Organizational Units
```
lab.local
├── Workstations
├── Servers
├── Lab Users
└── Admins
```
 
---
 
## Tools & Technologies
 
| Category | Tools |
|---|---|
| Firewall/Routing | pfSense, Suricata |
| Penetration Testing | Kali Linux, Nmap, Metasploit, Burp Suite |
| Active Directory | Windows Server 2022, BloodHound, Impacket |
| Monitoring | Wazuh SIEM |
| Virtualization | VMware Workstation Pro |
 
---
 
## Lab Goals
 
- [x] pfSense firewall with VLAN segmentation
- [x] Active Directory domain (lab.local)
- [x] Vulnerable target network (Metasploitable 2)
- [ ] Domain-joined workstation (WIN10-01)
- [ ] Ubuntu Server with hardened SSH and web services
- [ ] Wazuh SIEM with centralized logging
- [ ] Suricata IDS on pfSense
- [ ] Active Directory attack lab (BloodHound, Responder, Impacket)
- [ ] Full pentest report against AD lab
---
 
## Certifications In Progress
 
| Cert | Status |
|---|---|
| CompTIA Security+ | In Progress |
| eJPT | Planned |
| PNPT | Planned |
| OSCP | Year 2 Goal |
 
---
 
## Writeups
 
Coming soon — attack writeups and lab exercises will be documented here as the lab grows.
 
---
 
## Acknowledgements
 
Special thanks to **Carl Gray III (CISA, CPT, CEH)** for providing the foundational Kali Linux and Metasploitable setup that inspired this lab.
 
---
 
## Disclaimer
 
This lab is for educational purposes only. All attack techniques practiced here are performed in an isolated virtual environment against intentionally vulnerable machines.

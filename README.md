# Northbridge Savings & Finance — Network Security Upgrade

A defense-in-depth enterprise network security redesign, threat modeling assessment, and Cisco IOS hardening implementation transitioning **Northbridge Savings & Finance** from a flat, unsegmented network to a segmented, multi-tier architecture.

> **Module:** IE3122 – Network Security (Year 3, Semester 1 – 2026) | Sri Lanka Institute of Information Technology (SLIIT)  
> **My Role:** **Member A (Perimeter, Remote Access & Routing Security Specialist)** — `Peiris M. W. U. L. (IT24101541)`

---

## Architecture & Security Overview

Northbridge's legacy infrastructure operated with flat broadcast domains across 6 branch offices, shared VPN credentials without MFA, unauthenticated dynamic routing, and unprotected Layer 2 access ports. Our team engineered a **12-control Layered Security Plan** mapped across Preventive, Detective, Deterrent, Corrective, Recovery, and Compensating security functions.

### Key Architectural Pillars
* **3-Tier Hierarchical Segmentation:** Isolated security zones (Public DMZ, Core Banking Zone, Branch LANs, Management, Guest Wi-Fi, and Payment Partner DMZ) enforced via 802.1Q VLANs and Zone-Based Policy Firewalls (ZBF).
* **Zero-Trust Remote Access & Centralized AAA:** Replaced shared PSK VPNs with Cisco Secure Client and Push MFA, backed by Cisco ISE (TACACS+ for granular per-command CLI authorization, RADIUS for 802.1X port access).
* **Perimeter & Routing Integrity:** Stateless extended ingress ACLs with RFC 1918 anti-spoofing rules paired with cryptographic MD5 neighbor authentication for EIGRP and OSPF.
* **Layer 2 Access & Topology Hardening:** DHCP Snooping, Dynamic ARP Inspection (DAI), Sticky MAC Port Security, BPDU Guard, Root Guard, DTP disablement (`switchport nonegotiate`), and Native VLAN isolation (`VLAN 999`).

---

## My Contributions (Member A — Perimeter, Remote Access & Routing Specialist)

### 1. Threat Modeling & Risk Analysis
Engineered formal `Asset → Vulnerability → Threat → Exploit → Attack → Impact → Risk` chains for two High-Risk perimeter attack vectors:
* **Threat A1 — External Remote Access Compromise via Shared VPN Credentials:** Addressed single-account credential sharing and lack of MFA by designing an individual certificate / Active Directory + Push MFA remote access model.
* **Threat A2 — Direct Exploitation of Public-Facing Web Portal & Mobile App Endpoints:** Mitigated Layer 7 application attacks (SQLi, RCE) by combining perimeter ingress ACLs with Zone-Based Firewalls and inline Next-Generation IPS (Cisco Firepower).

### 2. Cisco Packet Tracer Hardening Implementations
Implemented, tested, and verified two Cisco IOS router hardening configurations using a strict **command-then-verify** methodology:

| Control ID | Implementation | Target Interface / Process | Key Security Mechanisms |
| :--- | :--- | :--- | :--- |
| **A1** | **Perimeter Inbound ACL** (`PERIMETER_INBOUND_ACL`) | `R1` (`GigabitEthernet0/0` Inbound) | Least-privilege filtering permitting only HTTPS (`TCP 443`) to web host `192.168.1.10` and IPsec/SSL VPN (`UDP 500/4500/443`); blocks inbound RFC 1918 spoofed source ranges (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`) with explicit `deny ip any any`. |
| **A2** | **EIGRP MD5 Authentication & Key Chains** | `R1` & `R2` (`EIGRP AS 10`, `GigabitEthernet0/1`) | Configured `EIGRP_KEYCHAIN` with MD5 cryptographic neighbor authentication (`ip authentication mode eigrp 10 md5`) and `passive-interface GigabitEthernet0/0` to block rogue router adjacencies and route injection. |

### 3. Enterprise Technology Evaluation & Synthesis
Authored candidate architecture proposals across **VPN, AAA, Network Segmentation, and IDS/IPS**, and led the group's head-to-head comparative evaluation for **Secure Remote Access (VPN)** and **Zone-Based Firewall Architecture**.

---

## Repository Contents

* [`docs/IE3122-Network-Security-Final-Report.pdf`](docs/IE3122-Network-Security-Final-Report.pdf) — Complete 65-page technical report, threat matrices, dual-axis control grid, and Packet Tracer verification screenshots.
* [`configs/member-a-perimeter-routing/`](configs/member-a-perimeter-routing/) — Plain-text Cisco IOS configuration scripts for Perimeter ACLs and EIGRP MD5 authentication.
* [`configs/`](configs/) — Full team hardening scripts covering Switch Port Security, DHCP Snooping, DAI, STP Root/BPDU Guard, Trunk Lockdown, Router AAA/SSH, and OSPF MD5 authentication.

---

## Tools & Technologies
* **Simulation & CLI:** Cisco Packet Tracer, Cisco IOS (2911 Routers, 2960-24TT Switches)
* **Security Protocols & Controls:** Extended ACLs, Zone-Based Firewalls (ZBF), EIGRP/OSPF MD5 Auth, TACACS+/RADIUS (Cisco ISE), IPsec IKEv2 / SSL VPN, DHCP Snooping, DAI, STP BPDU/Root Guard

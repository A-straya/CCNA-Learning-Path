
---
 <div align="center">

# CCNA LEARNING PATH

### Cisco Networking · CCNA 200-301 · Enterprise Infrastructure

**A hands-on journey from networking fundamentals to enterprise network engineering.**

[![Cisco](https://img.shields.io/badge/Cisco-CCNA%20200--301-049FD9?style=flat-square&logo=cisco&logoColor=white)](https://www.cisco.com/site/us/en/learn/training-certifications/certifications/enterprise/ccna/index.html)
[![Labs](https://img.shields.io/badge/Labs-36-1F6FEB?style=flat-square)](#-lab-index)
[![Tools](https://img.shields.io/badge/Tools-Packet%20Tracer%20%7C%20GNS3-30363D?style=flat-square)](#-tools--technologies)
[![Status](https://img.shields.io/badge/Status-Active-238636?style=flat-square)](#-learning-progress)

[**Explore the Labs**](#-lab-index) · [**View the Roadmap**](#-learning-roadmap) · [**Enterprise Projects**](#-enterprise-projects)

</div>

---

## 01 — About the Project

CCNA Learning Path is a structured, hands-on Cisco networking study repository documenting my progression through networking fundamentals, switching, routing, network services, security, and automation.

The project combines certification-oriented learning with practical network engineering exercises. Each lab focuses on understanding a networking concept, implementing it in a simulated environment, verifying its behavior, and documenting the results.

**The objective is not simply to memorize Cisco commands, but to understand how networks operate, how they are designed, and how to troubleshoot them.**

### Project Objectives

- Build a strong foundation in networking concepts and protocols.
- Develop practical Cisco IOS configuration skills.
- Understand switching, routing, and network infrastructure.
- Implement network security and access control mechanisms.
- Explore network automation and programmability.
- Design and document realistic enterprise network scenarios.

---

## 02 — Learning Roadmap

The learning path is organized around the six official domains of the Cisco CCNA 200-301 certification blueprint.

<div align="center">

<img src="assets/roadmap.svg" alt="CCNA Learning Roadmap" width="100%"/>

</div>

| Domain | Exam Weight | Labs | Focus |
|:---|:---:|:---:|:---|
| 01. Network Fundamentals | 20% | 01–05 | Networking concepts, models, addressing and protocols |
| 02. Network Access | 20% | 06–13 | Switching, VLANs, STP, EtherChannel and WLAN |
| 03. IP Connectivity | 25% | 14–20 | Routing, static routes and OSPF |
| 04. IP Services | 10% | 21–27 | DHCP, DNS, NAT, NTP, SNMP and QoS |
| 05. Security Fundamentals | 15% | 28–32 | ACLs, secure access, AAA and VPN concepts |
| 06. Automation & Programmability | 10% | 33–36 | Python, APIs, automation and SDN |

> **Note:** The roadmap follows the six-domain structure of the CCNA exam. Some labs cover supplementary and advanced technologies beyond the official examination objectives.

---

## 03 — Lab Index

A collection of 36 practical labs organized by networking domain.

Each lab is intended to include technical notes, topology diagrams, device configurations, verification commands, and a command reference.

**Lab link placeholders are provided below and will be populated as the corresponding lab documentation is published.**

### 01. Network Fundamentals

<sub>FOUNDATION · LABS 01–05</sub>

| ID | Topic / Technology | Lab Documentation |
|:---:|:---|:---|
| 01 | IPv4 Addressing & Subnetting | Add lab link |
| 02 | IPv6 Addressing Fundamentals | Add lab link |
| 03 | Cabling, Duplex & Interface Troubleshooting | Add lab link |
| 04 | Ethernet Switching Concepts — MAC Tables, Collision & Broadcast Domains | Add lab link |
| 05 | TCP vs UDP & Traffic Analysis with Wireshark | Add lab link |

**Core concepts:** OSI and TCP/IP models, Ethernet, IPv4, IPv6, subnetting, transport protocols, and network troubleshooting.

### 02. Network Access

<sub>SWITCHING · LABS 06–13</sub>

| ID | Topic / Technology | Lab Documentation |
|:---:|:---|:---|
| 06 | VLANs & VLAN Trunking — 802.1Q | Add lab link |
| 07 | Inter-VLAN Routing — Router-on-a-Stick | Add lab link |
| 08 | Inter-VLAN Routing — Layer 3 Switch & SVIs | Add lab link |
| 09 | Spanning Tree Protocol — STP | Add lab link |
| 10 | Rapid PVST+ / RSTP | Add lab link |
| 11 | EtherChannel — LACP & PAgP | Add lab link |
| 12 | Switch Port Security | Add lab link |
| 13 | Wireless Networking — WLC, SSID & WPA2 | Add lab link |

**Core concepts:** VLAN segmentation, trunking, inter-VLAN communication, loop prevention, link aggregation, switch security, and wireless networking.

### 03. IP Connectivity

<sub>ROUTING · LABS 14–20</sub>

| ID | Topic / Technology | Lab Documentation |
|:---:|:---|:---|
| 14 | Static Routing | Add lab link |
| 15 | Default Routing & Floating Static Routes | Add lab link |
| 16 | RIP — Routing Information Protocol | Add lab link |
| 17 | OSPF — Single-Area Configuration | Add lab link |
| 18 | OSPF — Multi-Area Architecture | Add lab link |
| 19 | EIGRP — Enhanced Interior Gateway Routing Protocol | Add lab link |
| 20 | First Hop Redundancy — HSRP / VRRP / GLBP | Add lab link |

**Core concepts:** Routing tables, static routing, next-hop selection, OSPF, route verification, and troubleshooting.

**Supplementary topics:** RIP, EIGRP, multi-area OSPF, and FHRP provide additional routing and enterprise networking knowledge beyond the core CCNA objectives.

### 04. IP Services

<sub>NETWORK SERVICES · LABS 21–27</sub>

| ID | Topic / Technology | Lab Documentation |
|:---:|:---|:---|
| 21 | DHCP — DORA Process & DHCP Relay | Add lab link |
| 22 | DHCPv6 & SLAAC | Add lab link |
| 23 | DNS — Domain Name System | Add lab link |
| 24 | NAT / PAT — Network Address Translation | Add lab link |
| 25 | NTP — Network Time Protocol | Add lab link |
| 26 | SNMP & Syslog — Network Monitoring | Add lab link |
| 27 | QoS — Quality of Service | Add lab link |

**Core concepts:** Address assignment, name resolution, address translation, time synchronization, network monitoring, and traffic prioritization.

### 05. Security Fundamentals

<sub>NETWORK SECURITY · LABS 28–32</sub>

| ID | Topic / Technology | Lab Documentation |
|:---:|:---|:---|
| 28 | Standard & Extended Access Control Lists | Add lab link |
| 29 | SSH & Secure Remote Device Access | Add lab link |
| 30 | AAA — RADIUS & TACACS+ | Add lab link |
| 31 | Site-to-Site VPN — IPsec | Add lab link |
| 32 | GRE Tunneling | Add lab link |

**Core concepts:** Access control, traffic filtering, secure device management, authentication, and VPN fundamentals.

**Supplementary topics:** Detailed AAA implementations and GRE tunneling extend the security and WAN knowledge developed through the CCNA curriculum.

### 06. Automation & Programmability

<sub>NETWORK AUTOMATION · LABS 33–36</sub>

| ID | Topic / Technology | Lab Documentation |
|:---:|:---|:---|
| 33 | Network Automation with Python & Netmiko | Add lab link |
| 34 | Ansible for Network Configuration Management | Add lab link |
| 35 | REST APIs / RESTCONF / NETCONF | Add lab link |
| 36 | SDN & Controller-Based Networking | Add lab link |

**Core concepts:** Network programmability, APIs, JSON, controller-based architecture, and network automation.

**Supplementary tools:** Ansible and Netmiko provide additional practical automation experience.

---

## 04 — Learning Progress

Progress is tracked through completed and documented labs.

| Metric | Progress |
|:---|:---:|
| Total Labs | 36 |
| Completed | Update as labs are verified |
| In Progress | Update regularly |
| Planned | Remaining labs |

**Lab status definitions:**

- `COMPLETED` — Configuration, verification, and documentation are finished.
- `IN PROGRESS` — Lab development or testing is ongoing.
- `PLANNED` — Lab is scheduled but not yet completed.

> Progress should reflect verified work, not simply completed reading or configuration attempts.

---

## 05 — Lab Documentation Standard

Each lab follows a consistent technical documentation structure.

```text
labXX/
│
├── README.md
│
├── notes.md
│
├── topology/
│   └── topology.pkt
│
├── configs/
│   ├── R1.cfg
│   └── SW1.cfg
│
├── screenshots/
│   ├── topology.png
│   └── verification.png
│
└── cheatsheet.md
```

### Documentation Requirements

| Section | Description |
|:---|:---|
| Objective | Learning goals and expected outcomes |
| Scenario | Realistic networking problem or requirement |
| Topology | Logical and physical network design |
| IP Addressing | Subnets, interfaces, and addressing table |
| Configuration | Cisco IOS commands and explanations |
| Verification | Relevant `show` commands and connectivity tests |
| Troubleshooting | Identified issues and their resolutions |
| Results | Screenshots and successful test evidence |
| Key Takeaways | Technical conclusions and lessons learned |

---

## 06 — Enterprise Projects

Beyond individual certification labs, this repository will also include integrated networking projects demonstrating practical enterprise infrastructure design.

| Project | Description | Status |
|:---|:---|:---:|
| Campus Network | VLAN segmentation, multilayer switching, OSPF, STP, DHCP and ACLs | Planned |
| Enterprise Branch Network | HQ and branch connectivity, routing, WAN and redundancy | Planned |
| Enterprise Network Security | Network segmentation, access control, monitoring and security | Planned |

Each project will include its own requirements, topology, addressing plan, configurations, verification procedures, and technical documentation.

---

## 07 — Tools & Technologies

### Network Simulation & Analysis

- Cisco Packet Tracer
- GNS3
- Wireshark

### Networking Technologies

- Cisco IOS
- Ethernet and TCP/IP
- IPv4 and IPv6
- VLANs and 802.1Q
- STP / RSTP
- EtherChannel
- Static Routing and OSPF
- DHCP, DNS and NAT
- ACLs and VPN concepts

### Automation & Programmability

- Python
- Netmiko
- Ansible
- REST APIs
- JSON
- NETCONF / RESTCONF

---

## 08 — Learning Resources

- [Cisco Networking Academy](https://www.netacad.com/)
- [Cisco Skills for All](https://skillsforall.com/)
- [Cisco CCNA Certification](https://www.cisco.com/site/us/en/learn/training-certifications/certifications/enterprise/ccna/index.html)
- [Cisco Packet Tracer](https://www.netacad.com/cisco-packet-tracer)
- [Cisco Configuration Guides](https://www.cisco.com/c/en/us/support/index.html)

---

## 09 — Project Disclaimer

This repository is an independent educational project created for personal learning, practical experimentation, and professional development.

Cisco, Cisco IOS, and CCNA are trademarks of Cisco Systems, Inc. This repository is not affiliated with, endorsed by, or sponsored by Cisco.

All network configurations and simulations are intended for educational purposes.

---

<div align="center">

**CCNA LEARNING PATH**

*Understand. Configure. Verify. Troubleshoot.*

Maintained by **A-straya**

[GitHub Profile](https://github.com/A-straya) · [Repository](https://github.com/A-straya/CCNA-Learning-Path)

</div>
📡 Personal study repo · Cisco 200-301 CCNA · not affiliated with Cisco Systems
Maintained by **A-straya**

<div align="center">

### ⭐ If you enjoy networking, feel free to explore the labs and follow my learning journey.

</div>

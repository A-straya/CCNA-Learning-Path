
[![CCNA Learning Path](assets/banner.svg)](assets/banner.svg)

![exam](https://img.shields.io/badge/EXAM-200--301-00e5ff?style=for-the-badge&labelColor=010b0e)
![labs](https://img.shields.io/badge/FORMAT-NUMBERED%20LABS-00ffb0?style=for-the-badge&labelColor=010b0e)
![platform](https://img.shields.io/badge/TOOLS-Packet%20Tracer%20%2B%20GNS3-ffb703?style=for-the-badge&labelColor=010b0e)
![operator](https://img.shields.io/badge/OPERATOR-A--straya-00ffb0?style=for-the-badge&labelColor=010b0e)

### Cisco CCNA (200-301) study notes, labs, and configs

A collection of hands-on labs covering the protocols and technologies tested on the **CCNA 200-301** exam. Each lab is self-contained — notes, topology file, configs, and a command cheatsheet — and numbered sequentially regardless of which exam domain it falls under.

---

## `0x00` — Overview

| | |
|---|---|
| **Target certification** | Cisco Certified Network Associate — exam 200-301 |
| **Tools used** | Cisco Packet Tracer, GNS3 |
| **Structure** | One numbered folder per lab (`lab01`, `lab02`, ...) |
| **Content per lab** | Notes, topology file, saved configs, cheatsheet |

---

## `0x01` — Roadmap

[![CCNA 200-301 roadmap](assets/roadmap.svg)](assets/roadmap.svg)

The six official exam domains and their weighting on the 200-301 blueprint.

---

## `0x02` — Lab Index
### Network Fundamentals
| Lab | Topic / Protocol | Lab Name / Link |
|---|---|---|
| lab01 | IP addressing & subnetting (IPv4) |![link](https://github.com/A-straya/CCNA-Lab-01-IPAdressing-SubnettingIPV4)|
| lab02 | IPv6 addressing fundamentals | — |
| lab03 | Cabling, duplex & interface troubleshooting | — |
| lab04 | Switching concepts (MAC table, collision/broadcast domains) | — |
| lab05 | TCP vs UDP, basic traffic capture (Wireshark) | — |

### Network Access
| Lab | Topic / Protocol | Lab Name / Link |
|---|---|---|
| lab06 | VLANs & VLAN trunking (802.1Q) | — |
| lab07 | Inter-VLAN routing — Router-on-a-Stick | — |
| lab08 | Inter-VLAN routing — Layer 3 switch (SVI) | — |
| lab09 | Spanning Tree Protocol (STP) | — |
| lab10 | Rapid PVST+ / RSTP | — |
| lab11 | EtherChannel — LACP & PAgP | — |
| lab12 | Port Security | — |
| lab13 | Wireless basics — WLC, SSID, WPA2 | — |

### IP Connectivity
| Lab | Topic / Protocol | Lab Name / Link |
|---|---|---|
| lab14 | Static routing | — |
| lab15 | Default routing & floating static routes | — |
| lab16 | RIP (legacy, for exam familiarity) | — |
| lab17 | OSPF — single area | — |
| lab18 | OSPF — multi-area | — |
| lab19 | EIGRP | — |
| lab20 | First Hop Redundancy — HSRP / VRRP / GLBP | — |

### IP Services
| Lab | Topic / Protocol | Lab Name / Link |
|---|---|---|
| lab21 | DHCP (DORA process, relay/IP helper) | — |
| lab22 | DHCPv6 / SLAAC | — |
| lab23 | DNS | — |
| lab24 | NAT / PAT | — |
| lab25 | NTP | — |
| lab26 | SNMP & Syslog | — |
| lab27 | QoS basics (classification, marking) | — |

### Security Fundamentals
| Lab | Topic / Protocol | Lab Name / Link |
|---|---|---|
| lab28 | Standard & Extended ACLs | — |
| lab29 | SSH / Telnet secure remote access | — |
| lab30 | AAA — RADIUS & TACACS+ | — |
| lab31 | Site-to-site VPN (IPsec) | — |
| lab32 | GRE tunneling | — |

### Automation & Programmability
| Lab | Topic / Protocol | Lab Name / Link |
|---|---|---|
| lab33 | Network automation with Python (Netmiko) | — |
| lab34 | Ansible for network config management | — |
| lab35 | REST APIs / RESTCONF / NETCONF | — |
| lab36 | SDN concepts (Cisco DNA Center / APIC-EM overview) | — |

> More labs get appended to the bottom of each section — numbering stays sequential across the whole repo, not per domain.

---

## `0x03` — Lab Folder Template

```
labXX/
├── notes.md              ← condensed theory notes, exam-focused
├── topology.pkt / .gns3   ← Packet Tracer or GNS3 topology file
├── configs/                ← saved running-configs from the lab
└── cheatsheet.md            ← quick-reference commands for that protocol
```

---

## `0x04` — Repo Structure

```
CCNA-Learning-Path/
├── README.md
├── assets/           ← banner.svg, roadmap.svg
├── lab01/
├── lab02/
├── ...
└── lab36/
```

---

📡 Personal study repo · Cisco 200-301 CCNA · not affiliated with Cisco Systems
Maintained by **A-straya**

```

---

📡 Personal study repo · Cisco 200-301 CCNA · not affiliated with Cisco Systems
Maintained by **A-straya**

<div align="center">

### ⭐ If you enjoy networking, feel free to explore the labs and follow my learning journey.

</div>

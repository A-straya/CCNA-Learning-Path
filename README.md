[![CCNA Learning Path](assets/banner.svg)](assets/banner.svg)

![status](https://img.shields.io/badge/STATUS-IN%20PROGRESS-00ffb0?style=for-the-badge&labelColor=010b0e)
![exam](https://img.shields.io/badge/EXAM-200--301-00e5ff?style=for-the-badge&labelColor=010b0e)
![mode](https://img.shields.io/badge/MODE-FULL%20SEND-0078d4?style=for-the-badge&labelColor=010b0e)
![platform](https://img.shields.io/badge/LABS-Packet%20Tracer%20%2B%20GNS3-ffb703?style=for-the-badge&labelColor=010b0e)
![operator](https://img.shields.io/badge/OPERATOR-A--straya-00ffb0?style=for-the-badge&labelColor=010b0e)

### `root@study:~# ./roadmap.sh --exam=200-301 --mode=full-send`

*Personal study notes, labs, and configs for the Cisco Certified Network Associate (200-301) exam — one domain at a time, fully documented as I go.*

```
+ [BOOT]    Network Fundamentals ...................... IN PROGRESS
+ [BOOT]    Network Access ............................ QUEUED
+ [BOOT]    IP Connectivity .......................... QUEUED
+ [BOOT]    IP Services ............................... QUEUED
+ [BOOT]    Security Fundamentals .................... QUEUED
+ [BOOT]    Automation & Programmability .............. QUEUED
! [NOTE]    Not affiliated with or endorsed by Cisco Systems
```

---

## `0x00` — Briefing

This repo is my working notes and lab repository while studying for the **CCNA 200-301** exam. Every domain gets its own folder with notes, Packet Tracer / GNS3 labs, config snippets, and a running checklist of what's actually done vs. still queued — no "I'll organize it later."

| | |
|---|---|
| **Target certification** | Cisco Certified Network Associate — exam 200-301 |
| **Study tools** | Cisco Packet Tracer, GNS3, personal notes |
| **Structure** | One folder per exam domain, weighted by official exam blueprint |
| **Goal** | Pass 200-301, with a public, reusable set of notes and labs |

---

## `0x01` — Roadmap

[![CCNA 200-301 roadmap](assets/roadmap.svg)](assets/roadmap.svg)

The six official exam domains, in the order I'm tackling them, weighted by Cisco's published exam blueprint.

---

## `0x02` — Domain Progress Tracker

| Domain | Weight | Status | Covers labs |
|---|---|---|---|
| 1. Network Fundamentals | 20% | 🟡 In Progress | lab01 – lab05 |
| 2. Network Access | 20% | ⚪ Queued | lab06 – lab13 |
| 3. IP Connectivity | 25% | ⚪ Queued | lab14 – lab20 |
| 4. IP Services | 10% | ⚪ Queued | lab21 – lab27 |
| 5. Security Fundamentals | 15% | ⚪ Queued | lab28 – lab32 |
| 6. Automation & Programmability | 10% | ⚪ Queued | lab33 – lab36 |

> Legend: 🟢 Done &nbsp;·&nbsp; 🟡 In Progress &nbsp;·&nbsp; ⚪ Queued

---

## `0x03` — Full Lab Index (by protocol/technology)

Every lab gets its own numbered folder (`lab01/`, `lab02/`, ...) regardless of which domain it belongs to — this list will keep growing as new labs get added.

> **How to fill this in:** once a lab has its own repo/folder, replace the blank in that row's **Lab Name / Link** column with `[Your Lab Title](link-to-repo-or-folder)`. Leave it as `—` until then so it's obvious what's still open.

### Network Fundamentals
| Lab | Topic / Protocol | Lab Name / Link |
|---|---|---|
| lab01 | IP addressing & subnetting (IPv4) | — |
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

> More labs get appended to the bottom of each section as I go — numbering stays sequential across the whole repo, not per domain.

---

## `0x04` — What's Inside Each Lab Folder

```
labXX/
├── notes.md              ← condensed theory notes, exam-focused
├── topology.pkt / .gns3   ← Packet Tracer or GNS3 topology file
├── configs/                ← saved running-configs from the lab
└── cheatsheet.md            ← quick-reference commands for that protocol
```

---

## `0x05` — Why This Repo Exists

Most CCNA prep disappears into private notebooks and scattered PDFs. This repo keeps everything in one place, version-controlled, and public — partly so I can track my own progress honestly, and partly so the labs are reusable for anyone else working through the same material.

---

## `0x06` — Repo Structure

```
CCNA-Learning-Path/
├── README.md
├── assets/           ← banner.svg, roadmap.svg
├── lab01/            ← IP addressing & subnetting
├── lab02/            ← IPv6 addressing fundamentals
├── lab03/            ← Cabling, duplex & interface troubleshooting
├── ...
├── lab36/            ← SDN concepts (Cisco DNA Center / APIC-EM overview)
└── (more labs appended as I progress)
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


<p align="center">
  <img src="assets/banner.svg" alt="CCNA Learning Path: from the first cable to the whole company" width="100%">
</p>

<p align="center">
  <strong>A hands-on Cisco networking path. 24 labs and 4 projects, built in 28 days.by Aya Hathout</strong>
</p>

<p align="center">
  <img src="assets/stats.svg" alt="24 labs, 4 projects, 28 days, 6 exam domains" width="100%">
</p>

<p align="center">
  <img src="assets/tool_packettracer.svg" alt="Packet Tracer" height="27">
  <img src="assets/tool_gns3.svg" alt="GNS3" height="27">
  <img src="assets/tool_ios.svg" alt="Cisco IOS" height="27">
  <img src="assets/tool_wireshark.svg" alt="Wireshark" height="27">
  <img src="assets/tool_python.svg" alt="Python" height="27">
  <img src="assets/tool_git.svg" alt="Git and Markdown" height="27">
</p>

<p align="center"><img src="assets/divider_stars.svg" alt="" width="100%"></p>

## Overview

This repository documents my practical path to the **Cisco CCNA 200-301**. It is built to be finished: one lab a day, one project a week, about **66 hours** in total (roughly 2 to 2.5 hours a day).

Every lab is a small repository of its own with the same structure: objective, topology, addressing, configs, verification, troubleshooting and takeaways. The weekly projects join the labs into a real network, and the project days double as catch-up days if a lab runs over.

## The Route

<p align="center">
  <img src="assets/roadmap.svg" alt="Roadmap: 28 days in 4 weeks" width="100%">
</p>

## Weekly Plan

<p align="center">
  <img src="assets/week_1.svg" alt="Week 1: FOUNDATIONS" width="100%">
</p>

| | Day | Lab | What you prove | Tool | Time | Docs |
|:-:|:-:|---|---|---|:-:|:-:|
| <img src="assets/status_done.svg" height="20" alt="done"> | 01 | **01 · IPv4 Addressing & Subnetting** | subnet a /24 into VLSM networks | Packet Tracer | 2 h | [Open](https://github.com/A-straya/CCNA-Lab-01-IPAdressing-SubnettingIPV4) |
| <img src="assets/status_done.svg" height="20" alt="done"> | 02 | **02 · IPv6 Addressing Fundamentals** | dual-stack hosts, link-local, global unicast | Packet Tracer | 2 h | [Open](https://github.com/A-straya/CCNA-Lab-02-IPv6-addressing-fundamentals) |
| <img src="assets/status_done.svg" height="20" alt="done"> | 03 | **03 · Cabling, Duplex & Interface Troubleshooting** | find and fix a broken link | Packet Tracer | 1.5 h | [Open](https://github.com/A-straya/CCNA-Lab-03-Cabling-duplex-interface-troubleshooting) |
| <img src="assets/status_done.svg" height="20" alt="done"> | 04 | **04 · Switching: MAC Table & Domains** | read the MAC table, spot collision vs broadcast domains | Packet Tracer | 1.5 h | [Open](https://github.com/A-straya/CCNA-Lab-04-Switching-Concepts-MAC-Address-Table-Domains) |
| <img src="assets/status_progress.svg" height="20" alt="progress"> | 05 | **05 · TCP vs UDP & Wireshark Capture** | capture a handshake and a DNS query | Wireshark | 2 h | — |
| <img src="assets/status_planned.svg" height="20" alt="planned"> | 06 | **06 · VLANs & 802.1Q Trunking** | segment a switch, trunk it, prove isolation | Packet Tracer | 2 h | — |
| <img src="assets/status_planned.svg" height="20" alt="planned"> | 07 | **★ Project A · Small Office Network** | subnet a /24, split into VLANs, trunk it, prove it. | Packet Tracer | 3 h | — |

<p align="center">
  <img src="assets/week_2.svg" alt="Week 2: SWITCHING &amp; ROUTING" width="100%">
</p>

| | Day | Lab | What you prove | Tool | Time | Docs |
|:-:|:-:|---|---|---|:-:|:-:|
| <img src="assets/status_planned.svg" height="20" alt="planned"> | 08 | **07 · Inter-VLAN Routing: Router-on-a-Stick** | route between VLANs on one link | Packet Tracer | 2 h | — |
| <img src="assets/status_planned.svg" height="20" alt="planned"> | 09 | **08 · Spanning Tree: STP & Rapid PVST+** | pick the root, add PortFast and BPDU Guard | Packet Tracer | 2.5 h | — |
| <img src="assets/status_planned.svg" height="20" alt="planned"> | 10 | **09 · EtherChannel: LACP** | bundle links, survive a cable pull | Packet Tracer | 2 h | — |
| <img src="assets/status_planned.svg" height="20" alt="planned"> | 11 | **10 · Static, Default & Floating Routes** | manual routing with a backup path | Packet Tracer | 2.5 h | — |
| <img src="assets/status_planned.svg" height="20" alt="planned"> | 12 | **11 · OSPF: Single Area** | neighbours, router-id, passive interfaces | Packet Tracer | 2.5 h | — |
| <img src="assets/status_planned.svg" height="20" alt="planned"> | 13 | **12 · OSPF: Multi-Area** | ABRs, DR/BDR election, route summaries | Packet Tracer | 3 h | — |
| <img src="assets/status_planned.svg" height="20" alt="planned"> | 14 | **★ Project B · Campus Network** | multi-VLAN access, redundant uplinks, OSPF core. | Packet Tracer | 3.5 h | — |

<p align="center">
  <img src="assets/week_3.svg" alt="Week 3: SERVICES &amp; WIRELESS" width="100%">
</p>

| | Day | Lab | What you prove | Tool | Time | Docs |
|:-:|:-:|---|---|---|:-:|:-:|
| <img src="assets/status_planned.svg" height="20" alt="planned"> | 15 | **13 · FHRP: HSRP** | a default gateway that never goes down | Packet Tracer | 2.5 h | — |
| <img src="assets/status_planned.svg" height="20" alt="planned"> | 16 | **14 · DHCP: DORA, Pools & Relay** | automatic addressing across VLANs | Packet Tracer | 2 h | — |
| <img src="assets/status_planned.svg" height="20" alt="planned"> | 17 | **15 · DNS & Name Resolution** | a DNS server, records, nslookup | Packet Tracer | 1.5 h | — |
| <img src="assets/status_planned.svg" height="20" alt="planned"> | 18 | **16 · NAT & PAT** | share one public IP with a whole LAN | Packet Tracer | 2.5 h | — |
| <img src="assets/status_planned.svg" height="20" alt="planned"> | 19 | **17 · NTP, Syslog & SNMP** | one clock, central logs, basic monitoring | Packet Tracer | 2 h | — |
| <img src="assets/status_planned.svg" height="20" alt="planned"> | 20 | **18 · Wireless: WLC, SSID & WPA2** | a secured WLAN on a controller | Packet Tracer | 2 h | — |
| <img src="assets/status_planned.svg" height="20" alt="planned"> | 21 | **★ Project C · Enterprise Branch** | branch + HQ: DHCP, NAT, HSRP and a monitored edge. | Packet Tracer | 3.5 h | — |

<p align="center">
  <img src="assets/week_4.svg" alt="Week 4: SECURITY &amp; AUTOMATION" width="100%">
</p>

| | Day | Lab | What you prove | Tool | Time | Docs |
|:-:|:-:|---|---|---|:-:|:-:|
| <img src="assets/status_planned.svg" height="20" alt="planned"> | 22 | **19 · Port Security & DHCP Snooping** | lock ports to known devices, block rogue DHCP | Packet Tracer | 2 h | — |
| <img src="assets/status_planned.svg" height="20" alt="planned"> | 23 | **20 · Standard & Extended ACLs** | permit, deny, and prove it with tests | Packet Tracer | 2.5 h | — |
| <img src="assets/status_planned.svg" height="20" alt="planned"> | 24 | **21 · Secure Access & AAA: SSH, Local AAA** | kill Telnet, log in with SSH and AAA | Packet Tracer | 2 h | — |
| <img src="assets/status_planned.svg" height="20" alt="planned"> | 25 | **22 · GRE & Site-to-Site IPsec VPN** | join two sites through a tunnel | Packet Tracer | 3 h | — |
| <img src="assets/status_planned.svg" height="20" alt="planned"> | 26 | **23 · Python Network Automation: Netmiko** | push a config to many devices with a script | GNS3 + Python | 2.5 h | — |
| <img src="assets/status_planned.svg" height="20" alt="planned"> | 27 | **24 · REST APIs, RESTCONF/NETCONF & SDN** | call a network API, read JSON, explain SDN | Postman + DevNet | 2 h | — |
| <img src="assets/status_planned.svg" height="20" alt="planned"> | 28 | **★ Project D · Secure Enterprise** | harden it all: ACLs, SSH, VPN. then a mock exam. | Packet Tracer | 4 h | — |

<p align="center"><img src="assets/divider_stars.svg" alt="" width="100%"></p>

## Projects

<p align="center">
  <img src="assets/projects.svg" alt="Four projects: small office, campus, enterprise branch, secure enterprise" width="100%">
</p>

## Lab Format

<p align="center">
  <img src="assets/lab_template.svg" alt="Every lab follows seven steps" width="100%">
</p>

```text
CCNA-Learning-Path/
│
├── assets/                 # banner, roadmap, badges
├── labs/
│   ├── lab01-ipv4-subnetting/
│   ├── lab02-ipv6-fundamentals/
│   └── ...                 # one folder per lab, 01 to 24
├── projects/
│   ├── a-small-office/
│   ├── b-campus-network/
│   ├── c-enterprise-branch/
│   └── d-secure-enterprise/
└── README.md
```

```text
labXX-topic-name/
├── README.md               # the seven steps
├── topology/topology.png
├── configs/                # one text file per device
├── screenshots/            # proof: pings, show commands
└── notes/commands.md       # the commands worth remembering
```

A lab is **done** when:

- [ ] the topology works and the verification output is saved
- [ ] the configs of every device are in `configs/`
- [ ] one thing was deliberately broken and fixed, and written down
- [ ] the takeaways fit on one screen

## What Changed From the 36-Lab Plan

| Before | Now |
|---|---|
| RIP, EIGRP | Dropped. Legacy, and not on the CCNA 200-301 blueprint |
| STP + Rapid PVST+ (two labs) | **Lab 08** |
| Static routes + floating routes | **Lab 10** |
| NTP + SNMP & Syslog | **Lab 17** |
| Port security (+ DHCP Snooping) | **Lab 19** |
| SSH & Telnet + AAA | **Lab 21** |
| GRE + site-to-site IPsec | **Lab 22** |
| REST/RESTCONF/NETCONF + SDN | **Lab 24** |
| Layer 3 switch SVI | A bonus section inside **Lab 07** |
| VRRP, GLBP | Theory notes inside **Lab 13** (HSRP) |
| DHCPv6 & SLAAC, QoS, Ansible | Stretch labs, after day 28 |

> **Note:** always check the current Cisco exam blueprint when prioritising certification preparation.

## Stretch Labs (after day 28)

- DHCPv6 and SLAAC
- Quality of Service fundamentals
- Ansible network configuration management
- VRRP and GLBP hands-on
- EIGRP and RIP, only for legacy curiosity

## References

- [Cisco CCNA Certification](https://www.cisco.com/site/us/en/learn/training-certifications/certifications/enterprise/ccna/index.html)
- [Cisco Networking Academy](https://www.netacad.com/)
- [Cisco Configuration Guides](https://www.cisco.com/c/en/us/support/index.html)
- [RFC Editor](https://www.rfc-editor.org/)
- [Wireshark Documentation](https://www.wireshark.org/docs/)

<p align="center">
  <img src="assets/footer.svg" alt="Learn, configure, verify, troubleshoot, document." width="100%">
</p>

<p align="center">
  <sub>Maintained by <a href="https://github.com/A-straya">A-straya</a> · Networking &amp; Systems</sub>
</p>

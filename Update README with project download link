# Enterprise Network Design & Security

**Mohamed Magdy Nawar | Digital Fortress — Network Lab 01**

A hands-on Cisco Packet Tracer portfolio project combining enterprise routing and switching, network security, centralized logging and SOC-style incident investigation. All activity took place in a controlled simulated lab.

![Final logical topology](evidence/topology.jpg)

## Architecture

- Two routers (enterprise edge and simulated ISP), six operational switches, twelve employee workstations, one management PC and two servers.
- Four departmental networks and dedicated server and management VLANs.
- Isolated rogue PC and switch for controlled security tests.

| VLAN | Role | Network |
|---|---|---|
| 10 | HR | 192.168.10.0/24 |
| 20 | Finance | 192.168.20.0/24 |
| 30 | IT | 192.168.30.0/24 |
| 40 | Sales | 192.168.40.0/24 |
| 50 | Servers | 192.168.50.0/24 |
| 99 | Management | 192.168.99.0/24 |
| 998 | Native | No user addressing |
| 999 | Parking | Unused ports disabled |

## Implemented technologies

- VLAN segmentation, 802.1Q trunking and router-on-a-stick inter-VLAN routing.
- DHCP, DNS and HTTP intranet services.
- Standard and extended ACLs; static NAT and PAT.
- Sticky MAC port security, DHCP Snooping, PortFast, BPDU Guard and Root Guard.
- Dynamic ARP Inspection configuration (enforcement not independently verified).
- SSH v2 and management access restrictions (router tests demonstrated; HR switch configuration documented).
- Centralized NTP, Syslog and TFTP configuration backups.

## Validation highlights

| Test | Observed result |
|---|---|
| Sales to Finance | Blocked; 100% ICMP loss |
| Sales to company server | Allowed; 0% ICMP loss |
| Router SSH from IT / HR | Accepted / refused |
| Unauthorized MAC | Security violation and err-disabled port |
| Rogue DHCP OFFER | Dropped by DHCP Snooping |
| Unexpected BPDU | BPDU Guard event and err-disable |
| STP root challenge | Root Guard event; recovery documented |
| NTP and Syslog | Synchronization and centralized log reception observed |
| Configuration backup | Six enterprise device backup files present |

See the [technical report](docs/Enterprise_Network_Technical_Report.pdf) and [SOC incident report](docs/SOC_Incident_Report.md) for evidence and limitations.

## Selected evidence

- [ACL connectivity test](evidence/acl-test.jpg)
- [Port security violation](evidence/port-security.jpg)
- [Rogue DHCP offer drop](evidence/rogue-dhcp.jpg)
- [SSH hardening](evidence/ssh-hardening.jpg)
- [Central security events](evidence/syslog-incidents.jpg)
- [TFTP backup inventory](evidence/tftp-backup.jpg)

## Scope and remaining verification

This project is a controlled network simulation, not a production deployment or a full SIEM solution. DAI enforcement, full switch-wide SSH testing, backup restoration, and simultaneous multi-host PAT verification remain to be fully documented.

## Download the Packet Tracer Project

[Download the Enterprise Network Project (.pkt)](./Enterprise_Network_Design_and_Security_FINAL.pkt)

Open the file using Cisco Packet Tracer to explore the network topology, configurations, and security features.

All configurations are intended for educational lab use only.

Cisco IOS CLI · TCP/IP · Subnetting · Routing & Switching · VLANs · ACLs · NAT/PAT · Network Hardening · Troubleshooting · Syslog Analysis · Security Incident Triage · Configuration Backup · Technical Documentation

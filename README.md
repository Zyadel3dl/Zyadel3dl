# Zyad Abdulftah Ibrahim El Adl

Network engineering student at Mansoura University, Faculty of Engineering. I build and document networks in GNS3 with Cisco IOS and FortiGate: routing and switching, segmentation, firewalls, VPNs and WAN failover.

## Projects

### [Secure & Highly Available Campus Network](https://github.com/Zyadel3dl/campus-network-noc)
**Graduation project.** A four-college campus network in GNS3: eight staff and student VLANs, OSPF between two IOSv routers, and two FortiGate firewalls with zone-based policies and NAT, plus a network operations centre for monitoring. Routing, trunking and failover behaviour verified.

## Tools

- **[NetTelemetry](https://github.com/Zyadel3dl/nettelemetry)** — SNMP polling, rate calculation, threshold alerts and a self-contained HTML dashboard for the GNS3 lab. Python, SQLite, pytest, CI.
- **[configaudit](https://github.com/Zyadel3dl/configaudit)** — audits Cisco IOS running-configs against ten security checks and produces a severity-ranked HTML report. Python standard library only, pytest, ruff, CI.

## Network Labs

Completed labs, each with its configuration, topology and test evidence.

- **[Intent-Driven Network Automation](https://github.com/Zyadel3dl/netautolab)** — one YAML intent file renders the configuration for two IOSv routers and a switch, a Netmiko script pushes it over SSH, and eight pytest cases prove the result against the live GNS3 lab, including a negative test that the ACL really blocks. Rendered configs are validated in CI.
- **[Secure Enterprise Network with FortiGate](https://github.com/Zyadel3dl/network-security-labs)** — segmented GNS3 network with inter-VLAN routing, DHCP, NAT and logged least-privilege firewall policies.
- **[Site-to-Site IPsec VPN](https://github.com/Zyadel3dl/project2-ipsec-vpn)** — route-based IKEv2 tunnel between two FortiGates through an IOSv ISP router, verified in both directions.
- **[Dual-ISP SD-WAN with Failover](https://github.com/Zyadel3dl/project3-sdwan-dual-isp)** — FortiGate SD-WAN over two ISP uplinks with a health check that detects a failure behind the ISP and fails over automatically.

## Toolbox

Cisco IOS · FortiGate (FortiOS 7.0) · GNS3 · VLANs and 802.1Q · OSPF · IPsec and IKEv2 · SD-WAN · NAT · Firewall policy · DHCP · Python · Netmiko · Jinja2 · GitHub Actions

[Portfolio](https://portfolio-six-ruby-71.vercel.app)

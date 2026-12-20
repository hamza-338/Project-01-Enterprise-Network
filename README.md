# Enterprise Network Infrastructure – HQ and Rabat Branch

## Project Overview

This project is a small enterprise network designed and configured using Cisco Packet Tracer.

It connects two sites: Headquarters (HQ) and Rabat Branch through a WAN connection.

The main goal was to build a working network with VLAN segmentation, inter-VLAN routing, and dynamic routing between both sites.

## Network Topology

![Network Topology](Network-Topology.png)

## Network Components

- 2 Cisco ISR4331 Routers
- 2 Switches
- 4 PCs
- 1 Server
- 1 WAN Serial Connection

## Technologies Used

- Cisco Packet Tracer
- VLANs
- Router-on-a-Stick
- IEEE 802.1Q Trunking
- OSPF Routing
- IPv4 Subnetting

## Network Design

The network contains:

**HQ:**
- VLAN 2 – IT
- VLAN 3 – RH
- VLAN 99 – Servers

**Rabat Branch:**
- VLAN 2 – IT
- VLAN 3 – RH

**WAN:**
- Serial connection between R-HQ and R-RABAT
- Network: `10.0.0.0/30`

**Routing:**
- OSPF
- Area 0
- Router IDs: `1.1.1.1` (HQ) and `2.2.2.2` (Rabat)

## Project Structure

```text
Project-01-Enterprise-Network/
│
├── Documentation/
│   ├── IP-Addressing-Plan.md
│   └── Network-Configuration.md
│
├── Tests/
│   ├── WAN-Ping.png
│   └── Traceroute.png
│
├── Enterprise-Network.pkt
├── Network-Topology.png
└── README.md
```

## Connectivity Tests

The network was tested using:

- Ping between HQ and Rabat devices
- WAN connectivity between both routers
- Traceroute between the two sites

All listed connectivity tests were successful.

Screenshots of the tests are available in the `Tests/` folder.

## Project Files

- [Packet Tracer Project](Enterprise-Network.pkt)
- [IP Addressing Plan](Documentation/IP-Addressing-Plan.md)
- [Network Configuration](Documentation/Network-Configuration.md)
- [Connectivity Tests](Tests/)

## Author

Networking and System Administration Student

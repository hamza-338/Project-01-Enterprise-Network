# IP Addressing Plan

This document lists the IP addresses used in the HQ and Rabat network.

## 1. HQ Network

| Device    | VLAN | IP Address     | Subnet Mask     | Default Gateway |
| --------- | ---: | -------------- | --------------- | --------------- |
| R-HQ      |    2 | 192.168.10.1   | 255.255.255.192 | -               |
| PC1-HQ    |    2 | 192.168.10.2   | 255.255.255.192 | 192.168.10.1    |
| R-HQ      |    3 | 192.168.10.65  | 255.255.255.192 | -               |
| PC2-HQ    |    3 | 192.168.10.66  | 255.255.255.192 | 192.168.10.65   |
| R-HQ      |   99 | 192.168.10.129 | 255.255.255.192 | -               |
| Server-HQ |   99 | 192.168.10.130 | 255.255.255.192 | 192.168.10.129  |

## 2. Rabat Network

| Device    | VLAN | IP Address    | Subnet Mask     | Default Gateway |
| --------- | ---: | ------------- | --------------- | --------------- |
| R-RABAT   |    2 | 192.168.20.1  | 255.255.255.192 | -               |
| PC1-RABAT |    2 | 192.168.20.2  | 255.255.255.192 | 192.168.20.1    |
| R-RABAT   |    3 | 192.168.20.65 | 255.255.255.192 | -               |
| PC2-RABAT |    3 | 192.168.20.66 | 255.255.255.192 | 192.168.20.65   |

## 3. WAN Connection

The two routers are connected through a serial link.

| Device  | Interface   | IP Address | Subnet Mask     |
| ------- | ----------- | ---------- | --------------- |
| R-HQ    | Serial0/1/0 | 10.0.0.1   | 255.255.255.252 |
| R-RABAT | Serial0/1/0 | 10.0.0.2   | 255.255.255.252 |

## 4. VLANs

| VLAN ID | Name        | Location     |
| ------: | ----------- | ------------ |
|       2 | IT          | HQ and Rabat |
|       3 | RH          | HQ and Rabat |
|      99 | SERVERS     | HQ           |
|       1 | Native VLAN | HQ and Rabat |

## 5. Routing

OSPF is used to exchange routes between the two routers.

- Routing protocol: OSPF
- Process ID: 1 and 2
- Area: 0
- R-HQ Router ID: 1.1.1.1
- R-RABAT Router ID: 2.2.2.2

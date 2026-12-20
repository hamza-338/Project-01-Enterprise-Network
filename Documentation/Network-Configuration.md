# Network Configuration

## 1. Network Overview

The network contains two sites:

- HQ (Headquarters)
- Rabat Branch

Both sites are connected through a WAN serial link.

## 2. VLAN Configuration

Three VLANs were configured at HQ:

| VLAN | Name    | Purpose         |
| ---: | ------- | --------------- |
|    2 | IT      | IT department   |
|    3 | RH      | Human Resources |
|   99 | SERVERS | Server network  |

At Rabat, VLAN 2 and VLAN 3 were configured.

VLAN 1 is used as the native VLAN on the trunk links.

## 3. Inter-VLAN Routing

Router-on-a-Stick was configured on both routers.

The router uses subinterfaces to provide a default gateway for each VLAN.

The switch port connected to the router is configured as a trunk.

## 4. WAN Configuration

A serial connection links R-HQ and R-RABAT.

| Router  | Interface   | IP Address  |
| ------- | ----------- | ----------- |
| R-HQ    | Serial0/1/0 | 10.0.0.1/30 |
| R-RABAT | Serial0/1/0 | 10.0.0.2/30 |

## 5. Dynamic Routing

OSPF was configured on both routers.

- Process ID: 1 and 2
- Area: 0
- R-HQ Router ID: 1.1.1.1
- R-RABAT Router ID: 2.2.2.2

## 6. Configuration Summary

- VLAN creation and port assignment
- Access and trunk port configuration
- Router subinterfaces
- WAN serial connection
- OSPF routing


# IP Addressing Plan

## Address Space Allocation
- VLAN Space: 10.100.0.0/16
- Router Interconnect: 172.16.100.0/24
- Management (Out-of-Band): 10.10.20.0/24 (existing, protected)

## Router Interconnect (OSPF Backbone)

### 172.16.100.0/31 - R1 to R2 Point-to-Point Link
- Network: 172.16.100.0/31
- R1 Eth0/1: 172.16.100.0/31
- R2 Eth0/1: 172.16.100.1/31
- Usable IPs: .0 and .1 (RFC 3021 - /31 for p2p links)
- OSPF network type: point-to-point
- OSPF Area: 0

## VLAN Subnets and Gateway Assignments

### VLAN 10 - Engineering Department
- **Network**: 10.100.10.0/24
- **Gateway**: 10.100.10.1 (R1 Eth0/0.10)
- **Subnet Mask**: 255.255.255.0
- **Usable Range**: 10.100.10.2 - 10.100.10.254
- **Broadcast**: 10.100.10.255
- **Total Hosts**: 254
- **Router**: R1
- **Router Interface**: Eth0/0.10 (sub-interface, 802.1Q encapsulation)
- **Connected Switch**: SW1 Eth0/0 (trunk)
- **Access Port**: SW1 Eth0/1 (VLAN 10 access)

### VLAN 20 - Sales Department
- **Network**: 10.100.20.0/24
- **Gateway**: 10.100.20.1 (R2 Eth0/0.20)
- **Subnet Mask**: 255.255.255.0
- **Usable Range**: 10.100.20.2 - 10.100.20.254
- **Broadcast**: 10.100.20.255
- **Total Hosts**: 254
- **Router**: R2
- **Router Interface**: Eth0/0.20 (sub-interface, 802.1Q encapsulation)
- **Connected Switch**: SW2 Eth0/1 (trunk)
- **Access Port**: SW2 Eth0/0 (VLAN 20 access)

### VLAN 30 - Management Data
- **Network**: 10.100.30.0/24
- **Gateway**: 10.100.30.1 (R1 Eth0/0.30)
- **Subnet Mask**: 255.255.255.0
- **Usable Range**: 10.100.30.2 - 10.100.30.254
- **Broadcast**: 10.100.30.255
- **Total Hosts**: 254
- **Router**: R1
- **Router Interface**: Eth0/0.30 (sub-interface, 802.1Q encapsulation)
- **Connected Switch**: SW1 Eth0/0 (trunk)
- **Note**: This is management data plane, NOT the out-of-band management network

### VLAN 1 - Default/Native VLAN
- **Network**: No IP addressing
- **Purpose**: Native VLAN for trunks only
- **No hosts assigned to VLAN 1**

## Router Interface Summary

### R1 Interface Assignments
| Interface | Description | IP Address | Type | OSPF |
|-----------|-------------|------------|------|------|
| Eth0/0 | Trunk to SW1 | No IP (physical) | Trunk | - |
| Eth0/0.10 | VLAN 10 Gateway | 10.100.10.1/24 | Sub-int | Passive |
| Eth0/0.30 | VLAN 30 Gateway | 10.100.30.1/24 | Sub-int | Passive |
| Eth0/1 | Link to R2 | 172.16.100.0/31 | P2P | Active |
| Eth0/2 | **MGMT - DO NOT TOUCH** | 10.10.20.171/24 | L3 (Mgmt VRF) | No |

### R2 Interface Assignments
| Interface | Description | IP Address | Type | OSPF |
|-----------|-------------|------------|------|------|
| Eth0/0 | Trunk to SW2 | No IP (physical) | Trunk | - |
| Eth0/0.20 | VLAN 20 Gateway | 10.100.20.1/24 | Sub-int | Passive |
| Eth0/1 | Link to R1 | 172.16.100.1/31 | P2P | Active |
| Eth0/2 | **MGMT - DO NOT TOUCH** | 10.10.20.172/24 | L3 (Mgmt VRF) | No |

## Switch Interface Summary

### SW1 Interface Assignments
| Interface | Mode | VLAN/Trunk | Description |
|-----------|------|------------|-------------|
| Eth0/0 | Trunk | All VLANs | Trunk to R1 Eth0/0 |
| Eth0/1 | Access | VLAN 10 | Access port for Engineering hosts |
| Eth0/2 | Trunk | All VLANs | Trunk to SW2 Eth0/2 |
| Eth0/3 | L3 | Mgmt-intf VRF | **MGMT - DO NOT TOUCH** |

### SW2 Interface Assignments
| Interface | Mode | VLAN/Trunk | Description |
|-----------|------|------------|-------------|
| Eth0/0 | Access | VLAN 20 | Access port for Sales hosts |
| Eth0/1 | Trunk | All VLANs | Trunk to R2 Eth0/0 |
| Eth0/2 | Trunk | All VLANs | Trunk to SW1 Eth0/2 |
| Eth0/3 | L3 | Mgmt-intf VRF | **MGMT - DO NOT TOUCH** |

## OSPF Router IDs
- R1: 1.1.1.1
- R2: 2.2.2.2

## Reserved Addresses (Do Not Use)
- 10.10.20.0/24: Out-of-band management network (existing, protected)
  * 10.10.20.171: R1 management
  * 10.10.20.172: R2 management
  * 10.10.20.173: SW1 management
  * 10.10.20.174: SW2 management
  * 10.10.20.254: Management gateway
- 1.1.1.0/24: Existing on R1 Eth0/1 (will be replaced with 172.16.100.0/31)
- 10.10.10.0/24: Existing on R1 Eth0/0 (will be replaced with sub-interfaces)

## Configuration Notes
1. Remove existing IP addresses from R1 Eth0/0 and Eth0/1 before configuring new scheme
2. Use 802.1Q encapsulation on all sub-interfaces
3. Configure trunk ports before bringing up sub-interfaces
4. Verify no IP conflicts with existing management network
5. NEVER modify management interfaces or VRF Mgmt-intf routes

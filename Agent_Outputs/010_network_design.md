# Enterprise Network Design

## Network Topology

### Physical Connectivity
```
        [R1]---------(Eth0/1)---------(Eth0/1)[R2]
         |                                      |
    (Eth0/0)                               (Eth0/0)
         |                                      |
    (Eth0/0)                               (Eth0/1)
        [SW1]---------(Eth0/2)---------(Eth0/2)[SW2]
         |                                      |
    (Eth0/1)                               (Eth0/0)
         |                                      |
       [Hosts]                              [Hosts]
```

### Management Interfaces (Protected)
- R1 Eth0/2: 10.10.20.171/24 (Mgmt-intf VRF) - DO NOT TOUCH
- R2 Eth0/2: 10.10.20.172/24 (Mgmt-intf VRF) - DO NOT TOUCH
- SW1 Eth0/3: 10.10.20.173/24 (Mgmt-intf VRF) - DO NOT TOUCH
- SW2 Eth0/3: 10.10.20.174/24 (Mgmt-intf VRF) - DO NOT TOUCH

### Data Plane Connectivity

#### Router-to-Router Link (OSPF Backbone)
- R1 Eth0/1 <--> R2 Eth0/1
- Subnet: 172.16.100.0/31 (point-to-point)
- R1: 172.16.100.0/31
- R2: 172.16.100.1/31
- OSPF network type: point-to-point
- OSPF Area: 0 (backbone)

#### Router-to-Switch Links (VLAN Trunks)
- R1 Eth0/0 <--> SW1 Eth0/0 (Trunk carrying all VLANs)
- R2 Eth0/0 <--> SW2 Eth0/1 (Trunk carrying all VLANs)
- Encapsulation: 802.1Q
- Native VLAN: 1 (default, no hosts)

#### Switch-to-Switch Link (Redundancy)
- SW1 Eth0/2 <--> SW2 Eth0/2 (Trunk carrying all VLANs)
- RPVST+ will handle loop prevention

#### Access Ports
- SW1 Eth0/1: Access port for VLAN 10 (hosts)
- SW2 Eth0/0: Access port for VLAN 20 (hosts)

## VLAN Design (10.100.0.0/16 space)

### VLAN 10: Engineering Department
- VLAN ID: 10
- Name: ENGINEERING
- Subnet: 10.100.10.0/24
- Gateway: 10.100.10.1 (R1 sub-interface)
- Usable IPs: 10.100.10.2 - 10.100.10.254
- Description: Engineering department workstations

### VLAN 20: Sales Department
- VLAN ID: 20
- Name: SALES
- Subnet: 10.100.20.0/24
- Gateway: 10.100.20.1 (R2 sub-interface)
- Usable IPs: 10.100.20.2 - 10.100.20.254
- Description: Sales department workstations

### VLAN 30: Management Data (NOT Management Interface)
- VLAN ID: 30
- Name: MGMT_DATA
- Subnet: 10.100.30.0/24
- Gateway: 10.100.30.1 (R1 sub-interface)
- Usable IPs: 10.100.30.2 - 10.100.30.254
- Description: Management data plane (different from out-of-band management)

### VLAN 1: Native VLAN (No hosts)
- Keep as native VLAN for trunks
- No IP addressing
- No hosts assigned

## Routing Design

### OSPF Configuration
- Process ID: 1
- Area: 0 (all networks in single area for simplicity)
- Router IDs:
  * R1: 1.1.1.1
  * R2: 2.2.2.2

### Networks to Advertise
#### R1 OSPF Networks:
- 172.16.100.0/31 (inter-router link, point-to-point)
- 10.100.10.0/24 (VLAN 10 gateway, passive interface)
- 10.100.30.0/24 (VLAN 30 gateway, passive interface)

#### R2 OSPF Networks:
- 172.16.100.0/31 (inter-router link, point-to-point)
- 10.100.20.0/24 (VLAN 20 gateway, passive interface)

### OSPF Features
- Point-to-point network type on inter-router link
- Passive interfaces on all VLAN gateways
- No default-information originate (no internet connectivity in this design)
- Authentication: MD5 authentication on inter-router link (optional for CCIE-level)

## Spanning Tree Design (RPVST+)

### Mode: Rapid Per-VLAN Spanning Tree Plus
- Protocol: Rapid PVST+ (802.1w with Cisco PVST+)
- Per-VLAN root bridge election

### Root Bridge Elections

#### VLAN 10 (Engineering):
- Primary Root: SW1 (priority 4096)
- Secondary Root: SW2 (priority 8192)
- Rationale: SW1 connects to R1 which is VLAN 10 gateway

#### VLAN 20 (Sales):
- Primary Root: SW2 (priority 4096)
- Secondary Root: SW1 (priority 8192)
- Rationale: SW2 connects to R2 which is VLAN 20 gateway

#### VLAN 30 (Management Data):
- Primary Root: SW1 (priority 4096)
- Secondary Root: SW2 (priority 8192)
- Rationale: SW1 connects to R1 which is VLAN 30 gateway

#### VLAN 1 (Native):
- Primary Root: SW1 (priority 4096)
- Secondary Root: SW2 (priority 8192)

### Spanning Tree Features
- PortFast: Enable on access ports (SW1 Eth0/1, SW2 Eth0/0)
- BPDU Guard: Enable on access ports with PortFast
- Root Guard: Consider on trunk ports to routers (optional)
- Loop Guard: Enable globally for additional protection

## Summary
- 4 VLANs configured (1, 10, 20, 30)
- 3 VLANs with IP addressing (10, 20, 30)
- OSPF with /31 point-to-point inter-router link
- RPVST+ with per-VLAN root bridge load balancing
- VTP mode: transparent (already set, will confirm)
- Router-on-a-stick configuration on both routers

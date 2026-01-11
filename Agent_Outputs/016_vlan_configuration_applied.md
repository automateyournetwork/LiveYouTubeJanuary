# VLAN Configuration Applied

## Configuration Date: 2026-01-11

## VLANs Created

### VLAN 10 - ENGINEERING
- Subnet: 10.100.10.0/24
- Gateway: 10.100.10.1 (R1, to be configured)
- Status: Active on both switches
- Access Ports: SW1 Eth0/1

### VLAN 20 - SALES
- Subnet: 10.100.20.0/24
- Gateway: 10.100.20.1 (R2, to be configured)
- Status: Active on both switches
- Access Ports: SW2 Eth0/0

### VLAN 30 - MGMT_DATA
- Subnet: 10.100.30.0/24
- Gateway: 10.100.30.1 (R1, to be configured)
- Status: Active on both switches
- Access Ports: None yet

## SW1 Configuration Applied

### VLANs
```
vlan 10
 name ENGINEERING
vlan 20
 name SALES
vlan 30
 name MGMT_DATA
```

### Interface Configuration
```
interface Ethernet0/0
 description Trunk to R1
 switchport trunk encapsulation dot1q
 switchport mode trunk

interface Ethernet0/1
 description Access port - Engineering VLAN 10
 switchport mode access
 switchport access vlan 10

interface Ethernet0/2
 description Trunk to SW1
 switchport trunk encapsulation dot1q
 switchport mode trunk
```

### Verification Output
```
VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
1    default                          active
10   ENGINEERING                      active    Et0/1
20   SALES                            active
30   MGMT_DATA                        active
1002 fddi-default                     act/unsup
1003 token-ring-default               act/unsup
1004 fddinet-default                  act/unsup
1005 trnet-default                    act/unsup
```

## SW2 Configuration Applied

### VLANs
```
vlan 10
 name ENGINEERING
vlan 20
 name SALES
vlan 30
 name MGMT_DATA
```

### Interface Configuration
```
interface Ethernet0/0
 description Access port - Sales VLAN 20
 switchport mode access
 switchport access vlan 20

interface Ethernet0/1
 description Trunk to R2
 switchport trunk encapsulation dot1q
 switchport mode trunk

interface Ethernet0/2
 description Trunk to SW1
 switchport trunk encapsulation dot1q
 switchport mode trunk
```

### Verification Output
```
VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
1    default                          active
10   ENGINEERING                      active
20   SALES                            active    Et0/0
30   MGMT_DATA                        active
1002 fddi-default                     act/unsup
1003 token-ring-default               act/unsup
1004 fddinet-default                  act/unsup
1005 trnet-default                    act/unsup
```

## VTP Status Verification

### SW1 VTP Status
- Operating Mode: **transparent** ✅
- VTP Domain: virl.lab
- VTP Pruning: Disabled ✅
- Configuration Revision: 0
- Existing VLANs: 8 (includes 3 new VLANs + default VLANs)
- Status: Safe, VTP not propagating changes

### SW2 VTP Status
- Operating Mode: **transparent** ✅
- VTP Domain: virl.lab
- VTP Pruning: Disabled ✅
- Configuration Revision: 0
- Existing VLANs: 8 (includes 3 new VLANs + default VLANs)
- Status: Safe, VTP not propagating changes

## Trunk Configuration

### Trunk Ports Configured
- SW1 Eth0/0 → R1 Eth0/0 (Trunk, 802.1Q)
- SW1 Eth0/2 → SW2 Eth0/2 (Trunk, 802.1Q)
- SW2 Eth0/1 → R2 Eth0/0 (Trunk, 802.1Q)
- SW2 Eth0/2 → SW1 Eth0/2 (Trunk, 802.1Q)

### Trunk Encapsulation
- All trunks using dot1q (802.1Q)
- Native VLAN: 1 (default)
- Allowed VLANs: All (default, includes 10, 20, 30)

## Access Port Configuration

### SW1 Eth0/1
- Mode: Access
- VLAN: 10 (ENGINEERING)
- Description: Access port - Engineering VLAN 10
- Status: Active

### SW2 Eth0/0
- Mode: Access
- VLAN: 20 (SALES)
- Description: Access port - Sales VLAN 20
- Status: Active

## Configuration Status

✅ VLANs 10, 20, 30 created on both switches
✅ Trunk ports configured correctly
✅ Access ports assigned to correct VLANs
✅ VTP remains in transparent mode (safe)
✅ VTP pruning disabled (safe)
✅ Management interfaces NOT touched (protected)
✅ No errors during configuration

## Next Steps
1. Configure Rapid PVST+ spanning tree
2. Configure router sub-interfaces for VLAN gateways
3. Configure OSPF routing
4. Apply security hardening

## Notes
- VTP transparent mode is appropriate for this environment
- No VTP "removal" needed as transparent mode is already safe
- VLAN configuration is manual and not subject to VTP propagation
- All configuration applied successfully without errors

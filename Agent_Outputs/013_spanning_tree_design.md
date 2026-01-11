# Spanning Tree Design - Rapid PVST+

## Current State
- **SW1**: spanning-tree mode pvst (NOT rapid-pvst)
- **SW2**: spanning-tree mode pvst (NOT rapid-pvst)
- Both switches are currently root for VLAN 1 (isolated, no loops)

## Target State
- **Mode**: Rapid PVST+ (rapid-pvst)
- **Per-VLAN root bridge design**
- **Load balancing**: Different VLANs have different root bridges
- **PortFast and BPDU Guard on access ports**

## Rapid PVST+ Overview
- IEEE 802.1w Rapid Spanning Tree with Cisco PVST+ (per-VLAN)
- Faster convergence than traditional STP (PVST)
- Port states: Discarding, Learning, Forwarding
- Port roles: Root, Designated, Alternate, Backup
- Proposal/Agreement mechanism for rapid transitions

## Root Bridge Selection Strategy

### VLAN 10 (Engineering)
- **Primary Root**: SW1 (priority 4096)
- **Secondary Root**: SW2 (priority 8192)
- **Rationale**: Engineering hosts connect to SW1, and SW1 connects to R1 (VLAN 10 gateway)
- **Optimal path**: Hosts → SW1 → R1 (no inter-switch hop)

### VLAN 20 (Sales)
- **Primary Root**: SW2 (priority 4096)
- **Secondary Root**: SW1 (priority 8192)
- **Rationale**: Sales hosts connect to SW2, and SW2 connects to R2 (VLAN 20 gateway)
- **Optimal path**: Hosts → SW2 → R2 (no inter-switch hop)

### VLAN 30 (Management Data)
- **Primary Root**: SW1 (priority 4096)
- **Secondary Root**: SW2 (priority 8192)
- **Rationale**: R1 is the gateway for VLAN 30, connected to SW1
- **Optimal path**: Traffic to R1 for VLAN 30

### VLAN 1 (Native)
- **Primary Root**: SW1 (priority 4096)
- **Secondary Root**: SW2 (priority 8192)
- **Note**: No hosts on VLAN 1, but need root for native VLAN

## Priority Values
- **Default priority**: 32768
- **Primary root**: 4096 (lowest priority wins)
- **Secondary root**: 8192 (backup if primary fails)
- **Other switches**: 32768 (default)
- **Priority + sys-id-ext (VLAN number)** = actual priority value

## SW1 Configuration

```
! Change mode to Rapid PVST+
spanning-tree mode rapid-pvst

! VLAN 1 - Primary Root
spanning-tree vlan 1 priority 4096

! VLAN 10 - Primary Root (Engineering)
spanning-tree vlan 10 priority 4096

! VLAN 20 - Secondary Root (Sales)
spanning-tree vlan 20 priority 8192

! VLAN 30 - Primary Root (Management Data)
spanning-tree vlan 30 priority 4096

! Access port configuration
interface Ethernet0/1
 description Access port for Engineering hosts (VLAN 10)
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
 spanning-tree bpduguard enable

! Trunk ports (no portfast on trunks)
interface Ethernet0/0
 description Trunk to R1
 switchport trunk encapsulation dot1q
 switchport mode trunk

interface Ethernet0/2
 description Trunk to SW2
 switchport trunk encapsulation dot1q
 switchport mode trunk
```

## SW2 Configuration

```
! Change mode to Rapid PVST+
spanning-tree mode rapid-pvst

! VLAN 1 - Secondary Root
spanning-tree vlan 1 priority 8192

! VLAN 10 - Secondary Root (Engineering)
spanning-tree vlan 10 priority 8192

! VLAN 20 - Primary Root (Sales)
spanning-tree vlan 20 priority 4096

! VLAN 30 - Secondary Root (Management Data)
spanning-tree vlan 30 priority 8192

! Access port configuration
interface Ethernet0/0
 description Access port for Sales hosts (VLAN 20)
 switchport mode access
 switchport access vlan 20
 spanning-tree portfast
 spanning-tree bpduguard enable

! Trunk ports (no portfast on trunks)
interface Ethernet0/1
 description Trunk to R2
 switchport trunk encapsulation dot1q
 switchport mode trunk

interface Ethernet0/2
 description Trunk to SW1
 switchport trunk encapsulation dot1q
 switchport mode trunk
```

## PortFast Configuration

### What is PortFast?
- Immediately transitions access ports to forwarding state
- Bypasses Listening and Learning states (saves ~30 seconds)
- **ONLY use on access ports connected to end hosts**
- **NEVER use on trunk ports or ports connecting to switches/routers**

### Access Ports with PortFast
- SW1 Eth0/1: VLAN 10 access (PortFast enabled)
- SW2 Eth0/0: VLAN 20 access (PortFast enabled)

### Trunk Ports (NO PortFast)
- SW1 Eth0/0: Trunk to R1 (NO PortFast)
- SW1 Eth0/2: Trunk to SW2 (NO PortFast)
- SW2 Eth0/1: Trunk to R2 (NO PortFast)
- SW2 Eth0/2: Trunk to SW1 (NO PortFast)

## BPDU Guard Configuration

### What is BPDU Guard?
- Protects against accidental connection of switches to access ports
- If a BPDU is received on a PortFast-enabled port, it goes to err-disabled
- Prevents spanning tree loops from unauthorized switches
- CCIE-level security best practice

### BPDU Guard Placement
- Enable on all access ports with PortFast
- SW1 Eth0/1: BPDU Guard enabled
- SW2 Eth0/0: BPDU Guard enabled
- NOT on trunk ports

### Recovery from err-disabled
```
! Manually recover
interface Ethernet0/1
 shutdown
 no shutdown

! Or enable automatic recovery (optional)
errdisable recovery cause bpduguard
errdisable recovery interval 300
```

## Optional Advanced Features (Not Implementing in Phase 1)

### Root Guard
- Prevents inferior BPDUs from making a port the root port
- Use on trunk ports to routers if routers might accidentally run STP
- Not critical for this design (routers don't run STP on sub-interfaces)

### Loop Guard
- Prevents alternate/root ports from becoming designated if BPDUs stop
- Global command: `spanning-tree loopguard default`
- Useful for unidirectional link failures
- Can implement for extra safety

### UDLD (Unidirectional Link Detection)
- Detects unidirectional fiber links
- Not applicable for copper Ethernet in this lab
- Would be important in fiber-based networks

## Expected Spanning Tree States

### SW1 Expected States for VLAN 10 (Primary Root)
```
Interface      Role  State  Cost  Prio.Nbr  Type
Eth0/0         Desg  FWD    100   128.1     P2p (trunk to R1)
Eth0/1         Desg  FWD    100   128.2     Edge (access to hosts)
Eth0/2         Desg  FWD    100   128.3     P2p (trunk to SW2)
```

### SW2 Expected States for VLAN 10 (Secondary Root)
```
Interface      Role  State  Cost  Prio.Nbr  Type
Eth0/0         Desg  FWD    100   128.1     Edge (access to hosts)
Eth0/1         Desg  FWD    100   128.2     P2p (trunk to R2)
Eth0/2         Root  FWD    100   128.3     P2p (trunk to SW1 - root port)
```

### SW2 Expected States for VLAN 20 (Primary Root)
```
Interface      Role  State  Cost  Prio.Nbr  Type
Eth0/0         Desg  FWD    100   128.1     Edge (access to hosts)
Eth0/1         Desg  FWD    100   128.2     P2p (trunk to R2)
Eth0/2         Desg  FWD    100   128.3     P2p (trunk to SW1)
```

### SW1 Expected States for VLAN 20 (Secondary Root)
```
Interface      Role  State  Cost  Prio.Nbr  Type
Eth0/0         Desg  FWD    100   128.1     P2p (trunk to R1)
Eth0/1         Desg  FWD    100   128.2     Edge (access to hosts)
Eth0/2         Root  FWD    100   128.3     P2p (trunk to SW2 - root port)
```

## Verification Commands

```
! Check spanning tree mode
show spanning-tree summary

! Verify root bridge for each VLAN
show spanning-tree root

! Check per-VLAN spanning tree
show spanning-tree vlan 10
show spanning-tree vlan 20
show spanning-tree vlan 30

! Quick interface overview
show spanning-tree brief

! Check port roles and states
show spanning-tree interface Ethernet0/1 detail

! Verify PortFast status
show spanning-tree interface Ethernet0/1 portfast

! Check for BPDU guard errors
show interfaces status err-disabled
```

## Troubleshooting

### If root bridge election is wrong:
1. Verify priority configuration: `show spanning-tree vlan X`
2. Check bridge priority value (should be 4096 or 8192 + VLAN ID)
3. Lower priority wins; if tied, lowest MAC wins

### If port is err-disabled:
1. Check: `show interfaces status err-disabled`
2. Cause: Likely BPDU Guard triggered
3. Fix: Remove unauthorized switch, then `shutdown / no shutdown`

### If convergence is slow:
1. Verify mode is rapid-pvst: `show spanning-tree summary`
2. Check for unidirectional links
3. Ensure all switches run Rapid PVST+ (not PVST)

## Configuration Sequence
1. Configure VLANs on both switches first
2. Configure trunk ports (encapsulation and mode)
3. Change spanning-tree mode to rapid-pvst
4. Configure per-VLAN priorities
5. Configure access ports with PortFast and BPDU Guard
6. Verify root bridge elections
7. Verify port roles and states
8. Test failover scenarios (optional)

# OSPF Design and Configuration Plan

## OSPF Design Overview
- Process ID: 1 (both routers)
- Area: 0 (single area design - backbone only)
- Authentication: Optional MD5 on inter-router link
- Router ID: Manually configured
- /31 Enforcement: Use "ip ospf network point-to-point" on inter-router link

## Router IDs
- **R1**: 1.1.1.1 (matches existing interface IP, but will be manually set)
- **R2**: 2.2.2.2 (logical, sequential)

## Network Advertisements

### R1 OSPF Networks
```
router ospf 1
 router-id 1.1.1.1
 network 172.16.100.0 0.0.0.1 area 0
 network 10.100.10.0 0.0.0.255 area 0
 network 10.100.30.0 0.0.0.255 area 0
 passive-interface Ethernet0/0.10
 passive-interface Ethernet0/0.30
```

### R2 OSPF Networks
```
router ospf 1
 router-id 2.2.2.2
 network 172.16.100.0 0.0.0.1 area 0
 network 10.100.20.0 0.0.0.255 area 0
 passive-interface Ethernet0/0.20
```

## Point-to-Point /31 Configuration

### Why /31 for Point-to-Point Links?
- RFC 3021 allows /31 subnets for point-to-point links
- Saves IP addresses (2 IPs instead of 4 with /30)
- CCIE-level best practice for efficiency
- Requires "ip ospf network point-to-point" command

### R1 Inter-Router Interface Configuration
```
interface Ethernet0/1
 description OSPF P2P Link to R2
 ip address 172.16.100.0 255.255.255.254
 ip ospf network point-to-point
 ip ospf 1 area 0
 no shutdown
```

### R2 Inter-Router Interface Configuration
```
interface Ethernet0/1
 description OSPF P2P Link to R1
 ip address 172.16.100.1 255.255.255.254
 ip ospf network point-to-point
 ip ospf 1 area 0
 no shutdown
```

## Passive Interfaces

### Purpose
- Prevent OSPF hello packets on VLAN gateway interfaces
- Reduces unnecessary OSPF traffic
- Still advertises the networks
- Security best practice

### R1 Passive Interfaces
- Ethernet0/0.10 (VLAN 10 gateway)
- Ethernet0/0.30 (VLAN 30 gateway)

### R2 Passive Interfaces
- Ethernet0/0.20 (VLAN 20 gateway)

## OSPF Timers
- Hello interval: 10 seconds (default)
- Dead interval: 40 seconds (default)
- For production, could reduce to hello 1, dead 3 for faster convergence
- Keeping defaults for stability in this lab

## OSPF Features and Best Practices

### Interface Bandwidth
- Ensure accurate bandwidth values for cost calculation
- Ethernet interfaces default to correct bandwidth
- If needed: `bandwidth 100000` (100 Mbps)

### OSPF Cost
- Default cost based on bandwidth (10^8 / bandwidth)
- 100Mbps interface = cost 1
- Can manually set with `ip ospf cost <value>`

### OSPF Authentication (Optional for CCIE-Level)
If implementing MD5 authentication on inter-router link:

```
# R1 Ethernet0/1
interface Ethernet0/1
 ip ospf message-digest-key 1 md5 OSPF_KEY_HERE
 ip ospf authentication message-digest

# R2 Ethernet0/1
interface Ethernet0/1
 ip ospf message-digest-key 1 md5 OSPF_KEY_HERE
 ip ospf authentication message-digest

# Or area-wide:
router ospf 1
 area 0 authentication message-digest
```

**Decision**: Will NOT implement OSPF authentication in this initial config to keep it simple. Can add later.

## Networks NOT to Advertise in OSPF
- **Management VRF networks**: NEVER advertise 10.10.20.0/24
- **Management interfaces**: Protected in separate VRF
- Old IP addresses that will be removed (1.1.1.0/24, 10.10.10.0/24 from R1)

## OSPF Verification Commands
After configuration:
- `show ip ospf neighbor` - verify neighbor adjacency (should be FULL)
- `show ip ospf interface` - verify network type (should be POINT_TO_POINT on Eth0/1)
- `show ip ospf interface brief` - quick overview
- `show ip route ospf` - verify OSPF-learned routes
- `show ip protocols` - verify OSPF process configuration
- `show ip ospf database` - verify LSA database synchronization

## Expected OSPF Neighbor State
```
R1# show ip ospf neighbor

Neighbor ID     Pri   State           Dead Time   Address         Interface
2.2.2.2         0     FULL/  -        00:00:3x    172.16.100.1    Ethernet0/1
```

```
R2# show ip ospf neighbor

Neighbor ID     Pri   State           Dead Time   Address         Interface
1.1.1.1         0     FULL/  -        00:00:3x    172.16.100.0    Ethernet0/1
```

Note: Priority 0 and no DR/BDR election on point-to-point links (shown as "-")

## Expected Routing Tables

### R1 Expected Routes
- 172.16.100.0/31 - Connected (Eth0/1)
- 10.100.10.0/24 - Connected (Eth0/0.10)
- 10.100.30.0/24 - Connected (Eth0/0.30)
- 10.100.20.0/24 - OSPF via 172.16.100.1 (from R2)

### R2 Expected Routes
- 172.16.100.0/31 - Connected (Eth0/1)
- 10.100.20.0/24 - Connected (Eth0/0.20)
- 10.100.10.0/24 - OSPF via 172.16.100.0 (from R1)
- 10.100.30.0/24 - OSPF via 172.16.100.0 (from R1)

## Troubleshooting Plan
If OSPF neighbors don't form:
1. Verify physical connectivity: `ping 172.16.100.x`
2. Check OSPF network statements match interface IPs
3. Verify "ip ospf network point-to-point" is configured
4. Check for ACLs blocking OSPF (protocol 89)
5. Verify area 0 is configured on both sides
6. Check MTU mismatch: `show ip ospf interface`
7. Debug if needed: `debug ip ospf adj` (use cautiously)

## Configuration Sequence
1. Remove old IP addresses from R1 Eth0/1 (1.1.1.1/24)
2. Configure new /31 addressing on R1 and R2 Eth0/1
3. Configure "ip ospf network point-to-point" on both interfaces
4. Configure sub-interfaces for VLANs on both routers
5. Configure OSPF process with router-id
6. Add network statements
7. Configure passive interfaces
8. Verify neighbor formation
9. Verify route exchange
10. Test connectivity between VLANs

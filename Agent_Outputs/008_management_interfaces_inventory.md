# Management Interfaces Inventory

## CRITICAL - PROTECTED INTERFACES - DO NOT MODIFY

### R1 Management
- Interface: Ethernet0/2
- Description: to port1.sandbox-backend
- VRF: Mgmt-intf
- IP Address: 10.10.20.171/24
- Default Gateway: 10.10.20.254 (via VRF Mgmt-intf static route)
- Status: up/up
- **PROTECTION RULE**: Never modify this interface configuration
- **PROTECTION RULE**: Never remove or modify the VRF Mgmt-intf default route

### R2 Management
- Interface: Ethernet0/2
- Description: MANAGEMENT INTERFACE DO NOT TOUCH
- VRF: Mgmt-intf
- IP Address: 10.10.20.172/24
- Default Gateway: 10.10.20.254 (via VRF Mgmt-intf static route)
- Status: up/up
- **PROTECTION RULE**: Never modify this interface configuration
- **PROTECTION RULE**: Never remove or modify the VRF Mgmt-intf default route

### SW1 Management
- Interface: Ethernet0/3
- Description: MANAGEMENT INTERFACE DO NOT TOUCH
- Configuration: no switchport (Layer 3 interface)
- VRF: Mgmt-intf
- IP Address: 10.10.20.173/24
- Default Gateway: 10.10.20.254 (via VRF Mgmt-intf static route)
- Status: up
- **PROTECTION RULE**: Never modify this interface configuration
- **PROTECTION RULE**: Never remove or modify the VRF Mgmt-intf default route
- **PROTECTION RULE**: Never convert back to switchport

### SW2 Management
- Interface: Ethernet0/3
- Description: MANAGEMENT INTERFACE DO NOT TOUCH
- Configuration: no switchport (Layer 3 interface)
- VRF: Mgmt-intf
- IP Address: 10.10.20.174/24
- Default Gateway: 10.10.20.254 (via VRF Mgmt-intf static route)
- Status: up
- **PROTECTION RULE**: Never modify this interface configuration
- **PROTECTION RULE**: Never remove or modify the VRF Mgmt-intf default route
- **PROTECTION RULE**: Never convert back to switchport

## Management Network Summary
- Network: 10.10.20.0/24
- Gateway: 10.10.20.254
- All management interfaces are in VRF Mgmt-intf
- All devices have a default route in VRF Mgmt-intf pointing to 10.10.20.254

## ABSOLUTE CONSTRAINTS
1. **NEVER** modify any management interface
2. **NEVER** change the default VRF Management route (ip route vrf Mgmt-intf 0.0.0.0 0.0.0.0 10.10.20.254)
3. **NEVER** modify VTY lines in ways that cause lockout
4. **NEVER** apply ACLs that block access from the management network
5. **NEVER** change passwords without updating the pyATS testbed file (but per instructions, we will NOT change passwords)

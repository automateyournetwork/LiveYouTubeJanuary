# Pre-Change State: SW1

## Device Information
- Hostname: SW1
- Type: Switch
- Platform: CSR1kv
- OS: IOS XE
- Version: 17.12

## Management Interface (PROTECTED - DO NOT MODIFY)
- Interface: Ethernet0/3 (no switchport)
- VRF: Mgmt-intf
- IP Address: 10.10.20.173/24
- Gateway: 10.10.20.254 (VRF Management default route)
- Status: up
- Description: MANAGEMENT INTERFACE DO NOT TOUCH

## Current Interface Configuration
```
Ethernet0/0: Switchport access VLAN 1
Ethernet0/1: Switchport access VLAN 1
Ethernet0/2: Switchport access VLAN 1
Ethernet0/3: No switchport (L3), 10.10.20.173/24 (Mgmt-intf VRF) - MANAGEMENT
Loopback0: Shutdown, no IP address
```

## VLAN Configuration
```
VLAN 1: default - active - ports: Et0/0, Et0/1, Et0/2
VLAN 1002: fddi-default - act/unsup
VLAN 1003: token-ring-default - act/unsup
VLAN 1004: fddinet-default - act/unsup
VLAN 1005: trnet-default - act/unsup
```

## VTP Status
- VTP Version: 1
- VTP Mode: transparent
- VTP Domain: virl.lab
- VTP Pruning: Disabled
- Configuration Revision: 0
- Maximum VLANs: 1005
- Existing VLANs: 5

## Spanning Tree Configuration
- Mode: pvst (NOT rapid-pvst)
- VLAN 1 Root Bridge: Self (aabb.cc00.0100)
- Bridge Priority: 32769 (32768 + sys-id-ext 1)
- All ports (Et0/0, Et0/1, Et0/2): Designated, Forwarding, P2P

## Security State
- Enable password: cisco (plaintext)
- Username: cisco / privilege 15 / password: cisco (plaintext)
- Service password-encryption: NOT enabled
- AAA: NOT configured
- SSH: Enabled (no version enforcement)
- HTTP server: Enabled
- HTTPS server: Enabled
- CDP: DISABLED (no cdp run)
- Logging: Console disabled, buffered enabled
- No ACLs configured
- No banners configured

## Full Running Configuration
```
Building configuration...

Current configuration : 1821 bytes
!
! Last configuration change at 18:45:57 UTC Sun Jan 11 2026
!
version 17.12
service timestamps debug datetime msec
service timestamps log datetime msec
!
hostname SW1
!
boot-start-marker
boot-end-marker
!
!
vrf definition Mgmt-intf
 !
 address-family ipv4
 exit-address-family
!
no logging console
no aaa new-model
!
ip audit notify log
ip audit po max-events 100
ip domain name virl.info
ip cef
login on-success log
no ipv6 cef
!
vtp domain virl.lab
vtp mode transparent
vtp version 1
multilink bundle-name authenticated
!
crypto pki trustpoint TP-self-signed-131184643
 enrollment selfsigned
 subject-name cn=IOS-Self-Signed-Certificate-131184643
 revocation-check none
 rsakeypair TP-self-signed-131184643
 hash sha256
!
memory free low-watermark processor 80589
!
spanning-tree mode pvst
spanning-tree extend system-id
enable password cisco
!
username cisco privilege 15 password 0 cisco
!
vlan internal allocation policy ascending
no cdp run
!
interface Loopback0
 description to
 no ip address
 shutdown
!
interface Ethernet0/0
!
interface Ethernet0/1
!
interface Ethernet0/2
!
interface Ethernet0/3
 description MANAGEMENT INTERFACE DO NOT TOUCH
 no switchport
 vrf forwarding Mgmt-intf
 ip address 10.10.20.173 255.255.255.0
!
ip forward-protocol nd
!
ip http server
ip http secure-server
ip ssh bulk-mode 131072
ip ssh server algorithm encryption aes128-ctr aes192-ctr aes256-ctr
ip ssh client algorithm encryption aes128-ctr aes192-ctr aes256-ctr
ip route vrf Mgmt-intf 0.0.0.0 0.0.0.0 10.10.20.254
!
control-plane
!
line con 0
 exec-timeout 0 0
 logging synchronous
line aux 0
line vty 0 4
 exec-timeout 0 0
 login local
 transport input telnet ssh
!
end
```

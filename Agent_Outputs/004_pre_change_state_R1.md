# Pre-Change State: R1

## Device Information
- Hostname: R1
- Type: Router
- Platform: CSR1kv
- OS: IOS XE
- Version: 17.12

## Management Interface (PROTECTED - DO NOT MODIFY)
- Interface: Ethernet0/2
- VRF: Mgmt-intf
- IP Address: 10.10.20.171/24
- Gateway: 10.10.20.254 (VRF Management default route)
- Status: up/up

## Current Interface Configuration
```
Ethernet0/0: 10.10.10.100/24 - up/up
Ethernet0/1: 1.1.1.1/24 - up/up
Ethernet0/2: 10.10.20.171/24 (Mgmt-intf VRF) - up/up - MANAGEMENT INTERFACE
Ethernet0/3: unassigned - admin down/down
```

## Current Routing
- No OSPF configured
- Static route: 20.20.20.0/24 via 1.1.1.2
- Connected routes: 1.1.1.0/24, 10.10.10.0/24
- Management VRF default route: 0.0.0.0/0 via 10.10.20.254

## Security State
- Enable password: cisco (plaintext)
- Username: cisco / password: cisco (plaintext)
- Username: admin / privilege 15 / password: admin (plaintext)
- Service password-encryption: NOT enabled
- AAA: NOT configured
- SSH: Enabled (version not enforced to v2)
- HTTP server: Enabled
- HTTPS server: Enabled
- CDP: Enabled (default)
- Logging: Console disabled, buffered enabled
- No ACLs configured
- No banners configured

## Full Running Configuration
```
Building configuration...

Current configuration : 1740 bytes
!
! Last configuration change at 18:43:02 UTC Sun Jan 11 2026
!
version 17.12
service timestamps debug datetime msec
service timestamps log datetime msec
!
hostname R1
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
ip domain name virl.info
ip cef
login on-success log
no ipv6 cef
!
multilink bundle-name authenticated
!
crypto pki trustpoint TP-self-signed-131184641
 enrollment selfsigned
 subject-name cn=IOS-Self-Signed-Certificate-131184641
 revocation-check none
 rsakeypair TP-self-signed-131184641
 hash sha256
!
memory free low-watermark processor 81225
!
spanning-tree mode rapid-pvst
!
enable password cisco
!
username cisco password 0 cisco
username admin password 0 15 admin
!
interface Ethernet0/0
 ip address 10.10.10.100 255.255.255.0
!
interface Ethernet0/1
 ip address 1.1.1.1 255.255.255.0
!
interface Ethernet0/2
 description to port1.sandbox-backend
 vrf forwarding Mgmt-intf
 ip address 10.10.20.171 255.255.255.0
 no mop enabled
 no mop sysid
!
interface Ethernet0/3
 no ip address
 shutdown
!
ip forward-protocol nd
!
ip http server
ip http secure-server
ip route 20.20.20.0 255.255.255.0 1.1.1.2
ip route vrf Mgmt-intf 0.0.0.0 0.0.0.0 10.10.20.254
ip ssh bulk-mode 131072
ip ssh server algorithm authentication password
!
control-plane
!
line con 0
 exec-timeout 0 0
 password cisco
 logging synchronous
 stopbits 1
line aux 0
line vty 0 4
 exec-timeout 0 0
 password cisco
 login local
 transport input telnet ssh
!
end
```

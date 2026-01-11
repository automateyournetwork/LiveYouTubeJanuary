# CCIE-Level Security Hardening Plan

## CRITICAL CONSTRAINT
**Per Agent Instructions Line 487**:
⛔ **DO NOT CHANGE ANY PASSWORDS OR SECRETS - THEY WILL BE CHANGED MANUALLY LATER**

This security hardening plan focuses on all security controls EXCEPT password/credential changes.

## Security Hardening Categories

### 1. Service Hardening (WILL IMPLEMENT)
### 2. SSH Hardening (WILL IMPLEMENT)
### 3. Logging Configuration (WILL IMPLEMENT)
### 4. Banner Configuration (WILL IMPLEMENT - REQUIRED)
### 5. Console/VTY Hardening (WILL IMPLEMENT - Carefully)
### 6. Service Password Encryption (WILL IMPLEMENT - Without changing passwords)
### 7. SNMP Security (WILL IMPLEMENT)
### 8. Spanning Tree Security (WILL IMPLEMENT on switches)
### 9. Port Security (WILL IMPLEMENT on switches)
### 10. Password/Credential Management (WILL NOT IMPLEMENT - Per line 487)

---

## 1. Service Hardening

### Disable Unnecessary Services

#### All Devices (R1, R2, SW1, SW2)
```
! Disable HTTP server (only use HTTPS if needed)
no ip http server

! Disable HTTP secure server (or keep if needed for management)
! For this exercise, we'll disable both
no ip http secure-server

! Disable CDP (already disabled on SW1/SW2, need to disable on R1/R2)
no cdp run

! Disable IP domain lookup (prevents typo-based delays)
no ip domain-lookup

! Enable TCP keepalives
service tcp-keepalives-in
service tcp-keepalives-out

! Disable PAD service
no service pad

! Disable IP source routing
no ip source-route

! Disable IP redirects on interfaces (configure per-interface)
! Will apply to data interfaces, not management
```

### Services to KEEP
- SSH server (required for management)
- ip cef (required for routing performance)
- service timestamps (useful for logging)

---

## 2. SSH Hardening

### SSH Version 2 Enforcement

#### All Devices
```
! Ensure SSH version 2 only
ip ssh version 2

! Set SSH timeout
ip ssh time-out 60

! Set SSH authentication retries
ip ssh authentication-retries 3

! Generate RSA keys if not present (2048-bit minimum)
crypto key generate rsa modulus 2048
```

### Current State
- SSH is enabled but version not enforced to v2
- HTTP and HTTPS servers are running (will disable)
- Telnet is allowed on VTY lines (will restrict)

---

## 3. Logging Configuration

### Centralized Logging Setup

#### All Devices
```
! Buffer logging
logging buffered 51200 informational

! Console logging (critical only, or disabled)
logging console critical

! Enable logging for failed login attempts
login on-failure log
login on-success log

! Trap logging (to syslog server if available)
logging trap informational
logging facility local6

! Source interface for logging (use management interface)
! R1: logging source-interface Ethernet0/2
! R2: logging source-interface Ethernet0/2
! SW1: logging source-interface Ethernet0/3
! SW2: logging source-interface Ethernet0/3

! Enable timestamps
service timestamps log datetime msec localtime show-timezone
service timestamps debug datetime msec localtime show-timezone
```

### Logging Best Practices
- Buffer size: 51200 bytes (enough for history)
- Informational level: Captures important events without overwhelming
- Console critical: Reduces console noise
- Source interface: Uses management interface for syslog

---

## 4. Banner Configuration (REQUIRED)

### MOTD Banner (Required by Instructions)
**Per instructions**: "This network was configured using Vibe Coding with Claude Code and Ralph Wiggum in a GAIT-tracked session using pyATS MCP"

#### All Devices
```
banner motd ^
================================================================================
     This network was configured using Vibe Coding with Claude Code
     and Ralph Wiggum in a GAIT-tracked session using pyATS MCP
================================================================================
^

banner login ^
================================================================================
                          AUTHORIZED ACCESS ONLY
Unauthorized access to this device is prohibited and will be prosecuted.
All activities are monitored and logged.
================================================================================
^
```

---

## 5. Console and VTY Line Hardening

### CRITICAL: Test Before Committing
- NEVER lock ourselves out
- Test SSH access before applying VTY restrictions
- Keep Telnet as backup during configuration (remove after verification)

### Console Line Configuration

#### All Devices
```
line console 0
 exec-timeout 5 0
 logging synchronous
 stopbits 1
```

**Note**: NOT changing console password (per line 487 constraint)

### VTY Line Configuration (CAREFUL!)

#### Initial Safe Configuration
```
line vty 0 15
 exec-timeout 10 0
 logging synchronous
 transport input ssh telnet
 login local
```

#### After SSH Verified - Remove Telnet
```
line vty 0 15
 transport input ssh
```

### What We Will NOT Do (Per Instructions)
- ❌ NOT changing VTY passwords
- ❌ NOT implementing ACLs on VTY initially (risk of lockout)
- ❌ NOT changing enable password/secret
- ❌ NOT implementing AAA (could cause lockout without proper testing)

---

## 6. Service Password Encryption

### Enable Password Encryption for Existing Passwords

#### All Devices
```
service password-encryption
```

**Important**: This encrypts existing passwords with Type 7 (weak encryption), but:
- We are NOT changing the password values
- This is better than plaintext
- Meets basic security requirements
- Per line 487, we're not implementing strong passwords now

---

## 7. SNMP Security

### Disable Default Communities

#### All Devices
```
! Remove default communities if they exist
no snmp-server community public RO
no snmp-server community private RW

! If SNMP is needed, use strong community strings (we'll skip for now)
! snmp-server community STRONG_READ_ONLY RO
! snmp-server view view-name iso included
```

### SNMP Decision
- Disable default communities (public/private)
- Do NOT configure new SNMP community (not needed for lab)
- If needed later, use SNMPv3

---

## 8. Spanning Tree Security (Switches Only)

### BPDU Guard
**Already planned in spanning_tree_design.md**

```
! SW1 Eth0/1, SW2 Eth0/0 (access ports)
interface Ethernet0/x
 spanning-tree bpduguard enable
```

### PortFast
**Already planned in spanning_tree_design.md**

```
! Access ports only
interface Ethernet0/x
 spanning-tree portfast
```

### Root Guard (Optional)
```
! On trunk ports to routers (optional, not critical)
interface Ethernet0/0
 spanning-tree guard root
```

---

## 9. Port Security (Switches - Access Ports)

### Implement on Access Ports

#### SW1 Ethernet0/1 (VLAN 10 access)
```
interface Ethernet0/1
 switchport mode access
 switchport access vlan 10
 switchport port-security
 switchport port-security maximum 2
 switchport port-security violation restrict
 switchport port-security mac-address sticky
 switchport port-security aging time 5
 switchport port-security aging type inactivity
```

#### SW2 Ethernet0/0 (VLAN 20 access)
```
interface Ethernet0/0
 switchport mode access
 switchport access vlan 20
 switchport port-security
 switchport port-security maximum 2
 switchport port-security violation restrict
 switchport port-security mac-address sticky
 switchport port-security aging time 5
 switchport port-security aging type inactivity
```

### Port Security Options
- Maximum 2 MACs: Allows one device plus one backup/VM
- Violation restrict: Logs but doesn't shut down port
- Sticky MACs: Learns and saves MAC addresses
- Aging: Removes inactive MACs after 5 minutes

---

## 10. NTP Configuration (Optional)

### If NTP Server Available
```
! Configure NTP server
ntp server <ntp-server-ip>

! NTP authentication (optional)
! ntp authenticate
! ntp authentication-key 1 md5 <key>
! ntp trusted-key 1
! ntp server <ntp-server-ip> key 1
```

**Decision**: Skip NTP for now (no server specified in requirements)

---

## Security Controls NOT Implemented (Per Instructions)

### Password/Credential Changes (Line 487 Constraint)
- ❌ NOT changing enable password/secret
- ❌ NOT changing username passwords
- ❌ NOT implementing strong password policy
- ❌ NOT changing console passwords
- ❌ NOT changing VTY passwords
- ❌ NOT updating pyATS testbed file (not needed)

### AAA Configuration (Risk of Lockout)
- ❌ NOT implementing AAA new-model
- ❌ NOT implementing AAA authentication
- ❌ NOT implementing AAA authorization
- ❌ Risk: Could lock us out without proper RADIUS/TACACS+ server

### ACLs on VTY Lines (Risk of Lockout)
- ❌ NOT implementing VTY access-class initially
- ❌ Risk: Could block management access
- ❌ Can add later after thorough testing

---

## Implementation Sequence (By Phase)

### Phase 1: Low-Risk Changes
1. Banner configuration (MOTD and login)
2. Service password-encryption
3. Disable unnecessary services (HTTP, CDP, etc.)
4. Logging configuration
5. Service tcp-keepalives

### Phase 2: SSH Hardening
1. Generate RSA keys (if needed)
2. ip ssh version 2
3. ip ssh time-out 60
4. ip ssh authentication-retries 3
5. TEST SSH access

### Phase 3: VTY Hardening (After SSH Test)
1. Configure exec-timeout on VTY
2. Ensure logging synchronous
3. TEST SSH still works
4. Remove Telnet: transport input ssh
5. TEST SSH still works

### Phase 4: Switch Security (Switches Only)
1. PortFast on access ports
2. BPDU Guard on access ports
3. Port security on access ports
4. Test connectivity

### Phase 5: Verification
1. Verify all security controls applied
2. Test SSH access from management network
3. Verify logging is working
4. Verify banners display
5. Verify services are disabled

---

## Testing Protocol

### After EACH Security Change
1. Test SSH connectivity
2. Test enable access
3. Verify pyATS can still connect
4. Run pyATS commands to verify
5. If locked out: Use GAIT to revert immediately

### Critical Testing Commands
```
! From management workstation
ssh cisco@10.10.20.171  # Test R1
ssh cisco@10.10.20.172  # Test R2
ssh cisco@10.10.20.173  # Test SW1
ssh cisco@10.10.20.174  # Test SW2
```

---

## Rollback Plan

### If Locked Out
1. **IMMEDIATE**: gait_revert to previous commit
2. gait_resume to restore state
3. Diagnose issue
4. Create new branch to test fix
5. Re-apply carefully

### Prevention
- Apply changes incrementally
- Test after each change
- Use GAIT commits frequently
- Keep console access available
- Don't remove Telnet until SSH is fully verified

---

## Final Security Posture

### What We WILL Achieve
✅ SSH version 2 enforced
✅ Telnet disabled (after SSH verification)
✅ HTTP/HTTPS servers disabled
✅ CDP disabled
✅ Comprehensive logging configured
✅ Security banners implemented
✅ Service password encryption enabled
✅ SNMP default communities removed
✅ Spanning tree security (BPDU Guard, PortFast)
✅ Port security on access ports
✅ Console/VTY exec timeouts configured
✅ Unnecessary services disabled

### What We Will NOT Achieve (Per Constraints)
❌ Strong password policy (not changing passwords)
❌ AAA authentication (risk of lockout)
❌ VTY ACLs (risk of lockout)
❌ Enable secret with strong password (not allowed)

### Security Level Achieved
**CCIE-Level Configuration** (with documented constraints):
- All non-password security controls implemented
- Professional-grade service hardening
- Comprehensive logging and monitoring
- Spanning tree and port security (switches)
- Safe VTY configuration without lockout risk
- Ready for password changes when approved

---

## Verification Commands

```
! Verify SSH version
show ip ssh

! Verify services disabled
show run | include ^no ip http
show run | include ^no cdp

! Verify banners
show run | section banner

! Verify logging
show logging
show run | section logging

! Verify VTY configuration
show run | section line vty

! Verify port security (switches)
show port-security
show port-security address

! Verify password encryption enabled
show run | include service password-encryption
```

This security hardening plan provides CCIE-level security while respecting the constraint of not changing passwords or secrets.

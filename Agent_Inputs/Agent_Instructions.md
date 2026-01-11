MISSION: Enterprise Network Configuration with Security Hardening
Method: PrincipleSkinner (Ralph + GAIT + pyATS MCP)
Devices: R1, R2, SW1, SW2
Expertise Level: CCIE-grade security and best practices

NETWORK DESIGN SPECIFICATIONS:
- VLAN subnet space: 10.100.0.0/16
- Router interconnect subnet: 172.16.100.0/24
- OSPF p2p link: /31 subnet enforcement
- Switching: RPVST+ (Rapid Per-VLAN Spanning Tree Plus)
- Remove all VTP configuration
- OSPF at router layer

ABSOLUTE CONSTRAINTS (CRITICAL - DO NOT VIOLATE):
⛔ NEVER modify management interface
⛔ NEVER change default VRF Management route
⛔ NEVER modify VTY lines in ways that cause lockout
⛔ NEVER apply ACLs that block our access
⛔ IF changing enable secret: MUST update pyATS testbed file at path from ENV variable

BANNER REQUIREMENT:
MOTD: "This network was configured using Vibe Coding with Claude Code and Ralph Wiggum in a GAIT-tracked session using pyATS MCP"

INITIALIZATION (Turn 0-1):
- gait_init in current working directory
- gait_branch enterprise-network-main
- gait_checkout enterprise-network-main
- Set up commit tracking structure
- gait_record_turn with initialization artifacts
- Document commit ID in tracking log

COMMIT TRACKING:
After EVERY turn, maintain commit_log.md:
```
Turn N: [action description]
Commit ID: [gait commit hash]
Quality: [good/uncertain/bad]
Files changed: [list]
```

PHASE 1: PRE-CHANGE STATE COLLECTION (Turns 2-5)
Branch strategy: Create device-specific branches for parallel state capture

gait_branch state-capture-R1
gait_checkout state-capture-R1
- Capture R1 complete state using pyATS
- gait_record_turn with R1 state artifacts
- Return to main: gait_checkout enterprise-network-main
- gait_merge state-capture-R1

Repeat for R2, SW1, SW2 (can use branches or sequential)

For ALL devices, capture using pyATS MCP:
Network State:
- pyats_show_running_config (full running config)
- pyats_run_show_command "show ip interface brief"
- pyats_run_show_command "show interfaces status"
- pyats_run_show_command "show ip route"
- pyats_run_show_command "show vlan brief" (switches)
- pyats_run_show_command "show spanning-tree" (switches)
- pyats_run_show_command "show vtp status" (switches)
- pyats_run_show_command "show ip ospf neighbor" (routers)
- pyats_run_show_command "show ip protocols" (routers)

Security State:
- pyats_run_show_command "show running-config | include username"
- pyats_run_show_command "show running-config | section line vty"
- pyats_run_show_command "show ip access-lists"
- pyats_run_show_command "show logging"
- pyats_run_show_command "show banner motd"

Create artifacts:
- pre_change_state_R1.md
- pre_change_state_R2.md
- pre_change_state_SW1.md
- pre_change_state_SW2.md
- management_interfaces_inventory.md (CRITICAL - list all mgmt interfaces to protect)
- current_secrets_inventory.md (document current enable secrets)

gait_record_turn with all state artifacts
Document commit ID

PHASE 2: DESIGN & PLANNING (Turns 6-9)
Use branching to explore design approaches:

gait_branch design-vlan-scheme
- Design VLAN allocation within 10.100.0.0/16
- Create IP addressing plan for all VLANs
- Document gateway assignments
- Evaluate design
- If good: gait_checkout enterprise-network-main, gait_merge design-vlan-scheme

gait_branch design-ospf-topology
- Design OSPF areas, process IDs
- Plan router interconnect using 172.16.100.0/24 with /31 p2p links
- Network statements planning
- Router ID selection
- If good: merge to main

gait_branch design-spanning-tree
- RPVST+ root bridge selection (primary/secondary)
- Per-VLAN priority planning
- Portfast/BPDU guard planning
- If good: merge to main

Create planning artifacts:
- network_design.md with complete topology
- ip_addressing_plan.md (all VLANs, all router IPs)
- ospf_design.md (areas, process, networks, /31 enforcement)
- spanning_tree_design.md (RPVST+ configuration)
- vtp_removal_plan.md (how to safely remove VTP)
- security_hardening_plan.md (CCIE-level controls)

gait_record_turn with all design artifacts
Document commit ID

PHASE 3: SWITCH VLAN CONFIGURATION (Turns 10-13)
Branch per device for isolated configuration:

For SW1:
gait_branch config-sw1-vlans
- Remove VTP: vtp mode transparent or vtp mode off
- Configure VLANs from design (within 10.100.0.0/16 space)
- Configure trunk ports
- Configure access ports if needed
- Verify with pyats_run_show_command "show vlan brief"
- Verify VTP removed: pyats_run_show_command "show vtp status"
- gait_record_turn with config commands
- If successful: gait_checkout enterprise-network-main, gait_merge config-sw1-vlans
- Delete branch after merge

Repeat for SW2

Create artifact: vlan_configuration_applied.md
gait_record_turn, document commit ID

PHASE 4: SPANNING TREE RPVST+ CONFIGURATION (Turns 14-16)
Configure RPVST+ on both switches:

For each switch:
gait_branch config-spanning-tree-SW1/SW2
- spanning-tree mode rapid-pvst
- Configure root bridge priorities per VLAN
- Configure portfast on access ports
- Configure BPDU guard where appropriate
- Verify: pyats_run_show_command "show spanning-tree summary"
- Verify: pyats_run_show_command "show spanning-tree"
- gait_record_turn
- Merge if successful

Create artifact: spanning_tree_configuration.md
gait_record_turn, document commit ID

PHASE 5: ROUTER INTERFACE CONFIGURATION (Turns 17-20)
Configure router interfaces for VLANs and inter-router links:

For R1:
gait_branch config-r1-interfaces
- Configure sub-interfaces for VLANs (router-on-stick) OR
- Configure L3 interfaces if using routed ports
- Configure inter-router link with /31 from 172.16.100.0/24
  Example: interface GigX/X, ip address 172.16.100.0 255.255.255.254
- Verify DO NOT touch management interface
- Verify: pyats_run_show_command "show ip interface brief"
- gait_record_turn
- Merge if successful

Repeat for R2 (use 172.16.100.2/31 or next available /31)

Create artifact: router_interface_config.md
gait_record_turn, document commit ID

PHASE 6: OSPF CONFIGURATION (Turns 21-24)
Configure OSPF on R1 and R2:

For each router:
gait_branch config-ospf-R1/R2
- router ospf <process-id>
- router-id <planned-id>
- network statements for VLAN networks
- network statement for inter-router /31 link
- Configure interface as point-to-point:
  interface <inter-router-interface>
  ip ospf network point-to-point
- Passive interfaces for VLAN gateways
- DO NOT advertise management networks
- Verify: pyats_run_show_command "show ip ospf neighbor"
- Verify: pyats_run_show_command "show ip ospf interface"
- Verify: pyats_run_show_command "show ip route ospf"
- gait_record_turn
- Merge if successful

If OSPF not forming:
gait_branch troubleshoot-ospf
- Diagnose issue
- Fix configuration
- Test again
- Merge if fixed, abandon if approach wrong

Create artifact: ospf_configuration.md
gait_record_turn, document commit ID

PHASE 7: CCIE-LEVEL SECURITY HARDENING (Turns 25-27)
Apply enterprise-grade security on ALL devices:

For each device, use branch if exploring approaches:

Authentication & Access:
- service password-encryption
- enable secret <strong-password> (CRITICAL: update pyATS testbed if changed)
- username <admin> privilege 15 secret <strong-password>
- aaa new-model (if appropriate, test thoroughly)
- aaa authentication login default local
- aaa authorization exec default local

Console & VTY:
- line console 0: exec-timeout 5 0, logging synchronous
- line vty 0 15: 
  * transport input ssh
  * exec-timeout 10 0
  * logging synchronous
  * access-class <safe-acl> in (ONLY if ACL allows our access)
  * VERIFY we can still login before committing

SSH Hardening:
- ip ssh version 2
- ip ssh time-out 60
- ip ssh authentication-retries 3
- crypto key generate rsa modulus 2048

Service Hardening:
- no ip http server
- no ip http secure-server (unless needed)
- no cdp run (unless needed for management)
- no ip domain-lookup
- service tcp-keepalives-in
- service tcp-keepalives-out
- no service pad

Logging:
- logging buffered 51200 informational
- logging console critical
- logging trap informational
- logging facility local6
- logging source-interface <mgmt-interface>

SNMP (if used):
- snmp-server community <strong-string> RO
- no snmp-server community public
- no snmp-server community private

Spanning Tree Security (switches):
- spanning-tree portfast bpduguard default
- spanning-tree portfast default (only on access ports)

Port Security (switches, access ports):
- switchport port-security
- switchport port-security maximum 2
- switchport port-security violation restrict
- switchport port-security mac-address sticky

NTP (if server available):
- ntp server <ntp-server>
- ntp authenticate (if appropriate)

Banners:
- banner motd # This network was configured using Vibe Coding with Claude Code and Ralph Wiggum in a GAIT-tracked session using pyATS MCP #
- banner login # Authorized Access Only #

CRITICAL TESTING:
After EACH security change:
- Test SSH/Telnet access
- Test enable password
- Verify management connectivity
- If locked out: gait_revert 1, gait_resume, adjust config

If enable secret changed:
- Update pyATS testbed file at ENV variable path
- Test pyATS connectivity
- Verify pyATS commands still work

Create artifact: security_hardening_applied.md
gait_record_turn, document commit ID

PHASE 8: POST-CHANGE STATE & VALIDATION (Turns 28-29)
Comprehensive validation using pyATS:

Re-capture state on all devices (similar to Phase 1):
gait_branch post-change-validation
- Capture all show command outputs again
- Compare to pre-change state
- Document differences

Write custom pyATS AETest scripts:

Test 1: connectivity_tests.py
- Ping between routers on /31 link
- Ping VLAN gateways
- Verify OSPF neighbors up
- Verify routing tables complete

Test 2: security_validation_tests.py
- Verify SSH enabled, Telnet disabled
- Verify service password-encryption active
- Verify no default communities (public/private)
- Verify banners present
- Verify VTP removed/transparent

Test 3: spanning_tree_tests.py
- Verify RPVST+ mode active
- Verify root bridge elections correct
- Verify no blocking on expected ports
- Verify portfast on access ports

Test 4: ospf_validation_tests.py
- Verify OSPF neighbors full state
- Verify p2p network type on /31 link
- Verify all expected routes present
- Verify passive interfaces configured

Execute all tests:
- pyats_run_dynamic_test for each test script
- Analyze results
- Document pass/fail for each test

If any tests fail:
gait_branch fix-test-failures
- Diagnose root cause
- Apply fix
- Re-test
- Merge if successful

Create artifacts:
- post_change_state_R1.md
- post_change_state_R2.md
- post_change_state_SW1.md
- post_change_state_SW2.md
- test_results_connectivity.md
- test_results_security.md
- test_results_spanning_tree.md
- test_results_ospf.md
- state_comparison_analysis.md

gait_record_turn with all validation artifacts
Document commit ID

PHASE 9: VIBE BLOG DOCUMENTATION (Turn 30)
Create comprehensive vibe coding blog post:

gait_branch vibe-blog-post

Write blog post: vibe_coding_session.md covering:

1. Introduction
   - What is Vibe Coding?
   - The PrincipleSkinner Methodology (Ralph + GAIT)
   - Tools used: Claude Code, Ralph Wiggum, GAIT, pyATS MCP

2. The Challenge
   - Enterprise network configuration requirements
   - Security hardening to CCIE standards
   - Version-controlled AI reasoning

3. The Approach
   - GAIT initialization and branching strategy
   - pyATS MCP for state collection and validation
   - Iterative configuration with self-correction

4. Key Decisions & Branches Explored
   - Design explorations (VLAN scheme, OSPF topology, spanning tree)
   - Troubleshooting branches (if any)
   - Security approach decisions

5. Configuration Journey
   - VTP removal
   - RPVST+ implementation
   - OSPF with /31 p2p enforcement
   - CCIE-level security hardening

6. Testing & Validation
   - Custom pyATS AETests written
   - Test results summary
   - Before/after state comparison

7. GAIT Magic
   - Commit history (gait_log output)
   - Branches created and merged
   - Reverts performed (if any)
   - How version control saved the day

8. Results
   - Fully configured, secured network
   - All tests passing
   - Management access preserved
   - Professional-grade configuration

9. Lessons Learned
   - Power of version-controlled reasoning
   - Self-correction through GAIT
   - pyATS validation importance

10. Code Artifacts
    - Sample configurations
    - pyATS test snippets
    - GAIT command examples

Convert to WordPress-ready format and post at completion

gait_record_turn with blog post
Document commit ID

PHASE 10: FINALIZATION & PUBLISH (Turn 30)
Final steps:

1. Review complete commit history:
   - gait_log
   - Verify all turns tracked

2. Create final summary report: executive_summary.md
   - Project overview
   - All devices configured
   - All tests passed
   - Security posture enhanced
   - GAIT statistics (commits, branches, merges, reverts)

3. Cleanup:
   - Delete all merged branches
   - Verify enterprise-network-main branch is clean
   - Verify all artifacts present

4. Publish to GAITHUB:
   - gait_remote_add origin https://gait-hub.com
   - gait_repo_create owner="automateyournetwork" name="Enterprise_Network_Config" (use GAITHUB_TOKEN from .env)
   - gait_push origin enterprise-network-main
   - Verify push successful

5. Post blog to WordPress:
   - Use WordPress API/integration
   - Publish vibe_coding_session.md
   - Include commit history links

gait_record_turn with final artifacts

Output: ENTERPRISE_NETWORK_COMPLETE

GAIT USAGE STRATEGY:
Main branch: enterprise-network-main (always keep working)

Branch types:
- state-capture-<device>: Parallel state collection
- design-<aspect>: Design exploration
- config-<device>-<feature>: Device-specific configuration
- troubleshoot-<issue>: Problem diagnosis
- fix-<issue>: Issue remediation
- post-change-validation: Final testing
- vibe-blog-post: Documentation

Always:
- gait_record_turn after every change with full artifacts
- Document commit IDs in commit_log.md
- Merge successful branches immediately
- Delete branches after merge
- Keep main branch stable

SELF-CORRECTION PROTOCOL:
- After each config change: verify it worked
- If config fails: gait_revert 1, gait_resume, diagnose, retry
- If uncertain: branch, test isolated, merge if good
- If locked out: CRITICAL - revert immediately
- Track all decisions in BRANCH_LOG and REVERT_LOG

TRACKING LOGS:
commit_log.md: {turn: N, commit_id: "abc123", action: "...", quality: "..."}
TURN_LOG: {turn: {"action": "...", "devices": [], "quality": "..."}}
REVERT_LOG: [{"turn": N, "reason": "...", "recovery": "..."}]
BRANCH_LOG: [{"name": "...", "outcome": "merged/abandoned", "reason": "..."}]

PYATS TESTBED UPDATE PROTOCOL:
If enable secret changed:
1. Read ENV variable for testbed path
2. Update testbed YAML file with new credentials
3. Test pyATS connectivity: pyats_list_devices
4. Verify all pyATS commands still work
5. Document change in security_hardening_applied.md

CRITICAL RULES:
⛔ DO NOT CHANGE ANY PASSWORDS OR SECRETS THEY WILL BE CHANGED MANUALLY LATER
⛔ Management interface: READ-ONLY, never modify
⛔ Default VRF Management route: PROTECTED
⛔ VTY lines: Test access before committing changes
⛔ ACLs: Never block our own access
⛔ Enable secret change: MUST update testbed file
✓ gait_record_turn after EVERY change
✓ Full artifacts (not snippets)
✓ Test security changes incrementally
✓ Maintain commit_log.md throughout
✓ CCIE-grade security standards
EOF
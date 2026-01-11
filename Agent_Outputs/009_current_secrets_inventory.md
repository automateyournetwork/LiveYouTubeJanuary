# Current Secrets Inventory

## CRITICAL NOTE
Per Agent Instructions Line 487: **DO NOT CHANGE ANY PASSWORDS OR SECRETS - THEY WILL BE CHANGED MANUALLY LATER**

This document records current authentication configurations for reference only. We will NOT modify these during this configuration session.

## R1 Current Credentials
- Enable password: cisco (plaintext, type 0)
- Username: cisco / Password: cisco (plaintext, type 0)
- Username: admin / Privilege: 15 / Password: admin (plaintext, type 0)
- Service password-encryption: **NOT enabled**
- Line console: password cisco
- Line vty: password cisco, login local

## R2 Current Credentials
- Enable password: cisco (plaintext, type 0)
- Username: cisco / Password: cisco (plaintext, type 0)
- Service password-encryption: **NOT enabled**
- Line console: password cisco
- Line vty: password cisco, login local

## SW1 Current Credentials
- Enable password: cisco (plaintext, type 0)
- Username: cisco / Privilege: 15 / Password: cisco (plaintext, type 0)
- Service password-encryption: **NOT enabled**
- Line console: no password configured (exec-timeout 0 0)
- Line vty: exec-timeout 0 0, login local

## SW2 Current Credentials
- Enable password: cisco (plaintext, type 0)
- Username: cisco / Privilege: 15 / Password: cisco (plaintext, type 0)
- Service password-encryption: **NOT enabled**
- Line console: no password configured (exec-timeout 0 0)
- Line vty: exec-timeout 0 0, login local

## pyATS Testbed Credentials
Current credentials being used by pyATS MCP:
- Username: cisco
- Password: cisco (assumed)
- Enable password: cisco

## Security Hardening Plan (Modified per Instructions)
**IMPORTANT**: We will NOT implement the following during this session:
- ~~service password-encryption~~ (will be added but no password changes)
- ~~enable secret changes~~ (NO - per line 487)
- ~~username password changes~~ (NO - per line 487)
- ~~strong password policies~~ (NO - per line 487)

Instead, we will focus on:
- Service password-encryption (without changing existing passwords)
- SSH version 2 enforcement
- Disable insecure services (HTTP, Telnet where appropriate)
- Configure logging
- Configure banners
- Implement other security controls that don't involve credential changes

## Testbed Update Protocol (If Needed - But We Won't Need It)
If enable secret were to be changed (which we WON'T do):
1. Check ENV variable for testbed path
2. Update testbed YAML with new credentials
3. Test pyATS connectivity
4. Verify all commands still work
5. Document in security_hardening_applied.md

# Pre-Pentest Domain Audit Checklist

## 1. Active Directory — Identity & Access

### 1.1 Privileged Accounts
- [ ] Enumerate Domain Admins, Enterprise Admins, Schema Admins membership
- [ ] Identify nested group membership granting indirect privileged access
- [ ] Review Backup Operators, Account Operators, Server Operators membership
- [ ] Check for non-default accounts with DCSync rights (Replicating Directory Changes)
- [ ] Identify accounts with AdminCount=1 that are no longer privileged (orphaned AdminSDHolder)

### 1.2 Service Accounts
- [ ] Enumerate accounts with SPNs set (Kerberoastable)
- [ ] Check for service accounts in privileged groups
- [ ] Identify service accounts with non-expiring passwords
- [ ] Review managed service accounts (gMSA) vs legacy service accounts

### 1.3 User Hygiene
- [ ] Identify accounts that have never logged in
- [ ] Identify accounts inactive for 90+ days
- [ ] Check for accounts with "password never expires" flag
- [ ] Check for accounts with "do not require Kerberos pre-authentication" (AS-REP roastable)
- [ ] Identify accounts with reversible encryption enabled
- [ ] Review accounts with "store password using reversible encryption"

### 1.4 Computer Accounts
- [ ] Identify stale computer accounts (90+ days inactive)
- [ ] Check for computers running unsupported OS
- [ ] Identify computers with unconstrained delegation
- [ ] Identify computers with constrained delegation (and protocol transition)

### 1.5 Delegation
- [ ] Map all unconstrained delegation (users and computers)
- [ ] Map all constrained delegation with protocol transition
- [ ] Map resource-based constrained delegation (RBCD) configurations
- [ ] Verify delegation is scoped to required services only

---

## 2. Password & Authentication Policy

### 2.1 Domain Password Policy
- [ ] Document default domain password policy (length, complexity, lockout)
- [ ] Enumerate fine-grained password policies (PSOs) and their targets
- [ ] Check for gaps — groups or users not covered by any FGPP

### 2.2 Kerberos Configuration
- [ ] Verify Kerberos ticket lifetime settings (TGT/TGS)
- [ ] Check for RC4 (ArcFour) encryption still enabled
- [ ] Review krbtgt account last password change date
- [ ] Check for AES encryption enforcement

### 2.3 LAPS
- [ ] Verify LAPS (or Windows LAPS) deployment coverage
- [ ] Check who can read LAPS passwords
- [ ] Identify machines missing LAPS

### 2.4 Credential Storage
- [ ] Check for credentials in GPO preferences (cpassword)
- [ ] Search SYSVOL for scripts containing plaintext credentials
- [ ] Check for credential caching settings (CachedLogonsCount)

---

## 3. Group Policy

### 3.1 GPO Security
- [ ] Identify GPOs that grant local admin rights
- [ ] Review GPOs with logon/startup scripts
- [ ] Check for GPOs deploying scheduled tasks
- [ ] Identify GPOs with restricted groups settings
- [ ] Review GPO permissions — who can edit which GPOs

### 3.2 Security Settings via GPO
- [ ] Verify audit policy settings (logon events, privilege use, account management)
- [ ] Check User Rights Assignments (SeDebugPrivilege, SeImpersonatePrivilege, etc.)
- [ ] Review Windows Firewall GPO settings
- [ ] Check PowerShell execution policy and logging (ScriptBlock, Module, Transcription)

---

## 4. Network & Protocol Configuration

### 4.1 Signing & Channel Binding
- [ ] Check SMB signing enforcement (DCs and member servers)
- [ ] Check LDAP signing requirements
- [ ] Check LDAP channel binding settings
- [ ] Verify NTLMv1 is disabled (LmCompatibilityLevel)

### 4.2 Network Shares
- [ ] Enumerate shares accessible to "Domain Users" or "Authenticated Users"
- [ ] Identify shares with sensitive data (scripts, configs, backups)
- [ ] Check for writable shares by non-admin users
- [ ] Review NETLOGON and SYSVOL permissions

### 4.3 DNS
- [ ] Check for DNS zone transfer permissions
- [ ] Identify stale DNS records
- [ ] Review DNS update permissions (secure vs unsecure)
- [ ] Check for WPAD record presence

### 4.4 Network Segmentation
- [ ] Document VLAN/subnet segmentation between workstations, servers, DCs
- [ ] Verify firewall rules between tiers (if tiered admin model exists)
- [ ] Check if management ports (RDP, WinRM, SSH) are broadly accessible

---

## 5. Active Directory Certificate Services (AD CS)

- [ ] Enumerate certificate templates and enrollment permissions
- [ ] Check for ESC1 — templates allowing user-supplied SANs
- [ ] Check for ESC2 — templates with overly broad EKUs
- [ ] Check for ESC3 — enrollment agent abuse
- [ ] Check for ESC4 — vulnerable template ACLs
- [ ] Check for ESC6 — EDITF_ATTRIBUTESUBJECTALTNAME2 on CA
- [ ] Check for ESC7 — vulnerable CA ACLs
- [ ] Check for ESC8 — NTLM relay to HTTP enrollment endpoints
- [ ] Review CA certificate validity and chain

---

## 6. Domain & Forest Trust

- [ ] Enumerate all domain and forest trusts
- [ ] Check trust direction and transitivity
- [ ] Verify SID filtering is enabled on external trusts
- [ ] Review selective authentication settings
- [ ] Identify cross-trust privileged access

---

## 7. Patch & Vulnerability Posture

- [ ] Verify domain controllers are current on OS patches
- [ ] Check for known critical AD CVEs (ZeroLogon, PetitPotam, PrintNightmare, etc.)
- [ ] Review antivirus/EDR coverage across domain-joined machines
- [ ] Verify Print Spooler service is disabled on DCs
- [ ] Check for WebClient service enabled (for coercion attacks)

---

## 8. Logging & Detection Readiness

- [ ] Verify Windows Event Forwarding or SIEM collection is active
- [ ] Confirm advanced audit policy is applied (not legacy audit policy)
- [ ] Check that Kerberos service ticket events (4769) are logged
- [ ] Verify PowerShell ScriptBlock logging is enabled
- [ ] Confirm credential validation events (4776) are captured
- [ ] Review log retention periods

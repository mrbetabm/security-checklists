# Active Directory Hardening Checklist

For IT teams and administrators of their own domain. Test changes on a pilot group first: some of these settings can break old systems.

## 1. Privileged accounts

☐ Keep Domain Admins, Enterprise Admins and Schema Admins as small as possible

☐ Use separate accounts for daily work and for administration

☐ Never sign in to workstations with a Domain Admin account

☐ Put privileged accounts in Protected Users and require multi-factor authentication

☐ Use LAPS so every local administrator password is different

## 2. Passwords and Kerberos

☐ Require long passwords and block common or breached ones

☐ Move service accounts to group Managed Service Accounts where possible

☐ Find accounts with service principal names and give them long random passwords (Kerberoasting)

☐ Require Kerberos pre-authentication on every account (AS-REP roasting)

☐ Remove unconstrained delegation

☐ Reset the krbtgt password on a planned schedule, twice with a safe gap

## 3. Protocols

☐ Require SMB signing

☐ Require LDAP signing and channel binding

☐ Disable LLMNR and NetBIOS name resolution

☐ Disable SMBv1 and NTLMv1, and audit remaining NTLM use

☐ Disable the Print Spooler service on domain controllers

## 4. Permissions, GPOs and certificates

☐ Review ACLs for unexpected rights on users, groups and organisational units

☐ Check who can edit Group Policy objects

☐ Remove passwords stored in SYSVOL or scripts

☐ Review AD CS certificate templates and web enrolment for unsafe settings

☐ Review domain and forest trusts

## 5. Monitoring and recovery

☐ Patch domain controllers quickly

☐ Alert on changes to privileged groups and unusual Kerberos requests

☐ Disable stale user and computer accounts

☐ Keep an offline backup of domain controllers and practise forest recovery

Need help? https://bugpentest.com | https://www.fiverr.com/adhikary2019 | https://www.upwork.com/freelancers/~01fa1215fafe8fd56b

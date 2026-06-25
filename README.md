# Windows Server RDS Learning Path 37 — Apply RDS User Rights Assignments

**Level:** Advanced · **Module:** 37/70

## Goal
Configure RDS-specific user rights through GPO and validate allowed and denied sign-ins.

## Setup
1. Export the current local security policy.
2. In the RDS baseline GPO configure **Allow log on through Remote Desktop Services** for approved groups and required recovery administrators.
3. Configure Deny rights for identities that must never sign in.
4. Link only to the RDS Servers OU.
5. Refresh policy and test one allowed and one denied account.
6. Verify the recovery path remains available.

```powershell
secedit.exe /export /cfg "$env:TEMP\rights-before.inf"
gpupdate.exe /force
gpresult.exe /scope computer /r
whoami.exe /priv
```

## Evidence
Store rights before/after, GPO report, allowed/denied sign-in tests, recovery validation and Security events under `evidence/`.

## Troubleshooting
Deny rights override allow rights. Review all applicable GPOs, nesting and policy precedence before changing the setting.

## Security
Assign rights to groups, not individual users. Test narrowly to avoid administrative lockout.

## Rollback
Restore the exported/recorded rights through the GPO and validate recovery access.

## Next
`Windows-Server-RDS-Learning-Path-38-Enforce-Network-Level-Authentication`

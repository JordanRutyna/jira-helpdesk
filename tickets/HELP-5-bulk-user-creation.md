# HELP-005 - Bulk user creation required for new department intake

| Field | Value |
|---|---|
| Category | Account Management |
| Priority | Medium |
| Status | Resolved |
| Date Opened | 2026-04-07 |
| Date Closed | 2026-04-07 |
| Reported By | jrutyna-admin |
| Assigned To | jrutyna-admin |

---

## Description

Request received to provision five new domain user accounts across the IT and HR departments as part of a department intake. Creating accounts individually via ADUC would be time-consuming and error-prone at this volume, so a scripted approach was used.

---

## Steps Taken

1. Prepared a CSV file (users.csv) with columns for first name, last name, username, department, OU, and security group
2. Populated the CSV with the five new users: sconnor, mtorres, lpark, dchen, tbaker
3. Ran New-BulkUsers.ps1 on DC01, which reads the CSV and creates each account in the correct OU with the correct group membership and a temporary password
4. Encountered an error on first run: accounts were created but left disabled due to a password complexity mismatch between the script and the domain GPO
5. Resolved by correcting the temporary password in the script to meet the 10-character minimum and running Set-ADAccountPassword and Enable-ADAccount to fix the affected accounts
6. Re-ran the script and confirmed all five accounts were created, enabled, and correctly placed
7. Verified by logging into CLIENT01 as one of the new users

---

## Resolution

All five accounts successfully provisioned using New-BulkUsers.ps1. Accounts are enabled, placed in the correct OUs, added to the appropriate security groups, and configured to require a password change on first logon.

---

## Root Cause

Initial script failure was caused by a hardcoded temporary password that did not meet the domain minimum password length of 10 characters set by the Security Baseline GPO. The New-ADUser cmdlet creates the account object before applying the password, leaving a disabled orphan account when the password step fails.

---

## Prevention

Always validate that hardcoded passwords in provisioning scripts meet the current domain password policy before running. Script has been updated to use a compliant password. Consider pulling the minimum password length dynamically from the domain policy in future script versions.

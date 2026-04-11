# HELP-003 - New hire account provisioning request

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

Request received to provision a new domain account for an incoming HR department hire. Account required appropriate OU placement, security group membership, and a temporary password with forced reset on first logon.

---

## Steps Taken

1. Opened Active Directory Users and Computers on DC01
2. Created new user account (nhire) in the HR_Department OU
3. Set a temporary password meeting the domain complexity requirements (min 10 characters)
4. Enabled the option "User must change password at next logon"
5. Added nhire to the HR_Staff security group via the Member Of tab
6. Logged into CLIENT01 as nhire to verify the account was active and the forced password change prompt appeared on first login

---

## Resolution

Account successfully provisioned and verified end-to-end. User nhire can log into domain machines and is a member of the HR_Staff group, granting appropriate access for their role.

---

## Root Cause

N/A - planned service request, no fault involved.

---

## Prevention

N/A - standard onboarding procedure. Consider automating new hire provisioning using New-BulkUsers.ps1 for larger onboarding batches.

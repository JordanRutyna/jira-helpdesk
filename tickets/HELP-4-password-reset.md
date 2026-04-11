# HELP-004 - Password reset request for domain user

| Field | Value |
|---|---|
| Category | Account Management |
| Priority | Low |
| Status | Resolved |
| Date Opened | 2026-04-07 |
| Date Closed | 2026-04-07 |
| Reported By | alee |
| Assigned To | jrutyna-admin |

---

## Description

User alee submitted a request to have their domain password reset after forgetting their current credentials. User was unable to log into CLIENT01 and required a temporary password to regain access.

---

## Steps Taken

1. Verified the identity of the requesting user before proceeding
2. Opened Active Directory Users and Computers on DC01
3. Located alee in the IT_Department OU
4. Right-clicked the account and selected Reset Password
5. Set a temporary password meeting domain complexity requirements
6. Checked "User must change password at next logon" to ensure the user sets their own password immediately
7. Advised the user to log in and complete the password change prompt
8. Confirmed with the user that login was successful and new password was set

---

## Resolution

Password reset successfully via ADUC. User logged into CLIENT01, completed the forced password change on first logon, and confirmed access was restored.

---

## Root Cause

User forgot their current domain password. No security concern identified.

---

## Prevention

Advise users to update their password before the 90-day maximum age policy forces an expiration. Consider implementing a self-service password reset solution to reduce helpdesk volume for routine reset requests.

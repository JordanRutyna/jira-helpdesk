# HELP-001 - User account locked out after failed login attempts

| Field | Value |
|---|---|
| Category | Account Management |
| Priority | High |
| Status | Closed |
| Date Opened | 2026-04-07 |
| Date Closed | 2026-04-07 |
| Reported By | jsmith |
| Assigned To | jrutyna-admin |

---

## Description

User jsmith reported being unable to log into their workstation (CLIENT01). The login screen displayed an error indicating the account was locked. The user confirmed they had entered their password incorrectly several times before the lockout occurred.

---

## Steps Taken

1. Received ticket and confirmed account status in Active Directory Users and Computers (ADUC) on DC01
2. Located jsmith in the IT_Department OU
3. Right-clicked the account, opened Properties, and navigated to the Account tab
4. Confirmed the account was locked (checkbox was ticked)
5. Unlocked the account and advised the user to attempt login
6. Confirmed with the user that login was successful

---

## Resolution

Account unlocked via ADUC on DC01. User was able to log in successfully on CLIENT01 after the unlock was applied.

---

## Root Cause

The domain Security Baseline GPO enforces an account lockout threshold of 5 invalid login attempts. The user exceeded this threshold, triggering an automatic lockout as designed.

---

## Prevention

Advised the user to use the "I forgot my password" workflow before their next lockout. No policy changes required - the lockout threshold is intentional and aligns with security best practices.

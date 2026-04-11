# HELP-002 - GPO not applying to newly joined domain machine

| Field | Value |
|---|---|
| Category | Network |
| Priority | Medium |
| Status | Resolved |
| Date Opened | 2026-04-07 |
| Date Closed | 2026-04-07 |
| Reported By | jrutyna-admin |
| Assigned To | jrutyna-admin |

---

## Description

After joining CLIENT01 to the corp.local domain, the Security Baseline Group Policy Object was not applying to the machine. Running `gpresult /r` on CLIENT01 showed N/A under Applied Group Policy Objects, confirming the policy was not being received by the client.

---

## Steps Taken

1. Ran `gpresult /r` on CLIENT01 and confirmed Security Baseline was not listed under Applied Group Policy Objects
2. Opened Group Policy Management on DC01 and verified the GPO existed and was linked to corp.local
3. Identified that the Security Baseline GPO had a higher link order number than Default Domain Policy, meaning it was losing the precedence conflict
4. Promoted Security Baseline to link order 1 at the domain root via the Linked Group Policy Objects tab
5. Ran `gpupdate /force` on CLIENT01 and re-ran `gpresult /r` to confirm the policy was now listed and applied

---

## Resolution

Adjusted the GPO link order so Security Baseline sits at position 1 (highest precedence) at the corp.local domain level. Policy applied successfully after forcing a Group Policy refresh on CLIENT01.

---

## Root Cause

Account lockout and password policies in Active Directory only take effect domain-wide when defined in the GPO with the highest link order at the domain root. The Security Baseline GPO was linked but outranked by Default Domain Policy, which had no lockout settings configured, resulting in no effective lockout policy.

---

## Prevention

When creating new security GPOs, verify link order immediately after linking. Always confirm policy application with `gpresult /r` on a client machine rather than assuming the GPO is active after linking.

# Jira Helpdesk - IT Support Workflow Project

A helpdesk ticketing system built on Jira, configured to simulate a real IT support environment. This project demonstrates practical experience administering a ticketing platform, designing support workflows, and managing tickets across their full lifecycle, skills directly applicable to IT support and desktop support roles.

---

## Platform

| Detail | Value |
|---|---|
| Platform | Jira (Atlassian Cloud - Free Tier) |
| Project Type | IT Service Management |
| Board Style | Kanban |
| Environment | Simulated enterprise helpdesk for corp.local domain |

> This project complements the [Active Directory Home Lab](https://github.com/jordanrutyna/active-directory-home-lab). Tickets in this board are based on real scenarios encountered and resolved during that lab.

---

## Workflow Design

Tickets move through the following stages:

```
Open > In Progress > Pending User > Resolved > Closed
```

| Status | Description |
|---|---|
| Open | Ticket submitted, not yet assigned |
| In Progress | Assigned technician is actively working the issue |
| Pending User | Waiting on information or action from the end user |
| Resolved | Fix applied, awaiting user confirmation |
| Closed | Confirmed resolved and logged |

---

## Ticket Categories

| Category | Examples |
|---|---|
| Account Management | Password resets, account lockouts, new user onboarding, permission changes |
| Hardware | Peripheral issues, machine not booting, equipment requests |
| Software | Application crashes, installation requests, license issues |
| Network | No internet access, VPN issues, shared drive not accessible |
| Security | Suspected phishing, unauthorized access attempt, policy violation |

---

## Priority Levels

| Priority | Response Target | Example |
|---|---|---|
| Critical | Immediate | Domain controller unreachable, full outage |
| High | 1 hour | User completely locked out, cannot work |
| Medium | 4 hours | Application not working, workaround available |
| Low | 1 business day | General how-to question, minor inconvenience |

---

## Sample Tickets

The following tickets are documented in the `/tickets` folder as markdown files. Each one is based on a real scenario from the Active Directory Home Lab.

| Ticket ID | Title | Category | Priority | Status |
|---|---|---|---|---|
| HELP-001 | User account locked out after failed login attempts | Account Management | High | Closed |
| HELP-002 | GPO not applying to newly joined domain machine | Network | Medium | Closed |
| HELP-003 | New hire account provisioning request | Account Management | Medium | Closed |
| HELP-004 | Password reset request for domain user | Account Management | Low | Closed |
| HELP-005 | Bulk user creation required for new department | Account Management | Medium | Closed |

---

## Repository Structure

```
jira-helpdesk/
├── README.md
├── tickets/
│   ├── HELP-001-account-lockout.md
│   ├── HELP-002-gpo-not-applying.md
│   ├── HELP-003-new-hire-provisioning.md
│   ├── HELP-004-password-reset.md
│   └── HELP-005-bulk-user-creation.md
├── screenshots/
│   ├── board-overview.png
│   ├── workflow-config.png
│   └── sample-ticket.png
└── scripts/
    └── Export-TicketReport.ps1
```

---

## Ticket Template

Each ticket in the `/tickets` folder follows this format:

```
Title:
Category:
Priority:
Status:
Date Opened:
Date Closed:
Reported By:
Assigned To:

Description:
[What the user reported]

Steps Taken:
[What the technician did to investigate and resolve]

Resolution:
[How it was fixed]

Root Cause:
[Why it happened]

Prevention:
[What can be done to avoid this in the future]
```

---

## Skills Demonstrated

- Jira project administration and configuration
- IT support workflow design and ticket lifecycle management
- Ticket categorisation, prioritisation, and SLA awareness
- Documentation of real helpdesk scenarios end-to-end
- Connecting ticketing workflows to Active Directory administration tasks

---

## Related Projects

- [Active Directory Home Lab](https://github.com/jordanrutyna/active-directory-home-lab) - The AD environment where the scenarios in this project were performed

---

*Screenshots will be added once the Jira board is fully configured.*

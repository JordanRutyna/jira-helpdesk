# Jira IT Helpdesk - IT Support Workflow Project

A helpdesk ticketing system built on Jira using the IT Service Management template, configured to simulate a real IT support environment. This project demonstrates practical experience administering a ticketing platform, designing support workflows, and managing requests across their full lifecycle; skills directly applicable to IT support and desktop support roles.

---

## Platform

| Detail | Value |
|---|---|
| Platform | Jira (Atlassian Cloud - Free Tier) |
| Project Type | IT Service Management |
| Project Name | IT Helpdesk |
| Ticket Key | HELP |

> This project complements the [Active Directory Home Lab](https://github.com/jordanrutyna/active-directory-home-lab). Every request in this project is based on a real scenario encountered and resolved during that lab.

---

## Workflow

Requests move through the following statuses:

```
To Do > In Progress > Waiting for Customer > Resolved
```

| Status | Description |
|---|---|
| To Do | Request submitted, not yet assigned or actioned |
| In Progress | Assigned technician is actively working the issue |
| Waiting for Customer | Awaiting information or action from the end user |
| Resolved | Fix applied and confirmed |

---

## Request Types

| Type | Usage |
|---|---|
| Incident | Unexpected issues requiring urgent resolution (account lockouts, policy failures) |
| Service Request | Planned, routine requests following a standard procedure (password resets, onboarding) |
| Task | Proactive IT work not triggered by a user issue (bulk provisioning, scripting) |

---

## Request Categories

| Category | Examples |
|---|---|
| Account Management | Password resets, account lockouts, new user onboarding, permission changes |
| Hardware | Peripheral issues, machine not booting, equipment requests |
| Software | Application crashes, installation requests, license issues |
| Network | No internet access, VPN issues, shared drive not accessible, GPO failures |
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

## Requests Logged

All requests are documented in the `/tickets` folder. Each one is based on a real scenario from the Active Directory Home Lab.

| Ticket | Title | Type | Priority | Status |
|---|---|---|---|---|
| HELP-1 | User account locked out after failed login attempts | Incident | High | Resolved |
| HELP-2 | GPO not applying to newly joined domain machine | Incident | Medium | Resolved |
| HELP-3 | New hire account provisioning request | Service Request | Medium | Resolved |
| HELP-4 | Password reset request for domain user | Service Request | Low | Resolved |
| HELP-5 | Bulk user creation required for new department intake | Task | Medium | Resolved |

---

## Screenshots

| File | Description |
|---|---|
| `screenshots/Summary.png` | IT Helpdesk project summary view in Jira |
| `screenshots/Queue.png` | Request queue before resolution |
| `screenshots/Completed.png` | Request queue after all requests resolved |
| `screenshots/HELP-1.png` | Full detail view of HELP-1 incident ticket |

---

## Repository Structure

```
jira-helpdesk/
├── README.md
├── tickets/
│   ├── HELP-1-account-lockout.md
│   ├── HELP-2-gpo-not-applying.md
│   ├── HELP-3-new-hire-provisioning.md
│   ├── HELP-4-password-reset.md
│   └── HELP-5-bulk-user-creation.md
└── screenshots/
    ├── Summary.png
    ├── Queue.png
    ├── Completed.png
    └── HELP-1.png
```

---

## Ticket Documentation Format

Each ticket in the `/tickets` folder follows this structure:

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

## Key Concepts Demonstrated

**Incident vs. Service Request vs. Task**
Understanding the difference between an unplanned incident (something broke), a service request (a routine planned ask), and a task (proactive admin work) is a core ITIL concept used in professional helpdesk environments. Each request in this project is correctly categorized accordingly.

**Request lifecycle management**
Each request was created, worked through the queue, and resolved with full documentation - mirroring the end-to-end workflow a helpdesk technician follows on every ticket.

**Connecting tickets to technical work**
Every request links back to real technical work performed in the Active Directory Home Lab, demonstrating how ticketing systems sit on top of actual IT administration work in a real environment.

---

## Skills Demonstrated

- Jira IT Service Management project administration and configuration
- ITSM request lifecycle management (To Do, In Progress, Waiting for Customer, Resolved)
- Correct classification of Incidents, Service Requests, and Tasks
- Ticket documentation including root cause analysis and prevention notes
- Connecting helpdesk workflows to Active Directory administration tasks
- ITIL concepts: incident management, service request fulfillment, priority classification

---

## Related Projects

- [Active Directory Home Lab](https://github.com/jordanrutyna/active-directory-home-lab) - The AD environment where every scenario in this project was performed

---

*Screenshots included in the /screenshots folder show the full request lifecycle from open queue to resolved.*

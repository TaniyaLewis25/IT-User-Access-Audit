# IT User Access Management Audit

> **Portfolio Simulation:** This project documents a simulated IT audit performed against the fictional organization **Northstar Financial Services (NFS)**. It is intended to demonstrate practical IT audit and GRC skills and does not represent a real client engagement.

## Project Overview
I performed a simulated internal IT audit of Northstar Financial Services' User Access Management controls. The audit evaluated whether access was appropriately provisioned, revoked, reviewed, and governed across Active Directory, Microsoft 365, physical access, and privileged accounts.

**Overall Audit Conclusion:** **Ineffective**

Audit testing identified significant deficiencies involving employee offboarding, role-based and privileged access, and periodic access reviews. The weaknesses were associated with untimely access revocation, inadequate documentation, unclear assignment of responsibilities, and failures to consistently perform required access reviews.

## Environment
- Fictional financial-services company with 150 employees
- Microsoft 365: Outlook, SharePoint, Teams, OneDrive
- Active Directory
- FinCore internal financial application
- ClientTrack CRM
- Physical badge access

## Audit Objective
Evaluate whether NFS appropriately provisions, modifies, reviews, and terminates employee access.

## Methodology
1. Defined audit scope and control criteria.
2. Selected simulated samples/populations for testing.
3. Compared expected controls to evidence.
4. Identified control exceptions.
5. Performed follow-up procedures where exceptions indicated elevated risk.
6. Assessed root causes and risk ratings.
7. Developed remediation recommendations.
8. Formed an overall audit conclusion.

## Controls Tested
| # | Control Area | Result | Rating |
|---|---|---|---|
| 1 | Terminated User Access | Ineffective | Critical |
| 2 | New User Provisioning / Privileged Approval | Ineffective | High |
| 3 | Privileged Access Governance | Ineffective | Critical |
| 4 | Periodic User Access Reviews | Ineffective | High |

## Key Findings
### 1. Terminated User Access — Critical
A sample of 10 terminated employees contained three exceptions. One Microsoft 365 account remained active after termination and showed successful post-termination authentication, access to corporate resources, and three file downloads. The actor was not attributed in the simulated evidence.

### 2. Access Provisioning & Privileged Approval — High
A sample of 10 newly provisioned users contained three exceptions: missing manager approval, access inconsistent with job responsibilities, and a Level 1 Help Desk employee assigned Domain Admin without required Security approval.

### 3. Privileged Access Governance — Critical
The required quarterly privileged-access review was overdue. Review of 14 Domain Admin accounts identified a terminated administrator account with post-termination authentication, a shared privileged account without reliable individual attribution, and a stale temporary Domain Admin account with no current business need.

### 4. Periodic User Access Reviews — High
No evidence demonstrated completion of the required Q2 2026 user-access certification. Without documented review evidence, Audit could not establish the population reviewed, exceptions identified, or remediation performed.

## Skills Demonstrated
- IT audit planning and scoping
- User Access Management / Identity and Access Management
- IT General Controls (ITGC)
- Evidence evaluation and audit testing
- Sampling and exception identification
- Least privilege and role-based access control (RBAC)
- Privileged Access Management (PAM) concepts
- Risk assessment and risk-rating calibration
- Root-cause analysis
- Remediation recommendations
- Audit workpaper and report writing
- Microsoft 365 and Active Directory access-control concepts

## Repository Structure
```text
IT-User-Access-Audit/
├── README.md
├── 01-Audit-Planning/
│   └── Audit-Scope-and-Objectives.docx
├── 02-Control-Testing/
│   ├── User-Access-Control-Matrix.xlsx
│   └── Audit-Testing-Workpaper.docx
├── 03-Audit-Findings/
│   └── Findings-and-Recommendations.docx
├── 04-Final-Report/
│   └── IT-Audit-Report.docx
└── evidence/
    └── Sanitized-Simulated-Evidence.xlsx
```

## Important Note
All names, systems, accounts, IP addresses, dates, events, and evidence in this repository are simulated for educational and portfolio purposes.

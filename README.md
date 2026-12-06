# Microsoft Entra ID – Access Reviews and Identity Governance Lab

## Project Overview

This hands-on lab demonstrates a manual access review within Microsoft Entra ID to identify excessive access, validate business justification, enforce least privilege, and maintain audit-ready documentation.

The project simulates an enterprise Identity Governance and Administration (IGA) process in which existing user entitlements are reviewed, evaluated, and remediated based on business requirements.

## Lab Environment

- Microsoft Entra ID
- Personal cloud-based lab tenant
- Security groups
- Manual access review
- Microsoft Entra ID audit logs
- Simulated employee identity

## Business Scenario

Taylor Reed is a Finance employee who has been assigned membership in both Finance and Human Resources security groups.

During a simulated periodic access review, the HR group membership is identified as excessive access without a valid business justification.

The objective is to retain authorized access, remove inappropriate access, and verify the remediation through audit logs.

## Access Review Decision Matrix

| User | Security Group | Business Justification | Review Decision | Final Status |
|---|---|---|---|---|
| Taylor Reed | SG-Finance-Employees | Required for Finance responsibilities | Retain | Authorized |
| Taylor Reed | SG-HR-Employees | No HR-related business requirement | Revoke | Removed |

## Project Objectives

- Establish baseline user access.
- Simulate excessive group membership.
- Conduct a manual entitlement review.
- Evaluate access against business requirements.
- Remove inappropriate group membership.
- Enforce the principle of least privilege.
- Validate remediation through audit logs.
- Maintain documented access review decisions.

## Implementation and Evidence

### Step 1 – Establish Baseline Group Membership

Verified that Taylor Reed was not initially assigned to any security groups.

[View Screenshot 01 – Baseline Group Membership](01-Baseline-Group-Membership.png)

### Step 2 – Simulate Excessive Access

Assigned Taylor Reed to both the Finance and HR security groups to simulate inappropriate access.

[View Screenshot 02 – Pre-Review Group Membership](02-Pre-Review-Group-Membership.png)

### Step 3 – Remediate Excessive Access

Removed Taylor Reed from SG-HR-Employees while retaining membership in SG-Finance-Employees.

Verified that the group membership removal was successful.

[View Screenshot 03 – Excessive Access Removed](03-Excessive-Access-Removed.png)

### Step 4 – Verify Audit Log Evidence

Reviewed the Microsoft Entra ID audit logs to validate the successful remediation.

| Audit Field | Result |
|---|---|
| Activity Type | Remove member from group |
| Category | GroupManagement |
| Status | Success |
| Actor Type | User |

[View Screenshot 04 – Access Review Audit Log](04-Access-Review-Audit-Log.png)

### Step 5 – Validate Audit Targets

Reviewed the audit event targets to verify the affected user and group identifiers.

[View Screenshot 05 – Access Review Audit Targets](05-Access-Review-Audit-Targets.png)

### Step 6 – Validate Modified Properties

Reviewed the modified properties associated with the removal event.

The previous group display name was SG-HR-Employees, and the new value was blank, providing additional evidence of the membership removal.

[View Screenshot 06 – Access Review Modified Properties](06-Access-Review-Modified-Properties.png)

## Access Review Summary

| Review Metric | Result |
|---|---|
| Users Reviewed | 1 |
| Group Memberships Reviewed | 2 |
| Authorized Memberships Retained | 1 |
| Inappropriate Memberships Removed | 1 |
| Remediation Status | Successful |
| Audit Evidence Captured | Yes |

## Security and Governance Concepts Demonstrated

- Identity Governance and Administration (IGA)
- Manual Access Reviews
- Access Certification Concepts
- Entitlement Management
- Role-Based Access Control (RBAC)
- Principle of Least Privilege
- Separation of Duties
- Excessive Access Remediation
- Audit Readiness
- Identity Risk Reduction
- Security Control Validation

## Key Security Takeaways

Periodic access reviews help organizations identify unnecessary permissions, reduce identity-related risk, and ensure that access remains aligned with current business responsibilities.

Documenting access decisions and validating remediation through audit logs supports accountability, compliance, and effective identity governance.

This lab demonstrates group membership remediation. Application-level access enforcement was not independently tested.

## Lab Scope

This project demonstrates a manual access review process using Microsoft Entra ID group administration and audit logs. It does not use the automated Microsoft Entra ID Governance Access Reviews feature.

All employee identities and business scenarios are simulated. Sensitive tenant information and identifiers are redacted from the published screenshots.

## Related IAM Projects

- [Microsoft Entra ID – Joiner, Mover, Leaver Lab](https://github.com/chowell-IAM/Microsoft-Entra-ID-JML-Lab)
- [Microsoft Entra ID – Role-Based Access Control Lab](https://github.com/chowell-IAM/Microsoft-Entra-ID-RBAC-Lab)
- [Microsoft Entra ID – Non-Human Identity Lab](https://github.com/chowell-IAM/Microsoft-Entra-ID-Non-Human-Identity-Lab)
- [Microsoft Entra ID – Identity Security Investigation and Incident Response Lab](https://github.com/chowell-IAM/Microsoft-Entra-ID-Incident-Response-Lab)

## Author

Corey Howell

- CompTIA Security+ Certified
- 28 years of enterprise IT experience
- Member, Information Systems Security Association (ISSA)
- Focus: Identity and Access Management, Cybersecurity, and Identity Governance

[GitHub IAM Portfolio](https://github.com/chowell-IAM)

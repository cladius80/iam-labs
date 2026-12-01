# Lab 8: Access Requests & Approvals — Okta & Microsoft Entra ID

![Okta](https://img.shields.io/badge/Okta-007DC1?style=flat&logo=okta&logoColor=white)
![Microsoft Entra ID](https://img.shields.io/badge/Microsoft%20Entra%20ID-0078D4?style=flat&logo=microsoftazure&logoColor=white)
![Identity Governance](https://img.shields.io/badge/Focus-Identity%20Governance-darkgreen?style=flat)

## Overview

This lab covers **access requests, approvals, and access reviews**, the governance side of IAM. Access requests let employees ask for the tools they need without IT doing everything by hand. The user picks what they need from a catalog, their manager approves or denies it, and access is provisioned automatically, with an audit trail at every step.

Lab 6 set up automatic, role-based access through dynamic groups. This lab handles everything **outside** a user's default role: a structured, auditable way to request **additional access** that's approved, time-limited, and reviewed regularly.

I worked through:
1. **Okta**: enabling user access requests on an application
2. **Entra ID**: building an **Access Package** with manager approval and a 90-day expiration
3. **Entra ID**: setting up a recurring **Access Review**
4. Testing the request flow end to end in the **My Access** portal

```
Request  →  Approve  →  Provision  →  Review  →  Recertify / Revoke
```

---

## The Scenario

> 📩 **Incoming request from the IT Service Desk:**
> *"An employee on the marketing team needs temporary access to the analytics dashboard for a project. Set up an access request workflow so their manager can approve it."*

---

## Objectives

- [x] Understand access request workflows and their components
- [x] Understand approval chains and what approvers should check
- [x] Configure app access requests in Okta
- [x] Create an Access Package in Entra ID with approval and expiration
- [x] Configure a recurring Access Review in Entra ID
- [x] Test the request → approve → provision flow

---

## Background — How Access Requests Work

> **Restaurant analogy:** An access request is like ordering from a menu. You see what's available, order what you need, your manager approves the order, and IT "delivers" the access. That's much faster than calling the chef directly.

```
User requests  →  Policy check  →  Manager approves  →  Provisioning  →  Access granted
```

### Key Components

| Component | Description | Example |
|---|---|---|
| **Access catalog** | Menu of available access | List of apps, roles, permissions |
| **Request form** | User submits a request with a justification | "I need Salesforce for the Q1 project" |
| **Approval workflow** | Who must say "yes" before access is given | Manager → Security team → IT |
| **Provisioning** | Actually granting the access | User added to a group, app assigned |
| **Time limit** | When the access goes away | 90 days, end of project, or permanent |

---

## Part 1 — App Access Requests in Okta

**Path:** `Okta Admin Console → Applications → Applications → [app] → General`

1. Selected an application (the test SAML app from Lab 4).
2. Opened the **General** tab and scrolled to **Application Visibility**.
3. Enabled **"Users can request access to this application."**
4. Set an approval workflow where the edition supports it.
5. Clicked **Save**.

> ℹ️ **Licensing note:** Full access request workflows with approvals require **Okta Identity Governance** (a paid add-on). The free developer tier covers the concepts and basic settings.

> 📸 *Screenshot: `screenshots/01-okta-app-request-setting.png`*

---

## Part 2 — Access Package in Entra ID

Entra ID handles self-service access requests through **Access Packages** in **Identity Governance → Entitlement management**.

**Path:** `Entra admin center → Identity Governance → Entitlement management → Access packages → New access package`

| Section | Setting | Value |
|---|---|---|
| **Basics** | Name | `Engineering Tools Access` |
| | Description | Access to development tools |
| | Catalog | General |
| **Resource roles** | Groups | `Engineering-Team` |
| | Applications / SharePoint sites | Can be added the same way |
| **Requests** | Who can request | Users in your directory |
| | Approval required | **Yes** |
| | Approver | **Manager** |
| **Lifecycle** | Expiration | **90 days** |
| | Access reviews | **Quarterly** |

Clicked **Create**.

> ℹ️ **Licensing note:** Access Packages require **Microsoft Entra ID P2** or **Entra ID Governance**. A Microsoft 365 Developer tenant may include these for testing.

> 📸 *Screenshots: `screenshots/02-access-package-basics.png`, `screenshots/03-access-package-policy.png`*

---

## Part 3 — Approval Workflows

**Example approval chain:**
```
User requests  →  Manager reviews  →  Security approves  →  Access granted
```

**What an approver sees:**

| Field | Example |
|---|---|
| Request | Alex Thompson requesting **AWS Production Access** |
| Justification | "Need production access for Project Phoenix deployment scheduled for next week." |
| Duration | 30 days |
| Risk level | Medium |
| Actions | Approve · Deny · Request more info |

### What a Good Approver Checks

| Question | Why It Matters |
|---|---|
| Does the user need this for their job? | Principle of least privilege |
| Is the justification valid? | Audit trail for compliance |
| Is the duration appropriate? | Avoids permanent access when temporary is enough |
| Any conflicts with existing access? | Separation of duties |

---

## Part 4 — Access Reviews (Certification)

> **Membership audit analogy:** An access review is a periodic check: *"Should this person still have this access?"* It prevents **access creep**, where people pile up permissions over time.

```
Review scheduled  →  Reviewer assigned  →  Review access  →  Approve / Revoke  →  Changes applied
```

**Path:** `Entra admin center → Identity Governance → Access reviews → New access review`

| Setting | Value |
|---|---|
| Review type | Groups or Applications |
| Scope | Specific group or all users |
| Reviewers | Manager, group owner, or specific named users |
| Frequency | **Quarterly** |
| Duration | **14 days** to complete |
| Auto-apply results | **Yes** (denied access is removed automatically) |

Clicked **Create**.

> 📸 *Screenshot: `screenshots/04-access-review-settings.png`*

---

## Part 5 — Validation

### Verification Checklist

| Item | How to Verify |
|---|---|
| Access package created | Shows under Identity Governance → Access packages |
| Approval workflow configured | A test request shows as **Pending** approval |
| Access review scheduled | Shows in the Access reviews list with a next run date |
| Users can request | Test user sees the catalog in the **My Access** portal |

### End-to-End Test
1. Used a test user.
2. Signed in as the test user at **myaccess.microsoft.com**.
3. Opened **Access packages** and requested the package.
4. Signed in as the approver and approved (or denied) the request.
5. Confirmed the test user received the access, such as membership in `Engineering-Team`.

> 📸 *Screenshots: `screenshots/05-myaccess-request.png`, `screenshots/06-approver-approval.png`*

---

## Troubleshooting — Common Problems & Fixes

| Problem | Fix |
|---|---|
| Request stuck in **Pending** | Check whether the approver received the notification |
| User can't see the access package | Verify the user is in the policy's allowed requesters |
| Access not provisioned after approval | Check the provisioning / request history logs for errors |
| Access review not starting | Verify the schedule and the reviewer assignments |

---

## Okta vs. Entra ID — Access Governance Comparison

| Item | Okta | Microsoft Entra ID |
|---|---|---|
| Feature | App access requests (Okta Identity Governance) | Entitlement management → Access Packages |
| What users request | Individual applications | Bundles of groups, apps, and SharePoint sites |
| User portal | Okta End-User Dashboard | My Access (`myaccess.microsoft.com`) |
| Approvals | Workflows in Okta Identity Governance | Built into the access package policy |
| Expiration | Configurable in governance workflows | Lifecycle settings on the package |
| Access reviews | Okta Access Certifications | Identity Governance → Access reviews |
| License | Okta Identity Governance (paid) | Entra ID P2 / Entra ID Governance |

---

## Real-World Job Relevance

Access governance is core work for **IAM Engineers, IAM Analysts, and Identity Governance (IGA)** teams:

- **Catalog design:** Building access request catalogs for the organization
- **Risk-based approvals:** Configuring approval chains based on risk, such as manager-only for low risk and manager plus security for production access
- **Certifications:** Setting up recurring access reviews to meet SOX, SOC 2, and similar audit requirements
- **Ticket support:** Troubleshooting "Why was my request denied?" and "I was approved but still don't have access"
- **Reporting:** Tracking access review completion rates for compliance

---

## Skills Demonstrated

`Identity Governance & Administration (IGA)` · `Access Requests` · `Approval Workflows` · `Entra ID Entitlement Management` · `Access Packages` · `Access Reviews / Certifications` · `Least Privilege` · `Separation of Duties` · `Time-Bound Access` · `Okta App Access Requests`

---

## Folder Structure

```
lab-08-access-requests-approvals/
├── README.md
└── screenshots/
    ├── 01-okta-app-request-setting.png
    ├── 02-access-package-basics.png
    ├── 03-access-package-policy.png
    ├── 04-access-review-settings.png
    ├── 05-myaccess-request.png
    └── 06-approver-approval.png
```

---

*Lab environment: Okta and Microsoft Entra ID test tenants. All identities are fictitious test accounts.*

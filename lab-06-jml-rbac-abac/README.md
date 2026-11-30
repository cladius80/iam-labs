# Lab 6: JML Automation + RBAC + ABAC

![Okta](https://img.shields.io/badge/Okta-007DC1?style=flat&logo=okta&logoColor=white)
![Microsoft Entra ID](https://img.shields.io/badge/Microsoft%20Entra%20ID-0078D4?style=flat&logo=microsoftazure&logoColor=white)
![JML](https://img.shields.io/badge/Focus-Joiner%20%7C%20Mover%20%7C%20Leaver-teal?style=flat)
![Access Control](https://img.shields.io/badge/Model-RBAC%20%2B%20ABAC-purple?style=flat)

## Overview

This lab covers how access is granted and removed automatically as people join, move within, and leave an organization. I reviewed the **Joiner-Mover-Leaver (JML)** lifecycle and the two main access-control models, **Role-Based (RBAC)** and **Attribute-Based (ABAC)**. Then I put them into practice by building attribute-driven groups in both platforms:

- A **Dynamic Group** in **Microsoft Entra ID**
- A **Group Rule** in **Okta**

Both add and remove members automatically based on the user's `department`, so no one has to update group membership by hand.

```
JML Event  →  Role Assigned (RBAC)  →  Attributes Checked (ABAC)  →  Access Granted
```

---

## Objectives

- [x] Understand JML lifecycle events and what triggers them
- [x] Understand RBAC (role-based access control)
- [x] Understand ABAC (attribute-based access control)
- [x] Create a dynamic group in Entra ID
- [x] Create a group rule in Okta
- [x] Understand base access vs. additional access

---

## Part 1 — The JML Lifecycle

> **Gym membership analogy:** A **Joiner** is a new member who gets a keycard and locker. A **Mover** upgrades their membership and gets access to new equipment. A **Leaver** cancels, and their keycard stops working instantly.

| Event | Flow |
|---|---|
| 🎉 **Joiner** | HR creates hire → Account created → Groups assigned → Apps provisioned |
| 🔄 **Mover** | Role changes → Old access removed → New access granted → Audit logged |
| 👋 **Leaver** | Termination → Account disabled → Access revoked → Data retained |

### What Triggers Each Event

| Event | Common Triggers | IAM Actions |
|---|---|---|
| Joiner | New hire in Workday (HR system), start date reached | Create account, assign base groups, provision apps |
| Mover | Title change, department transfer, promotion | Update groups, adjust app access, notify managers |
| Leaver | Termination date, resignation, contract end | Disable account, revoke all access, forward email |

---

## Part 2 — RBAC (Role-Based Access Control)

> **School analogy:** Teachers can access the gradebook, students can access the library, and janitors can access supply closets. Your **role** decides your access, not who you are personally.

**Example: one role bundles many permissions**

```
ROLE: Software Engineer
 ├── GitHub Access
 ├── Jira Access
 ├── Slack Access
 └── AWS Read-Only
```

| Benefit | Why It Matters |
|---|---|
| ✓ Easier to manage | Assign one role instead of 10 individual permissions |
| ✓ Easier to audit | Ask "Who has the Engineer role?" instead of "Who has each permission?" |
| ✓ Automatic updates | Change a role and all its permissions update |
| ✓ Fewer errors | Standard roles mean consistent access |

---

## Part 3 — ABAC (Attribute-Based Access Control)

ABAC adds **context** to access decisions:

- **RBAC asks:** "Are you an Engineer?"
- **ABAC asks:** "Are you an Engineer, in the US office, on a company laptop, during business hours?"

More attributes mean more precise control.

**Example ABAC decision: "Can I access customer data?"**

| Attribute | Check | Result |
|---|---|---|
| User | Department = Sales | ✓ |
| Resource | Type = Customer Data | ✓ |
| Device | Managed = Yes | ✓ |
| Environment | Time = Business Hours | ✓ |
| **Decision** | **All conditions met** | **Access Granted** |

### RBAC vs. ABAC

| Aspect | RBAC | ABAC |
|---|---|---|
| Decision basis | Role (job function) | Multiple attributes |
| Flexibility | Limited | Highly flexible |
| Complexity | Simple | More complex |
| Example rule | "Engineers can access GitHub" | "Engineers on managed devices during business hours can write to production" |
| Best for | Standard job-based access | Context-aware, sensitive resources |

> 💡 **In the real world:** Most organizations use RBAC as the foundation, then add ABAC policies for sensitive resources like financial data, production systems, and PII.

---

## Part 4 — Dynamic Group in Microsoft Entra ID

Dynamic groups add and remove members automatically based on user attributes. When someone's department changes in HR, they move to the correct group with no manual work.

**Path:** `Entra admin center → Groups → New group`

| Setting | Value |
|---|---|
| Group type | Security |
| Group name | `Auto-Engineering-Team` |
| Membership type | **Dynamic User** |

**Dynamic membership rule (`Add dynamic query`):**

| Property | Operator | Value |
|---|---|---|
| `department` | Equals | `Engineering` |

Rule syntax:
```
(user.department -eq "Engineering")
```

1. Clicked **Validate Rules** to test the rule against existing users.
2. Clicked **Save → Create**.

> ℹ️ **Licensing note:** Dynamic membership groups in Entra ID require a Microsoft Entra ID P1 (or higher) license.

**How this group handles JML:**

| Event | What Happens |
|---|---|
| Joiner | A new Engineering hire automatically joins the group |
| Mover | A transfer to Sales automatically removes them |
| Leaver | A disabled account is automatically removed |

> 📸 *Screenshots: `screenshots/entra-01-dynamic-group-settings.png`, `screenshots/entra-02-dynamic-rule-validate.png`*

---

## Part 5 — Group Rule in Okta

Okta uses **Group Rules** for dynamic membership. It's the same idea as Entra ID with a different interface.

**Path:** `Admin Console → Directory → Groups → Rules → Add Rule`

| Setting | Value |
|---|---|
| Rule name | `Auto-assign Engineering Team` |
| IF | `user.department` contains `"Engineering"` |
| THEN assign to | `Engineering-Team` |

Clicked **Save**, then **Activate**.

### Example Okta Rule Expressions

```
// Department equals Engineering
user.department == "Engineering"

// Title contains Manager
String.stringContains(user.title, "Manager")

// Contractors in Finance
user.userType == "Contractor" AND user.department == "Finance"

// US employees only
user.countryCode == "US"
```

> 📸 *Screenshot: `screenshots/okta-01-group-rule.png`*

---

## Part 6 — Base Access vs. Additional Access

> **Think of it like a new job:** On day one you get a badge, a computer, and email. That's your **base access**, and everyone in your role gets it automatically. Anything extra for a special project has to be **requested**. That's **additional access**.

| Base Access (automatic with the role) | Additional Access (must be requested) |
|---|---|
| GitHub (read & write code) | AWS Production (deploy code) |
| Jira (view & create tickets) | Database Admin (run migrations) |
| Slack (team communication) | Salesforce (build integration) |
| AWS (read-only) | |

**How additional access works:**

```
1. User requests (submits form)  →  2. Manager approves (reviews need)  →  3. Security reviews (checks risk)  →  4. Access granted (time-limited)
```

**Three rules for additional access:**
- ⏰ **Time-limited:** expires when the project ends
- 📋 **Justified:** needs a business reason
- 🔍 **Reviewed:** checked during access audits

---

## Troubleshooting — Common Problems & Fixes

| Problem | Fix |
|---|---|
| User not in the dynamic group | Check the `department` attribute on their profile (spelling and case must match the rule) |
| Mover didn't get new access | Verify the HR sync completed |
| Leaver still has access | Confirm the account was actually disabled |
| Group rule not triggering | Verify the rule is **activated** and the expression syntax is correct |

---

## Entra ID vs. Okta — Dynamic Membership Comparison

| Item | Microsoft Entra ID | Okta |
|---|---|---|
| Feature name | Dynamic group (Dynamic User membership) | Group Rule |
| Where | Groups → New group | Directory → Groups → Rules |
| Rule example | `(user.department -eq "Engineering")` | `user.department == "Engineering"` |
| Testing | Validate Rules | Preview before activating |
| Turning it on | Membership updates after Create | Must click **Activate** |

---

## Real-World Job Relevance

These are everyday tasks for **IAM Engineers, IAM Analysts, and Service Desk** teams:

- **Role catalogs:** Designing and maintaining the roles and the access each one includes
- **Attribute-driven automation:** Building dynamic group rules from HR attributes so access follows the person
- **Provisioning workflows:** Automating Joiner/Mover/Leaver steps to cut manual work and errors
- **Troubleshooting:** Resolving "why didn't my access update?" tickets, often caused by a missing or misspelled attribute or a delayed HR sync
- **Access requests:** Managing approvals for additional access and making sure it's time-limited and reviewed
- **Security & audit:** Making sure leavers lose access right away, since orphaned accounts are a common audit finding

---

## Skills Demonstrated

`Joiner-Mover-Leaver (JML)` · `Role-Based Access Control (RBAC)` · `Attribute-Based Access Control (ABAC)` · `Entra ID Dynamic Groups` · `Okta Group Rules` · `Okta Expression Language` · `Least Privilege` · `Access Request Workflows` · `Identity Lifecycle Automation`

---

## Folder Structure

```
lab-06-jml-rbac-abac/
├── README.md
└── screenshots/
    ├── entra-01-dynamic-group-settings.png
    ├── entra-02-dynamic-rule-validate.png
    └── okta-01-group-rule.png
```

---

*Lab environment: Okta and Microsoft Entra ID test tenants. All identities are fictitious test accounts.*

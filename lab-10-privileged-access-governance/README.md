# Lab 10: Privileged Access & Admin Role Governance — Okta & Microsoft Entra ID

![Okta](https://img.shields.io/badge/Okta-007DC1?style=flat&logo=okta&logoColor=white)
![Microsoft Entra ID](https://img.shields.io/badge/Microsoft%20Entra%20ID-0078D4?style=flat&logo=microsoftazure&logoColor=white)
![Focus](https://img.shields.io/badge/Focus-Privileged%20Access%20Management-critical?style=flat)
![Least Privilege](https://img.shields.io/badge/Principle-Least%20Privilege-green?style=flat)

## Overview

Admin accounts are the most powerful, and most dangerous, accounts in any organization. If an attacker gets admin access, they can steal data, lock everyone out, or destroy systems.

This lab covers how to manage admin access safely in both **Okta** and **Microsoft Entra ID**:

- Separating admin roles so no one gets more access than their job needs
- Simulating Just-In-Time (JIT) admin access with groups
- Creating emergency break-glass accounts
- Monitoring admin activity in audit logs

---

## Scenario

> **Incoming request from the Security Team:**
> *Audit found 3 users with permanent Global Admin access and no MFA. We need you to implement least privilege admin roles, set up emergency break-glass accounts, and enable audit monitoring by end of week.*

---

## Objectives

- [x] Create separate, role-specific admin accounts (Help Desk Admin, App Admin)
- [x] Review who holds Global Administrator / Super Admin
- [x] Simulate Just-In-Time admin access using group membership
- [x] Create and document a break-glass emergency account in each platform
- [x] Review role changes in Entra audit logs and the Okta System Log

---

## Key Concepts

| Concept | Definition |
|---|---|
| **Least Privilege** | Give users only the access they need to do their job, nothing more. |
| **RBAC** | Access is based on roles (like "Helpdesk Admin"), not random individual permissions. |
| **Just-In-Time (JIT) Access** | Temporary access given only when needed, then removed. Like borrowing a key instead of keeping a copy. |
| **Break-Glass Account** | An emergency admin account used only if all other admin access fails. |
| **Audit Logs** | Records of who changed what and when. Critical for catching unauthorized admin activity. |

---

## Part 1: Admin Role Separation (Least Privilege)

Giving everyone Global Admin is like giving every employee the master key to the entire building. Instead, each person gets only the key to the room they need.

### Entra ID

1. Sign in to the **Microsoft Entra admin center** (`entra.microsoft.com`).
2. Create the help desk admin: **Identity → Users → New user → Create new user**
   - User principal name: `helpdesk.admin`
   - Display name: `Helpdesk Admin`
3. Create the app admin the same way:
   - User principal name: `app.admin`
   - Display name: `App Admin`
4. Assign **Helpdesk Administrator**: **Identity → Roles & admins → Helpdesk Administrator → Add assignments →** select `helpdesk.admin`.
5. Assign **Application Administrator**: **Roles & admins → Application Administrator → Add assignments →** select `app.admin`.
6. Review **Global Administrator** assignments: open the role and check who holds it.

> **Security principle:** Global Admin can control everything in the organization. Limit it to a small number of people. Microsoft recommends fewer than five.

### Okta

1. Sign in to the **Okta Admin Console**.
2. Create the help desk admin: **Directory → People → Add Person**
   - First name: `Helpdesk` · Last name: `Admin` · Username: `helpdesk.admin@<domain>`
3. Create the app admin: **Add Person** again
   - First name: `App` · Last name: `Admin` · Username: `app.admin@<domain>`
4. Assign roles: **Security → Administrators → Add Administrator**
   - `helpdesk.admin` → **Help Desk Administrator**
   - `app.admin` → **Application Administrator**
5. Review who holds **Super Admin** under **Security → Administrators**.

> **Super Admin = highest access.** Super Admin in Okta is like Global Admin in Entra ID. Keep it to as few people as possible.

**Checkpoint:** Each user holds only their assigned role. `helpdesk.admin` has only Helpdesk / Help Desk Administrator, and `app.admin` has only Application Administrator.

---

## Part 2: Simulated Just-In-Time (JIT) Access

JIT means admin access is given only when someone needs it, then removed right after.

```
User requests access → Added to admin group → Performs admin task → Removed from group → Access revoked
```

Real JIT in Entra ID uses **Privileged Identity Management (PIM)**, which needs an Entra ID P2 or Governance license. This lab simulates the same idea with security groups.

### Entra ID

1. Create a security group: **Identity → Groups → New group**
   - Group type: `Security` · Name: `Eligible-App-Admins` · Membership type: `Assigned`
2. Add `app.admin` to the group: **Members → Add members**.
3. Assign the role to the group: **Roles & admins → Application Administrator → Add assignments →** select `Eligible-App-Admins`.
4. **Revoke:** remove `app.admin` from the group.
5. **Elevate when needed:** add `app.admin` back. They have Application Administrator again.
6. **Task complete:** remove `app.admin` again. Access is revoked.

> **Note:** To assign an Entra role to a group, the group must be created as **role-assignable** ("Microsoft Entra roles can be assigned to the group" set to **Yes**). This can only be set when the group is created, and it needs an Entra ID P1 license.

### Okta

1. Create a group: **Directory → Groups → Add Group**
   - Name: `Eligible-App-Admins` · Description: `Users eligible for temporary app admin access`
2. Add the user: open the group → **Assign People** → add `app.admin`.
3. Assign the role to the group: **Security → Administrators → Add Administrator →** switch the selector to **Group** → select `Eligible-App-Admins` → role **Application Administrator** → **Save changes**.
4. **Simulate:** remove the user from the group to revoke access, add them back when access is needed, and remove them again when the task is done.

**How this maps to real JIT:** In production, tools like Entra PIM automate this. A user requests the role, it's approved, and it expires automatically after a set time. Adding and removing group members by hand is the same concept.

---

## Part 3: Break-Glass Emergency Account

A break-glass account is an emergency admin account used **only** when all other admin access fails, such as during a major outage or if every admin gets locked out.

### Entra ID

1. Create the user: **Identity → Users → New user → Create new user**
   - User principal name: `emergency.admin` · Display name: `Emergency Admin`
   - Very strong password (20+ characters)
2. Assign **Global Administrator**: **Roles & admins → Global Administrator → Add assignments →** select `emergency.admin`.
3. Document and secure the account (rules below).

### Okta

1. Create the user: **Directory → People → Add Person**
   - First name: `Emergency` · Last name: `Admin` · Username: `emergency.admin@<domain>`
   - Very strong password
2. Assign **Super Administrator**: **Security → Administrators → Add Administrator →** select `emergency.admin` → **Super Administrator**.
3. Store the credentials securely. Use the account only during outages or lockouts.

### Break-Glass Best Practices

| Rule | Why It Matters |
|---|---|
| Never use for daily tasks | Prevents unnecessary exposure of the highest-level access |
| Store the password in a vault | Prevents unauthorized access to emergency credentials |
| Monitor sign-ins | Alerts you if anyone uses it without authorization |
| Exclude from Conditional Access / MFA policies that could lock it out | Keeps access working if the MFA system or a policy fails |
| Review quarterly | Confirms the account still works and the credentials are current |

> **Note on MFA:** Microsoft now requires MFA to sign in to its admin portals, including the Entra admin center. Current guidance is to protect break-glass accounts with a **phishing-resistant method such as a FIDO2 security key or passkey** kept in a safe place, rather than leaving them with no MFA at all.

---

## Part 4: Audit Logs (Monitor Admin Activity)

Audit logs are the security camera: they show who changed what, when, and from where.

### Entra ID

1. Go to **Identity → Monitoring & health → Audit logs**.
2. **Add filter → Category → RoleManagement**.
3. Assign or remove a role (from Part 1 or 2), then return to the audit logs.
4. Open the entry and review:
   - **Activity:** what happened (e.g., "Add member to role")
   - **Actor:** who did it
   - **Target:** who was affected
   - **Time:** when it happened
5. Check **Identity → Monitoring & health → Sign-in logs** for unexpected sign-ins, especially from `emergency.admin`.

> **What to watch for:** unexpected role changes, especially anyone being added to Global Administrator. That could mean insider misuse or a compromised account.

### Okta

1. Go to **Reports → System Log**.
2. Search for admin events, for example:
   ```
   eventType eq "user.account.privilege.grant"
   ```
3. Assign or remove an admin role, then return to the System Log.
4. Open the event and review:
   - **Actor:** who performed the action
   - **Time:** when it happened
   - **Client IP:** where the request came from
   - **Outcome:** success or failure

> **Real job tip:** In production, teams set up alerts that notify the security team when high-privilege roles are assigned. Always check the actor, time and IP address to confirm the change was legitimate.

---

## Troubleshooting

| Problem | Likely Cause | Fix |
|---|---|---|
| Can't find the group when adding an Entra role assignment | The group isn't role-assignable | Create a new group with "Microsoft Entra roles can be assigned to the group" set to **Yes** |
| Role-assignable option is missing | Tenant doesn't have Entra ID P1 | Assign the role to the user directly and simulate JIT by adding and removing the role assignment |
| Okta **Add Administrator** doesn't show a Group option | Older UI or org settings | Assign the role directly to the user, or check **Directory → Groups → [group] → Admin roles** |
| New admin can't see the admin console | Role not saved, or session not refreshed | Confirm the role under Security → Administrators, then sign out and back in |
| Role change doesn't show in the logs | Wrong filter or short delay | Clear filters, widen the time range, and wait a few minutes |
| Break-glass account blocked at sign-in | Caught by a Conditional Access or MFA policy | Exclude it from policies that could lock it out, and register a FIDO2 key for it |

---

## Okta vs. Entra ID: Quick Comparison

| Task | Microsoft Entra ID | Okta |
|---|---|---|
| Highest admin role | Global Administrator | Super Administrator |
| Help desk role | Helpdesk Administrator | Help Desk Administrator |
| App management role | Application Administrator | Application Administrator |
| Where roles are assigned | Identity → Roles & admins | Security → Administrators |
| Group-based role assignment | Role-assignable groups (P1) | Assign role to a group in Add Administrator |
| Native JIT tool | Privileged Identity Management (P2 / Governance) | Okta Privileged Access / Identity Governance |
| Audit location | Monitoring & health → Audit logs | Reports → System Log |
| Role-change event | Category: RoleManagement | `user.account.privilege.grant` |

---

## Real Job Relevance

| What I Did | What Happens in Production |
|---|---|
| Created separate admin users | Companies assign specific admin roles based on each person's job. No one gets more access than they need. |
| Simulated JIT with groups | Teams use Entra PIM or other privileged access tools that grant and remove temporary access automatically. |
| Created a break-glass account | Every organization keeps 1–2 emergency accounts with monitoring and alerting. |
| Reviewed audit logs | Security teams run daily or weekly reports on privileged role changes and set up automated alerts. |

---

## Key Takeaways

1. **Least privilege:** give users only the access they need.
2. **Role separation:** use specific roles instead of Global Admin / Super Admin.
3. **JIT access:** temporary admin access shrinks the window an attacker can use.
4. **Break-glass accounts:** emergency-only, vaulted, monitored and reviewed.
5. **Audit logs:** watch every privileged role change.

---

## Screenshots

Upload to `lab-10-privileged-access-governance/screenshots/`:

| File | Shows |
|---|---|
| `entra-01-helpdesk-admin-role.png` | Helpdesk Administrator assigned to `helpdesk.admin` |
| `entra-02-app-admin-role.png` | Application Administrator assigned to `app.admin` |
| `entra-03-global-admin-review.png` | Global Administrator assignments |
| `entra-04-eligible-app-admins-group.png` | `Eligible-App-Admins` group with role assignment |
| `entra-05-break-glass-account.png` | `emergency.admin` with Global Administrator |
| `entra-06-audit-log-rolemanagement.png` | Audit log entry for a role change |
| `okta-01-administrators-list.png` | Security → Administrators showing each role |
| `okta-02-eligible-app-admins-group.png` | `Eligible-App-Admins` group with Application Administrator |
| `okta-03-break-glass-account.png` | `emergency.admin` with Super Administrator |
| `okta-04-system-log-privilege-grant.png` | System Log event for an admin role grant |

# Lab 9: Full IAM Scenario Capstone — User Lifecycle in Microsoft Entra ID

![Microsoft Entra ID](https://img.shields.io/badge/Microsoft%20Entra%20ID-0078D4?style=flat&logo=microsoftazure&logoColor=white)
![JML](https://img.shields.io/badge/Focus-Joiner%20%7C%20Mover%20%7C%20Leaver-teal?style=flat)
![Capstone](https://img.shields.io/badge/Lab-Capstone-gold?style=flat)

## Overview

This capstone ties the earlier labs together into one complete **user lifecycle** in Microsoft Entra ID. I followed a new employee, **Sarah Johnson**, from her first day to her last:

1. **Joiner:** created her account with accurate job attributes
2. **Access:** assigned security group memberships
3. **Support:** reset her password securely
4. **Leaver:** blocked sign-in to offboard her, and covered how to re-enable an account
5. **Monitoring:** reviewed sign-in logs for troubleshooting and security

```
Create User  →  Assign Groups  →  Active Period  →  Disable / Delete
```

> **Badge analogy:** When someone is **hired**, they get a badge. When they **change departments**, the badge's access changes. When they **leave**, the badge is deactivated. That's user lifecycle management.

---

## Objectives

- [x] Create a new user with proper attributes (Joiner)
- [x] Assign security group memberships for access
- [x] Reset a user's password securely
- [x] Disable an account for offboarding (Leaver)
- [x] Review sign-in logs for monitoring

---

## Background — The JML Framework

| Stage | Flow |
|---|---|
| 🎉 **Joiner** | New employee starts → Create account → Assign initial groups → Grant app access |
| 🔄 **Mover** | Employee changes role → Update groups → Adjust permissions → Audit access |
| 👋 **Leaver** | Employee departs → Disable account → Remove access → Archive data |

```
HR notifies IT  →  Account action  →  Access updated  →  Audit logged
```

---

## Part 1 — Joiner: Create the User

**Path:** `portal.azure.com → Microsoft Entra ID → Users → + New user → Create new user`

**Basics tab**

| Field | Value |
|---|---|
| User principal name | `sarah.johnson@<tenant>.onmicrosoft.com` |
| Mail nickname | `sarah.johnson` |
| Display name | `Sarah Johnson` |
| Password | Auto-generated (noted the temporary password) |

**Properties tab**

| Field | Value |
|---|---|
| First name | `Sarah` |
| Last name | `Johnson` |
| Job title | `Software Engineer` |
| Department | `Engineering` |
| Company name | `<Company>` |

Clicked **Review + create**, then **Create**.

> 💡 **Why attributes matter:** Job title, department, and similar attributes drive **dynamic groups** (Lab 6) and **Conditional Access** policies (Lab 7). Accurate data at creation means access is correct automatically.

> 📸 *Screenshot: `screenshots/01-create-user-properties.png`*

---

## Part 2 — Assign Group Memberships

**Path:** `Users → Sarah Johnson → Groups → + Add memberships`

Created the groups first (`Groups → New group`) where they didn't exist yet, then added Sarah:

| Group | Purpose |
|---|---|
| `All Employees` | Baseline access everyone gets |
| `Engineering Team` | Department-specific access |
| `GitHub Access` | Application access group |

> ℹ️ **In production:** These memberships are usually automated with **dynamic groups**, for example all users where `department = "Engineering"`. That requires an Entra ID P1 license.

> 📸 *Screenshot: `screenshots/02-group-memberships.png`*

---

## Part 3 — Reset Password

Password resets are one of the most common IAM and service desk tasks.

**Path:** `Users → Sarah Johnson → Reset password`

1. Chose **Auto-generate password** (or "Let me create the password").
2. Clicked **Reset password** and copied the temporary password.

> 🔐 **Security practices:**
> - Never send passwords by email in plain text
> - Share them through a secure channel (phone call or in person)
> - Require a password change at first sign-in
> - Enable **Self-Service Password Reset (SSPR)** to reduce reset tickets

> 📸 *Screenshot: `screenshots/03-reset-password.png`*

---

## Part 4 — Leaver: Disable the Account

When an employee leaves, their account must be disabled immediately.

**Path:** `Users → [user] → Edit properties → Settings`

1. Set **Block sign in** to **Yes** (in the current portal, this means unchecking **Account enabled**).
2. Clicked **Save**. The user can no longer sign in.

### Disable vs. Delete

| Action | What Happens | When to Use |
|---|---|---|
| **Disable** | The account stays but can't sign in, and can be re-enabled | Most leavers and leaves of absence |
| **Delete** | The account goes to Deleted users and is permanently removed after 30 days, so some data may be lost | Permanent departures, after data is retained per policy |

### Re-enabling an Account (e.g., return from leave)
1. Open the profile → **Edit properties** → **Settings**.
2. Set **Block sign in** to **No** (re-check **Account enabled**).
3. Save, and reset the password if needed.

> 📸 *Screenshot: `screenshots/04-block-sign-in.png`*

---

## Part 5 — Review Sign-in Logs

**Path:** `Microsoft Entra ID → Monitoring → Sign-in logs` (or `Users → Sign-in logs`)

Each entry shows:
- **User:** who tried to sign in
- **Application:** what they tried to reach
- **Status:** success or failure
- **Location:** IP address and location
- **Device:** browser and OS

I used **Add filters** to narrow results by user, status, application, or date range, then opened entries to see the details, including Conditional Access results and the MFA method used.

| Status | Meaning | Action |
|---|---|---|
| Success | User signed in successfully | Normal operation |
| Failure | Authentication failed | Investigate: wrong password? blocked account? |
| Interrupted | User didn't finish signing in | Can point to MFA issues |

> ⚠️ **Red flags to watch for:**
> - Many failures for the same user: possible brute force
> - Sign-ins from unusual locations: possible compromised account
> - After-hours admin sign-ins: investigate immediately

> 📸 *Screenshot: `screenshots/05-signin-logs.png`*

---

## Troubleshooting — Common Problems & Fixes

| Problem | Fix |
|---|---|
| User can't sign in | Check whether the account is blocked, the password expired, or MFA is failing |
| User missing from a group | Check dynamic group rules or manual membership |
| Sign-in shows an unknown location | Could be a VPN; investigate if it looks suspicious |

---

## How This Applies to Real Jobs

| Daily Task | What I Practiced | Scale in Production |
|---|---|---|
| New hire onboarding | Create user + assign groups | 10–50 per week, often automated |
| Access troubleshooting | Check sign-in logs | Dozens of tickets daily |
| Password resets | Manual reset process | SSPR handles 80%+ |
| Offboarding | Disable accounts | Immediately when HR notifies IT |

---

## Lab Series Recap

This capstone pulls together skills from across the series:

| Lab | Skill used here |
|---|---|
| [01](../lab-01-iam-fundamentals/) | Creating users, groups, resets, and disables |
| [06](../lab-06-jml-rbac-abac/) | JML lifecycle and attribute-driven access |
| [07](../lab-07-conditional-access/) | Sign-in logs and Conditional Access results |
| [08](../lab-08-access-requests-approvals/) | Governed access beyond a user's base role |

---

## Skills Demonstrated

`User Lifecycle Management` · `Joiner-Mover-Leaver (JML)` · `Microsoft Entra ID Administration` · `User Provisioning` · `Group-Based Access Control` · `Secure Password Reset` · `Account Deprovisioning` · `Sign-in Log Analysis` · `Security Monitoring`

---

## Folder Structure

```
lab-09-iam-capstone/
├── README.md
└── screenshots/
    ├── 01-create-user-properties.png
    ├── 02-group-memberships.png
    ├── 03-reset-password.png
    ├── 04-block-sign-in.png
    └── 05-signin-logs.png
```

---

*Lab environment: Microsoft Entra ID test tenant. All identities are fictitious test accounts.*

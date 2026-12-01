# Lab 7: Conditional Access Policies — Microsoft Entra ID

![Microsoft Entra ID](https://img.shields.io/badge/Microsoft%20Entra%20ID-0078D4?style=flat&logo=microsoftazure&logoColor=white)
![Conditional Access](https://img.shields.io/badge/Focus-Conditional%20Access-blue?style=flat)
![Zero Trust](https://img.shields.io/badge/Model-Zero%20Trust-black?style=flat)

## Overview

This lab covers **Conditional Access (CA)** in Microsoft Entra ID. CA is how organizations enforce **Zero Trust**: no one is trusted automatically. Instead of only checking a password, the system also looks at where the user is, what device they're on, and how risky the sign-in looks.

Lab 5 set up MFA as a security layer. Conditional Access builds on that by deciding **when** MFA, or a block, is required based on location, device, app, and risk.

I built four controls:
1. **Trusted (named) location** for the corporate office
2. **Require MFA for External Access** for sign-ins from outside the office
3. **Block Legacy Authentication**
4. **Require MFA for Admins** with a compliant device

Then I checked how the policies behave using the **What If** tool and **Sign-in logs**.

```
User signs in  →  Signals evaluated  →  Policies checked  →  Controls applied  →  Access decision
```

---

## The Scenario

> 📩 **Incoming request from the IT Service Desk:**
> *"We need a policy that requires MFA when employees access company apps from outside the office network. Can you set this up in Entra ID?"*

---

## Objectives

- [x] Understand Conditional Access signals, conditions, and controls
- [x] Configure a trusted named location
- [x] Create a CA policy requiring MFA for external access
- [x] Block legacy authentication protocols
- [x] Protect admin accounts with stricter controls
- [x] Validate policies with What If and Sign-in logs

---

## Background — How Conditional Access Works

> **Smart bouncer analogy:** A club bouncer doesn't just check your ID. They also check whether you're on the guest list, whether it's VIP night, and whether you're dressed for it. Different answers lead to different outcomes: welcome in, extra verification, or denied entry.

Every CA policy follows the same pattern:
```
IF   [conditions are met]
THEN [apply these controls]
```

### Conditions (Signals)

| Signal | What It Checks | Examples |
|---|---|---|
| User / Group | Who is signing in | All users, admins only, guests |
| Application | What they're accessing | Office 365, Azure Portal, all apps |
| Location | Where they are | Office IP, home, blocked countries |
| Device | What device they use | Managed, compliant, Windows/Mac/mobile |
| Risk | How suspicious the attempt is | High-risk user, risky sign-in |

### Controls (Actions)

| Control | What It Does | When to Use |
|---|---|---|
| Block access | Denies access completely | High-risk scenarios, blocked locations |
| Require MFA | Requires extra verification | Sensitive apps, external access |
| Require compliant device | Device must meet security standards | Accessing sensitive data |
| Require approved app | User must use a managed app | Mobile access to corporate data |

---

## Part 1 — Configure a Trusted Location

Location-based policies need trusted locations (your offices) defined first.

**Path:** `Entra admin center → Protection → Conditional Access → Named locations → + IP ranges location`

| Setting | Value |
|---|---|
| Name | `Corporate Office` |
| Mark as trusted location | ✓ |
| IP ranges | Office public IP(s), in CIDR format |

**IP range formats:**
- Single IP: `203.0.113.50/32`
- Range: `203.0.113.0/24`

For testing, I used my current public IP address (from searching "what is my IP").

> 📸 *Screenshot: `screenshots/01-named-location.png`*

---

## Part 2 — Policy: Require MFA for External Access

**Path:** `Protection → Conditional Access → + Create new policy`

| Setting | Value |
|---|---|
| Name | `Require MFA for External Access` |
| Users | **Include:** All users · **Exclude:** Emergency access (break-glass) accounts |
| Target resources | All cloud apps |
| Conditions → Locations | Configure: **Yes** · Include: **Any location** · Exclude: **All trusted locations** |
| Grant | Grant access → ✓ **Require multifactor authentication** |
| Enable policy | **Report-only** first, then **On** after testing |

**What it means:** Anyone signing in from **outside** a trusted location must complete MFA.

> ⚠️ **Important:** Always test in **Report-only** mode first. Check the Sign-in logs to see what *would* have happened before turning the policy On.

> 📸 *Screenshot: `screenshots/02-policy-mfa-external.png`*

---

## Part 3 — Policy: Block Legacy Authentication

> **Why it matters:** Legacy authentication (POP, IMAP, SMTP, etc.) doesn't support MFA, so attackers use it to get around MFA policies. Microsoft reports that **99% of password spray attacks** use legacy authentication.

| Setting | Value |
|---|---|
| Name | `Block Legacy Authentication` |
| Users | All users (exclude emergency access accounts) |
| Target resources | All cloud apps |
| Conditions → Client apps | Configure: **Yes** · ✓ Exchange ActiveSync clients · ✓ Other clients · ☐ Browser · ☐ Mobile apps and desktop clients |
| Grant | **Block access** |
| Enable policy | Report-only first, then On |

> 📸 *Screenshot: `screenshots/03-policy-block-legacy-auth.png`*

---

## Part 4 — Policy: Protect Admin Accounts

Admin accounts are prime targets, so they need extra protection.

| Setting | Value |
|---|---|
| Name | `Require MFA for Admins` |
| Users | Select users and groups → **Directory roles** → Global Administrator, User Administrator, etc. |
| Target resources | All cloud apps |
| Grant | Grant access → ✓ Require multifactor authentication · ✓ Require device to be marked as compliant · **Require all the selected controls** |
| Enable policy | **On**, enforced immediately for admins |

> 🛡️ **Defense in depth:** Admins should also have privileged access workstations (PAWs) and **PIM (Privileged Identity Management)** for just-in-time access.

> 📸 *Screenshot: `screenshots/04-policy-admins.png`*

---

## Part 5 — Validate the Policies

### What If Tool
**Path:** `Protection → Conditional Access → What If`

1. Selected a test user.
2. Selected a cloud app (e.g., Office 365).
3. Set conditions to compare outcomes:
   - **IP address:** office IP vs. a random external IP
   - **Device platform:** Windows, iOS, etc.
   - **Client app:** Browser vs. legacy
4. Clicked **What If** to see which policies apply and what the result would be.

### Sign-in Logs
**Path:** `Users → Sign-in logs`

1. Added the filter **Conditional Access: Report-only**.
2. Opened entries and reviewed the **Conditional Access** / **Report-only** tabs to see which policies were evaluated and their results.

> 📸 *Screenshots: `screenshots/05-what-if-results.png`, `screenshots/06-signin-logs-report-only.png`*

---

## Policy Summary

| Policy | Who | Condition | Control | State |
|---|---|---|---|---|
| Require MFA for External Access | All users (excl. break-glass) | Outside trusted locations | Require MFA | Report-only → On |
| Block Legacy Authentication | All users (excl. break-glass) | Legacy client apps | Block access | Report-only → On |
| Require MFA for Admins | Admin directory roles | Any sign-in | MFA **and** compliant device | On |

---

## Troubleshooting — Common Problems & Fixes

| Problem | Fix |
|---|---|
| Everyone is blocked from an app | Check how the policies combine, use **What If**, and make sure break-glass accounts are excluded |
| MFA is not prompting | Verify the user and app are in the policy's scope and the policy is **On** (not Report-only) |
| User can't sign in from home | Check the location policy, and add a named location if that's appropriate |

> 💡 **Best practice:** Always exclude at least one **emergency access (break-glass) account** from CA policies. Otherwise a misconfigured policy can lock out every admin.

---

## Real-World Job Relevance

Conditional Access is daily work for **IAM Engineers and Identity/Security Analysts**:

- **Policy design:** Designing and implementing CA policies to meet security requirements
- **Ticket troubleshooting:** Investigating "why was I blocked?" tickets using Sign-in logs and What If
- **Balancing security and usability:** Protecting access without adding unnecessary MFA prompts
- **Incident response:** Tightening policies in response to security alerts, such as blocking countries or requiring compliant devices
- **Compliance:** Documenting policies for audits

---

## Skills Demonstrated

`Conditional Access` · `Zero Trust` · `Named / Trusted Locations` · `MFA Enforcement` · `Legacy Authentication Blocking` · `Privileged Account Protection` · `Device Compliance` · `Report-only Testing` · `What If Tool` · `Sign-in Log Analysis`

---

## Folder Structure

```
lab-07-conditional-access/
├── README.md
└── screenshots/
    ├── 01-named-location.png
    ├── 02-policy-mfa-external.png
    ├── 03-policy-block-legacy-auth.png
    ├── 04-policy-admins.png
    ├── 05-what-if-results.png
    └── 06-signin-logs-report-only.png
```

---

*Lab environment: Microsoft Entra ID test tenant. All identities are fictitious test accounts. IP addresses shown are documentation examples (RFC 5737).*

# 🎄 TryHackMe Advent of Cyber 2026

## Day 01 – Who's Home?

\<details> \<summary>Challenge Information\</summary>

- **Platform:** TryHackMe
- **Event:** Advent of Cyber 2026
- **Day:** 01
- **Room:** Who's Home?
- **Difficulty:** Easy
- **Completion:** 100%
- **Category:** Windows Security / User Account Investigation

\</details>

---

## 🎯 Objective

Investigate the Wareville workstation to identify an unauthorized user account by examining:

- Local user accounts
- Administrator group membership
- Windows Security Event Logs
- Successful login activity
- User evidence from Notice Board and Mail

The objective was to identify the imposter and disable their account.

## 🔍 Investigation Walkthrough

### 1. Enumerating User Accounts

Opened **Local Users and Groups → Users**.

Identified the following accounts:

| Username      | Full Name / Description        |
| ------------- | ------------------------------ |
| Administrator | Built-in account               |
| betti_user    | Betti Dangs                    |
| buzz          | Buzz                           |
| Guest         | Built-in account               |
| holly         | Holly – Town Records           |
| McSkidy_Admin | McSkidy – SOC Lead             |
| svc_backup    | Nightly backup service account |
| vihari        | Vihari – IT Lead               |

### 2. Checking Administrator Membership

Opened:

`Local Users and Groups → Groups → Administrators`

Identified the following members:

- Administrator
- betti_user
- McSkidy_Admin
- vihari

**Finding:** betti_user had administrator privileges and required further investigation.

### 3. Investigating Account Creation – Event ID 4720

Opened Event Viewer and filtered the Security log using:

`Event ID: 4720`

Confirmed the following:

| Attribute       | Finding       |
| --------------- | ------------- |
| Account created | betti_user    |
| Created by      | Administrator |
| Date            | 29/11/2026    |
| Time            | 23:47:36      |

Event ID 4720 indicates that a user account was created.

### 4. Investigating Successful Logins – Event ID 4624

Filtered the Security log using:

`Event ID: 4624`

Investigated login activity between 30 November at 18:00 and 1 December at 08:00.

| Account    | Date and Time       | Logon Type  |
| ---------- | ------------------- | ----------- |
| betti_user | 01/12/2026 03:12:47 | 10 – Remote |
| svc_backup | 01/12/2026 02:00:03 | 5 – Service |
| vihari     | 30/11/2026 22:15:31 | 10 – Remote |

**Important observation:**

- betti_user had an unexpected remote login.
- svc_backup had a service login consistent with its backup-service description.
- Vihari required further verification through the workstation evidence.

### 5. Checking Notice Board and Mail

Reviewed the workstation's Notice Board and Mail to investigate the employees' identities and their reasons for accessing the workstation.

Confirmed:

- Employee of the Month: Vihari
- New Intern: Buzz

### 6. Disabling the Unauthorized Account

Returned to:

`Local Users and Groups → Users → betti_user → Properties`

On the General tab:

1. Selected **Account is disabled**.
2. Clicked **Apply**.
3. Confirmed that the account was successfully disabled.

The challenge accepted the action and awarded the completion flag.

---

## 🏁 Final Results

| Item                  | Answer      |
| --------------------- | ----------- |
| Employee of the Month | Vihari      |
| New Intern            | Buzz        |
| Unauthorized account  | betti_user  |
| Full name             | Betti Dangs |
| Room completion       | 100%        |

### 🏆 Completion Flag

`THM{b3tt1_d4ngs_l0ck3d_0ut}`

---

## 📚 Key Concepts Learned

| Event ID | Description              |
| -------- | ------------------------ |
| 4720     | User account created     |
| 4624     | Successful account login |
| 4625     | Failed account login     |

Other concepts:

- Windows Local Users and Groups
- Administrator privileges
- Windows Event Viewer
- Authentication log analysis
- Remote login investigation
- Suspicious account detection
- Account disabling

## 💡 Key Takeaway

This challenge demonstrated how user account enumeration and Windows Security Event Logs can help identify suspicious account activity.

Monitoring account creation, administrator membership and unusual authentication events is an important part of security monitoring and incident response.

---

## 📈 Advent of Cyber 2026 Progress

- [x] Day 01 – Who's Home?
- [ ] Day 02 – Upcoming
- [ ] Remaining challenges

**Progress: 1/24 completed**

*More daily writeups will be added as I progress through Advent of Cyber 2026.*

---

**Disclaimer:** This repository contains personal learning notes and investigation observations. TryHackMe owns its challenge materials and trademarks. Follow the event's sharing rules when publishing challenge-related content.

\#TryHackMe #AdventOfCyber2026 #CyberSecurity #BlueTeam #WindowsSecurity #SOCAnalyst

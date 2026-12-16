---
title: "TryHackMe Advent of Cyber 2026 Day 16: Footprints in the Snow | SSH Brute-Force Detection"
description: "Complete Day 16 walkthrough covering SSH authentication, Hydra, Linux authentication logs, brute-force detection, and SOC investigation."
permalink: /day-16/
tags:
  - TryHackMe
  - Advent of Cyber 2026
  - Footprints in the Snow
  - SSH
  - Linux
  - Authentication Logs
  - Brute-Force Detection
  - SOC
  - Blue Team
---

# 🎄 TryHackMe Advent of Cyber 2026 — Day 16: Footprints in the Snow

<p align="center">
  <img src="https://img.shields.io/badge/TryHackMe-Advent%20of%20Cyber%202026-red?style=for-the-badge&logo=tryhackme" alt="TryHackMe Advent of Cyber 2026" />
  <img src="https://img.shields.io/badge/Day-16-blue?style=for-the-badge" alt="Day 16" />
  <img src="https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge" alt="Completed" />
</p>

**Platform:** TryHackMe  
**Event:** Advent of Cyber 2026  
**Day:** 16  
**Room:** Footprints in the Snow  
**Category:** Linux Security · SSH · Authentication Monitoring · SOC  
**Primary Evidence:** `/var/log/auth.log.1`  
**Primary Focus:** SSH Brute-Force Detection  
**Room Status:** ✅ Completed — 100%

---

## 🎥 Day 16 — Video Walkthrough

Watch my Advent of Cyber 2026 Day 16 walkthrough on YouTube.

<p align="center">
  <a href="https://youtu.be/TDwmg2FkGJI">
    <img
      src="https://img.youtube.com/vi/TDwmg2FkGJI/maxresdefault.jpg"
      alt="TryHackMe Advent of Cyber 2026 Day 16 — Footprints in the Snow"
      width="800"
    />
  </a>
</p>

<p align="center">
  <a href="https://youtu.be/TDwmg2FkGJI">
    ▶️ Watch the Complete Video on YouTube
  </a>
</p>

---

## 📌 1. Introduction

In Day 16 of TryHackMe Advent of Cyber 2026, I investigated an SSH password brute-force attack against a Linux server in Wareville.

The GET Bandits discovered a forgotten server connected to the town's network and attempted to gain access through repeated SSH login attempts.

McSkidy's SOC team detected hundreds of failed authentication attempts, but the server was eventually compromised.

My objective was to investigate the Linux authentication logs and determine:

- Whether the server was under a brute-force attack.
- Which IP address was responsible for the activity.
- Which usernames were targeted.
- Which targeted account actually existed.
- Whether the attacker successfully authenticated.
- When the first successful login occurred.

This room demonstrates how SOC analysts investigate suspicious authentication activity using Linux logs and command-line tools.

## 🎯 2. Learning Objectives

Through this room, I learned:

- How SSH works and how remote authentication is performed.
- The difference between password and SSH key authentication.
- How SSH password brute-force attacks work.
- How attackers use automated tools such as Hydra.
- How to recognise suspicious login attempts.
- How to investigate Linux authentication logs.
- How to identify suspicious source IP addresses.
- How to distinguish valid and invalid usernames.
- How to identify successful authentication attempts.
- How to build an incident timeline.
- How to recommend defensive security controls.

---

## 🖥️ 3. Lab Environment

| Detail | Information |
|---|---|
| Platform | TryHackMe |
| Event | Advent of Cyber 2026 |
| Challenge | Day 16 |
| Room | Footprints in the Snow |
| Operating System | Linux |
| Lab Username | `analyst` |
| SSH Service | Port 22 |
| Authentication Log | `/var/log/auth.log.1` |
| Investigation Type | SSH Authentication Log Analysis |
| Room Progress | 100% |

**Lab credentials provided by TryHackMe:**

```text
Username: analyst
Password: Analyst123!
```

The lab machine IP was dynamically assigned by TryHackMe, so the temporary address is not included in this documentation.

---

## 🔍 4. Task 1 — Incident Detection

### Scenario

The town of Wareville was under attack again.

The GET Bandits discovered a forgotten server connected to the town's network and attempted to break into it.

McSkidy's SOC team detected hundreds of failed login attempts originating from an unknown machine.

Before the team could block the attacker, the server was compromised.

The investigation required understanding SSH authentication, identifying brute-force activity, and determining whether the attackers successfully logged into the system.

### Lab Setup

The first step was to start:

- AttackBox.
- Lab Machine.

After starting the lab machine, I connected to it through SSH.

Example command:

```bash
ssh analyst@<MACHINE_IP>
```

I used the credentials provided by TryHackMe.

**Task 1:** ✅ Completed.

---

## 🐧 5. Task 2 — Starting From the Basics

Before investigating the attack, I reviewed the fundamentals of SSH and Linux authentication.

### 5.1 What Is SSH?

SSH stands for **Secure Shell**.

It is a network protocol that allows users to securely connect to remote computers over a network.

System administrators commonly use SSH for:

- Remote server administration.
- Installing and updating software.
- Troubleshooting Linux systems.
- Transferring files.
- Executing commands remotely.

### 5.2 How SSH Authentication Works

The authentication process follows these steps:

| Step | Description |
|---|---|
| 1. Connection | A user connects to the SSH service. |
| 2. Username | The user specifies the account to access. |
| 3. Authentication | The server requests proof of identity. |
| 4. Verification | The server checks the supplied credentials. |
| 5. Access | A successful login creates a remote shell session. |

### 5.3 Password Authentication vs SSH Key Authentication

SSH supports different authentication methods.

| Feature | Password Authentication | SSH Key Authentication |
|---|---|---|
| Authentication | Username and password | Public/private key pair |
| User interaction | Usually enters a password | Uses a private key |
| Main weakness | Weak passwords can be guessed | Private-key theft or exposure |
| Security | Depends heavily on password strength | Strong when keys are managed correctly |

**Password Authentication**

Users authenticate using their username and password.

Weak, reused, or predictable passwords can be targeted through repeated login attempts.

**SSH Key Authentication**

SSH key authentication uses two cryptographic keys:

- Public key: Stored on the server.
- Private key: Kept securely by the user.

The client proves possession of the matching private key during authentication.

SSH key authentication is generally more resistant to password-guessing attacks.

### 5.4 Connecting to an SSH Server

Basic SSH syntax:

```bash
ssh username@server_ip
```

Connecting using a private key:

```bash
ssh -i id_rsa.pem username@server_ip
```

The `-i` option specifies the private key file.

### 5.5 Checking Linux User Identity

After connecting to the compromised host, I executed:

```bash
id
```

The `id` command displays information about the current Linux user, including:

- UID (User ID).
- Primary group.
- Supplementary groups.

**Question:** What UID number do you see after running the `id` command?

**Correct Answer:**

```text
1002
```

**Task 2:** ✅ Completed.

---

## ⚔️ 6. Task 3 — Threat Actor's Side

### 6.1 What Is a Brute-Force Attack?

A brute-force attack is a technique in which an attacker repeatedly tries different password combinations until the correct password is discovered.

Attackers may use:

- Common-password lists.
- Dictionary-based guesses.
- Previously exposed credentials.
- Automated password-testing tools.

Weak passwords make accounts easier to compromise.

### 6.2 How SSH Brute-Force Attacks Work

A typical SSH brute-force attack involves several stages:

| Stage | Activity |
|---|---|
| 1. Discovery | Identify a server running SSH. |
| 2. Account selection | Identify usernames to target. |
| 3. Password attempts | Test different password candidates. |
| 4. Authentication | Determine whether a credential is valid. |
| 5. Access | Successful authentication provides a remote session. |

### 6.3 Understanding Hydra

**Hydra (THC Hydra)** is a network login auditing tool.

It supports multiple services, including:

- SSH
- FTP
- HTTP
- Other network authentication services

Security professionals use tools such as Hydra during authorised penetration tests to identify weak credentials.

The room introduces this syntax for authorised lab testing:

```bash
hydra -l <USERNAME> -P <WORDLIST> ssh://<AUTHORISED_LAB_HOST>
```

| Option | Meaning |
|---|---|
| `-l` | Specifies the username |
| `-P` | Specifies a password list |
| `ssh://` | Specifies the SSH service |
| Target | Specifies the authorised target host |

### 6.4 Why Brute-Force Attacks Succeed

**Weak passwords:** Common and short passwords are easier to guess.

**Password reuse:** Credentials exposed from another service may also work on SSH.

**Username discovery:** Knowing valid usernames reduces the number of possibilities.

**Automation:** Automated tools can perform repeated attempts much faster than manual guessing.

**Insufficient protection:** Missing rate limits and monitoring make repeated attempts easier.

**Question:** Which tool do attackers regularly use for brute-force attacks?

**Correct Answer:**

```text
hydra
```

**Task 3:** ✅ Completed.

---

## 🛡️ 7. Task 4 — Ready to Detect

This was the main investigation task of the room.

The GET Bandits attempted to hide their activity, but their SSH authentication attempts left evidence behind in the Linux authentication logs.

The objective was to investigate:

```text
/var/log/auth.log.1
```

### 7.1 Understanding Linux Authentication Logs

Linux authentication logs record important authentication-related events, including:

- Successful logins.
- Failed password attempts.
- Invalid usernames.
- Authentication methods.
- Source IP addresses.
- Event timestamps.

On many Debian-based and Ubuntu-based Linux systems, authentication events are stored in:

```text
/var/log/auth.log
```

Older records may be moved into rotated log files such as:

```text
/var/log/auth.log.1
```

### 7.2 Important Authentication Log Messages

| Log Entry | Meaning |
|---|---|
| `Failed password` | Password authentication was rejected. |
| `invalid user` | The supplied username does not exist. |
| `Accepted password` | Password authentication succeeded. |
| `Accepted publickey` | Public-key authentication succeeded. |

A single failed login may result from a typing mistake.

However, repeated failures from the same source IP, especially followed by a successful login, can indicate brute-force activity.

### 7.3 Viewing Authentication Logs

To read the complete authentication log:

```bash
cat /var/log/auth.log.1
```

To identify failed password attempts:

```bash
grep "Failed password" /var/log/auth.log.1
```

To identify successful password authentications:

```bash
grep "Accepted password" /var/log/auth.log.1
```

To search for important authentication events together:

```bash
grep -E 'Failed password|Accepted password|Invalid user' /var/log/auth.log.1
```

These commands help an analyst narrow thousands of log entries into a smaller set of relevant security events.

### 7.4 Spotting Brute-Force Behaviour

The following patterns can indicate suspicious SSH activity:

- Repeated login attempts from the same source IP.
- Many username attempts from one IP address.
- Repeated failed attempts against a specific username.
- Invalid usernames appearing repeatedly.
- A successful login after a large number of failures.

### 7.5 Identifying the Attacker's IP Address

The investigation identified the source IP responsible for the brute-force activity.

**Verified finding:**

```text
192.168.130.54
```

This was the IP address used for the brute-force attack.

### 7.6 Identifying Targeted Usernames

The investigation identified three targeted usernames.

**Verified findings:**

```text
it-admin
it-backup
it-support
```

The usernames are listed in alphabetical order, as required by TryHackMe.

### 7.7 Identifying the Existing User Account

Not every username targeted by an attacker necessarily exists on the Linux system.

The investigation confirmed that the account which actually existed on the compromised server was:

```text
it-support
```

This distinction is important during authentication-log analysis because invalid usernames and existing accounts represent different investigation findings.

### 7.8 Identifying the First Successful Login

After identifying the active account, the next step was to determine when its password was first successfully used.

**Verified timestamp:**

```text
2026-07-28 10:27:29
```

This was the first successful password authentication reported by the completed room investigation.

### 7.9 Final Investigation Findings

| Investigation | Verified Result |
|---|---|
| Attack Type | SSH Password Brute-Force |
| Attacker IP | `192.168.130.54` |
| Targeted Users | `it-admin`, `it-backup`, `it-support` |
| Existing Account | `it-support` |
| First Successful Authentication | `2026-07-28 10:27:29` |
| Account Compromise | Confirmed |

### 7.10 Incident Timeline

The available evidence supports the following sequence:

1. Repeated SSH password attempts were recorded.
2. The activity originated from `192.168.130.54`.
3. Three usernames were targeted.
4. The existing account was identified as `it-support`.
5. Successful password authentication occurred at `2026-07-28 10:27:29`.

**Investigation conclusion:**

The server was under an SSH brute-force attack.

The attacker eventually authenticated successfully using the existing `it-support` account.

This confirms a successful account compromise within the TryHackMe lab scenario.

**Task 4:** ✅ Completed.

---

## ✅ 8. Final Room Answers

All questions were successfully answered in TryHackMe.

| Question | Correct Answer |
|---|---|
| Was the server actually under a brute-force attack? | `Yea` |
| Which IP address was used for the brute-force attack? | `192.168.130.54` |
| Which users were targeted? | `it-admin, it-backup, it-support` |
| Which user account actually exists? | `it-support` |
| When was the password first cracked? | `2026-07-28 10:27:29` |

<p align="center">
  <img src="https://img.shields.io/badge/Room%20Progress-100%25-brightgreen?style=for-the-badge" alt="Room Progress 100%" />
  <img src="https://img.shields.io/badge/Tasks-4%2F4-success?style=for-the-badge" alt="4 Tasks Completed" />
</p>

**Room Status:** ✅ Completed — 100%

---

## 🔎 9. SOC Analyst L1 — Detection and Response

This challenge demonstrates how Linux authentication logs support real-world SOC investigations.

### 9.1 What Should a SOC Analyst Monitor?

A SOC analyst should monitor the following indicators:

| Indicator | Security Significance |
|---|---|
| Repeated failed SSH attempts | Possible brute-force activity |
| Many usernames from one IP | Possible username enumeration |
| Repeated failures against one account | Possible targeted attack |
| Invalid user events | Possible account discovery |
| Successful login after multiple failures

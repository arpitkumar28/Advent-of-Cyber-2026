---
title: "TryHackMe Advent of Cyber 2026 Day 16: Footprints in the Snow | SSH Brute-Force Detection"
description: "Day 16 walkthrough covering SSH authentication, Linux authentication logs, brute-force detection, and SOC investigation."
permalink: /day-16/
tags:
  - TryHackMe
  - Advent of Cyber 2026
  - SSH
  - Linux Authentication Logs
  - Brute-Force Detection
  - Incident Investigation
  - SOC
  - Blue Team
---

# 🎄 TryHackMe Advent of Cyber 2026 — Day 16: Footprints in the Snow

**Platform:** TryHackMe  
**Event:** Advent of Cyber 2026  
**Day:** 16  
**Room:** Footprints in the Snow  
**Category:** Linux Security · Authentication Monitoring · SOC · Blue Team  
**Primary Evidence:** `/var/log/auth.log.1`  
**Status:** ✅ Completed — 100%

---

## 1. Introduction

In Day 16 of TryHackMe Advent of Cyber 2026, I investigated an SSH password brute-force incident affecting a Linux server in Wareville.

The GET Bandits attempted repeated SSH logins against several account names.

The investigation focused on Linux authentication logs to determine:

- Whether the activity was a brute-force attack.
- Which IP address was responsible.
- Which usernames were targeted.
- Which user account actually existed.
- Whether the attacker successfully authenticated.
- When the first successful login occurred.

This challenge demonstrates how SOC analysts use Linux authentication logs to identify suspicious login activity and investigate potential account compromise.

## 2. Learning Objectives

Through this room, I practised:

- Understanding SSH and remote authentication.
- Comparing password and SSH key authentication.
- Understanding password brute-force attacks.
- Learning about Hydra.
- Recognising suspicious SSH login patterns.
- Analysing Linux authentication logs.
- Identifying attacker IP addresses.
- Identifying targeted usernames.
- Finding successful authentication events.
- Developing defensive security recommendations.

## 3. Lab Environment

| Detail | Information |
|---|---|
| Platform | TryHackMe |
| Event | Advent of Cyber 2026 |
| Day | 16 |
| Room | Footprints in the Snow |
| Target OS | Linux |
| Lab username | `analyst` |
| Main service | SSH |
| Evidence file | `/var/log/auth.log.1` |
| Investigation type | Authentication Log Analysis |
| Room status | Completed — 100% |

The lab IP was dynamically assigned by TryHackMe and is not included because lab addresses are temporary.

---

## 4. Task 1 — Incident Detection

### Scenario

The GET Bandits discovered a forgotten server connected to Wareville's network.

McSkidy's SOC team detected hundreds of failed login attempts coming from an unknown machine.

Before the team could block the attacker, the server was compromised.

The objective was to investigate the authentication activity and determine whether the attackers successfully accessed the environment.

### Investigation approach

The first step was to start the TryHackMe lab machine and connect to it using SSH.

Example connection syntax:

```bash
ssh analyst@<LAB_MACHINE_IP>
```

The provided lab credentials were used only inside the authorised TryHackMe environment.

**Task 1: Completed.**

---

## 5. Task 2 — Starting From the Basics

### 5.1 What is SSH?

SSH stands for Secure Shell.

It is a network protocol that allows users to securely connect to remote computers.

System administrators commonly use SSH for:

- Remote server administration.
- Software installation and updates.
- Troubleshooting.
- File transfers.
- Remote command execution.

### 5.2 How SSH Authentication Works

The authentication process follows these steps:

1. The client connects to the SSH service.
2. The client provides a username.
3. The server requests authentication.
4. The user provides a password or another supported authentication method.
5. The server verifies the credentials.
6. Successful authentication creates a remote shell session.

### 5.3 Password Authentication vs SSH Key Authentication

| Feature | Password Authentication | SSH Key Authentication |
|---|---|---|
| Authentication | Username and password | Public/private key pair |
| User interaction | Usually enters password | Uses private key |
| Main weakness | Password guessing and reuse | Private-key theft or exposure |
| Security | Depends heavily on password strength | Strong when keys are managed correctly |

SSH key authentication is generally more resistant to password-guessing attacks.

However, private keys must be protected with appropriate permissions and secure management practices.

### 5.4 Connecting to an SSH Server

Basic syntax:

```bash
ssh username@server_ip
```

Using a private key:

```bash
ssh -i id_rsa.pem username@server_ip
```

The `-i` option specifies the private key file.

### 5.5 Checking Linux User Identity

After connecting to the compromised host, I used:

```bash
id
```

The `id` command displays the current user's UID, primary group, and supplementary group memberships.

**Verified result:**

| Field | Result |
|---|---|
| UID | `1002` |

**Task 2: Completed.**

---

## 6. Task 3 — Threat Actor's Side

### 6.1 What is a Brute-Force Attack?

A brute-force attack is a technique in which an attacker repeatedly attempts different passwords until a valid password is discovered.

Attackers may use:

- Common-password lists.
- Previously exposed credentials.
- Dictionary-based guesses.
- Automated password-testing tools.

Weak passwords make accounts easier to compromise.

### 6.2 How SSH Brute-Force Attacks Work

A typical SSH brute-force investigation involves understanding these stages:

| Stage | Activity |
|---|---|
| 1. Discovery | Identify a server running SSH. |
| 2. Account selection | Identify usernames to investigate. |
| 3. Password attempts | Test candidate passwords. |
| 4. Authentication | Determine whether a credential is valid. |
| 5. Access | Successful authentication creates a remote session. |

### 6.3 Understanding Hydra

Hydra (THC Hydra) is a network login auditing tool.

It supports multiple services, including SSH, FTP, and HTTP.

The room introduces the following syntax for authorised lab testing:

```bash
hydra -l <USERNAME> -P <WORDLIST> ssh://<AUTHORISED_LAB_HOST>
```

| Option | Purpose |
|---|---|
| `-l` | Specifies the username |
| `-P` | Specifies a password list |
| `ssh://` | Specifies the SSH service |
| Target | Specifies the authorised lab host |

Security professionals can use password-auditing tools during authorised penetration tests to identify weak credentials.

### 6.4 Why Brute-Force Attacks Succeed

**Weak passwords:** Short and common passwords are easier to guess.

**Password reuse:** Credentials exposed from another service may work on SSH.

**Username discovery:** Knowing usernames reduces the number of possibilities.

**Automation:** Automated tools can perform repeated login attempts quickly.

**Insufficient protection:** Missing rate limits and monitoring make repeated attempts easier.

**Task 3 answer:** `hydra`

**Task 3: Completed.**

---

## 7. Task 4 — Ready to Detect

This was the main SOC investigation task.

The objective was to investigate the rotated Linux authentication log:

```text
/var/log/auth.log.1
```

### 7.1 Understanding Linux Authentication Logs

Linux authentication logs contain information about authentication activity, including:

- Successful logins.
- Failed password attempts.
- Invalid usernames.
- Authentication methods.
- Source IP addresses.
- Event timestamps.

On many Debian-based and Ubuntu-based systems, authentication records are stored in:

```text
/var/log/auth.log
```

Older records may be moved into rotated files such as:

```text
/var/log/auth.log.1
```

### 7.2 Important Authentication Log Messages

| Log message | Meaning |
|---|---|
| `Failed password` | Password authentication was rejected. |
| `invalid user` | The supplied username does not exist. |
| `Accepted password` | Password authentication succeeded. |
| `Accepted publickey` | Public-key authentication succeeded. |

A single failed login may be caused by a typing error.

However, hundreds of failures within a short period, particularly from the same source IP, can indicate brute-force activity.

### 7.3 Viewing Authentication Logs

To read the authentication log:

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

To review important authentication events together:

```bash
grep -E 'Failed password|Accepted password|Invalid user' /var/log/auth.log.1
```

These commands help an analyst narrow down a large authentication log to relevant security events.

### 7.4 Identifying Brute-Force Behaviour

Important indicators include:

- Repeated failed logins from the same source IP.
- Multiple username attempts from one IP address.
- Repeated attempts against a particular account.
- Invalid usernames appearing in the logs.
- A successful login after several failed attempts.

These patterns help analysts determine whether an authentication event is normal or suspicious.

### 7.5 Investigating the Attacker's IP Address

The investigation identified the following source IP:

```text
192.168.130.54
```

This was the IP address associated with the brute-force activity.

### 7.6 Identifying Targeted Usernames

The investigation identified three targeted accounts:

```text
it-admin
it-backup
it-support
```

The usernames are listed alphabetically.

### 7.7 Identifying the Existing Account

The investigation established that the account which actually exists on the compromised server was:

```text
it-support
```

This distinction is important.

An invalid username indicates an account that does not exist, whereas a valid account may be successfully authenticated if the attacker discovers its password.

### 7.8 Identifying the First Successful Login

The first successful password authentication occurred at:

```text
2026-07-28 10:27:29
```

This timestamp identifies the first successful authentication reported by the completed room investigation.

### 7.9 Final Investigation Findings

| Investigation | Verified Result |
|---|---|
| Attack type | SSH Brute-Force |
| Attacker IP | `192.168.130.54` |
| Targeted users | `it-admin`, `it-backup`, `it-support` |
| Existing account | `it-support` |
| First successful authentication | `2026-07-28 10:27:29` |
| Compromise | Confirmed |

### 7.10 Incident Timeline

The available evidence supports this incident sequence:

1. Repeated SSH password attempts occurred.
2. The activity originated from `192.168.130.54`.
3. Three usernames were targeted.
4. The existing account was identified as `it-support`.
5. A successful password authentication occurred at `2026-07-28 10:27:29`.

**Investigation conclusion:**

The server was under an SSH password brute-force attack.

The attacker eventually authenticated successfully using the existing `it-support` account.

This confirms a successful account compromise within the lab scenario.

---

## 8. Final Room Answers

| Question | Correct Answer |
|---|---|
| Was the server under a brute-force attack? | `Yea` |
| Which IP address was used? | `192.168.130.54` |
| Which users were targeted? | `it-admin, it-backup, it-support` |
| Which user account exists? | `it-support` |
| When was the password first cracked? | `2026-07-28 10:27:29` |

**Room Progress: 100%**

All tasks successfully completed.

---

## 9. SOC Analyst L1 — Detection and Response

This challenge demonstrates how Linux authentication logs can support real-world SOC investigations.

### 9.1 What Should a SOC Analyst Monitor?

A SOC analyst should monitor the following authentication indicators:

| Indicator | Security significance |
|---|---|
| Repeated failed SSH attempts | Possible brute-force activity |
| Many usernames from one IP | Possible username enumeration |
| Repeated failures against one account | Possible targeted password attack |
| Invalid user events | Possible account discovery |
| Successful login after multiple failures | Possible account compromise |
| Unusual login time | Potentially suspicious authentication |
| Unfamiliar source IP | Possible unauthorised access |

### 9.2 Recommended Incident Response

When suspicious SSH authentication activity is detected:

1. Preserve authentication logs and record the investigation time range.
2. Identify the source IP address.
3. Determine which accounts were targeted.
4. Check whether any authentication attempts succeeded.
5. Escalate potential account compromise.
6. Contain the activity through approved security controls.
7. Reset affected credentials and revoke compromised sessions or keys where appropriate.
8. Review processes, files, scheduled tasks, and shell activity associated with the account.
9. Investigate possible lateral movement.
10. Document the evidence and incident timeline.

A successful login does not establish the full extent of an intrusion. Additional endpoint and network investigation is necessary.

### 9.3 Defensive Recommendations

| Security Control | Purpose |
|---|---|
| SSH key authentication | Reduces password-guessing exposure |
| Strong unique passwords | Reduces weak-password risks |
| Disable password SSH authentication where appropriate | Removes password-based SSH login |
| Disable direct root login | Reduces privileged-account exposure |
| Restrict SSH access through VPN or firewall rules | Reduces network exposure |
| Fail2ban or equivalent rate limiting | Helps restrict repeated failed attempts |
| Centralised log monitoring | Supports detection and investigation |
| Account permission reviews | Limits the impact of compromised accounts |
| Credential rotation | Reduces the usefulness of exposed passwords |

Lockout and rate-limiting policies should be designed carefully to avoid accidental denial of service against legitimate users.

---

## 10. Useful Linux Commands Reference

| Command | Purpose |
|---|---|
| `ssh analyst@<LAB_MACHINE_IP>` | Connect to the lab host |
| `id` | Display user identity and UID |
| `cat /var/log/auth.log.1` | Read authentication logs |
| `grep "Failed password" /var/log/auth.log.1` | Find failed logins |
| `grep "Accepted password" /var/log/auth.log.1` | Find successful password logins |
| `grep -E 'Failed password\|Accepted password\|Invalid user' /var/log/auth.log.1` | Filter important authentication events |

### Count Failed Logins by Source IP

```bash
grep 'Failed password' /var/log/auth.log.1 \
  | grep -oP 'from \K[0-9.]+' \
  | sort | uniq -c | sort -nr
```

### Extract Targeted Usernames

```bash
grep 'Failed password' /var/log/auth.log.1 \
  | sed -E 's/.*Failed password for (invalid user )?([^ ]+) from .*/\2/' \
  | sort -u
```

### Review Successful Password Logins

```bash
grep 'Accepted password' /var/log/auth.log.1
```

These are read-only examples for analysing authentication records on authorised systems.

---

## 11. Skills Practised

| Skill | Learning Outcome |
|---|---|
| SSH | Understand remote authentication |
| Linux CLI | Navigate and inspect Linux systems |
| User Enumeration | Understand Linux UID information |
| Authentication Logs | Investigate SSH login activity |
| Grep | Filter authentication records |
| Brute-Force Detection | Identify suspicious login patterns |
| IP Investigation | Identify suspicious source addresses |
| Incident Timeline | Correlate authentication events |
| SOC Analysis | Identify and report potential compromise |
| Defensive Security | Recommend preventive controls |

---

## 12. Key Takeaways

1. SSH is commonly used for secure remote administration.
2. Weak passwords can expose accounts to brute-force attacks.
3. Hydra is a tool used for authorised network login auditing.
4. Linux authentication logs provide valuable evidence of login activity.
5. Repeated failures from the same IP can indicate brute-force activity.
6. Invalid usernames and existing accounts must be distinguished.
7. A successful login after repeated failures is a significant compromise indicator.
8. Source IP addresses, timestamps, and usernames help establish an incident timeline.
9. Strong authentication and centralised monitoring improve SSH security.
10. SOC analysts must preserve evidence and investigate activity after a suspected compromise.

---

## 13. Disclaimer

This write-up documents an educational exercise performed in the authorised TryHackMe Advent of Cyber lab environment.

It is intended for cybersecurity education, defensive analysis, and authorised security testing.

All testing should be performed only on systems for which explicit permission has been granted.

---

## 🎄 Day 16 Completed!

**TryHackMe Advent of Cyber 2026 — Footprints in the Snow**

- Room completion: 100%
- Tasks completed: 4/4
- Focus: SSH Brute-Force Detection
- Primary skill: Linux Authentication Log Analysis
- Career relevance: SOC Analyst L1 / Blue Team

*Learning cybersecurity one challenge at a time.*

**Keep learning. Keep investigating. Keep securing. 🔐**

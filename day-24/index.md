---
title: "Day 24: Final Cybersecurity Showdown Review"
description: "Review phishing, web exploitation, SQL injection, IDOR, SIEM, Wireshark, AWS IAM and Linux concepts across the final Advent of Cyber challenge."
permalink: /day-24/
tags:
  - TryHackMe
  - Advent of Cyber 2026
  - The Final Showdown
  - Phishing
  - Web Security
  - SQL Injection
  - IDOR
  - Digital Forensics
  - EXIF
  - SIEM
  - Linux
  - Wireshark
  - Nmap
  - AWS
  - IAM
  - Prompt Injection
  - SOC
---

# Day 24: Final Cybersecurity Showdown Review

## Learning focus

This is a cross-topic revision challenge, not a replacement for the detailed daily investigations. It tests whether phishing, web, SIEM, Linux, network and cloud concepts can be recognized under final-showdown constraints.

<p align="center">
  <img src="https://img.shields.io/badge/TryHackMe-Advent%20of%20Cyber%202026-red?style=for-the-badge&logo=tryhackme" alt="TryHackMe Advent of Cyber 2026" />
  <img src="https://img.shields.io/badge/Day-24-blue?style=for-the-badge" alt="Day 24" />
  <img src="https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge" alt="Completed" />
</p>

**Platform:** TryHackMe  
**Event:** Advent of Cyber 2026  
**Day:** 24 — December 24, 2026  
**Room:** [Merry Christmas, Ya Filthy Animal](https://tryhackme.com/room/finalstand-aoc2026-3bt1fjyqaz)  
**Task:** The Final Stand — The Final Showdown  
**Official video:** [Advent of Cyber 2026 — Day 24](https://www.youtube.com/watch?v=dJupi9AoQ3Q)  
**Completion:** ✅ 100% — all four escape routes locked

---

## 1. Introduction

Day 24 is the final Advent of Cyber 2026 challenge. McSkidy and Echo have cornered Techo, but he still has four escape routes. The final showdown is a game-based revision challenge: each route is a level, and each level revisits one week of Advent of Cyber.

| Level | Escape route | Revision |
|---|---|---|
| 1 | The Phishing Pier | Week 1 |
| 2 | The Web Portal Tunnel | Week 2 |
| 3 | The SOC Blind Spot | Week 3 |
| 4 | The Cloud Uplink | Week 4 |

The questions are randomized. This write-up records the prompts captured during my run, not a guaranteed fixed question order.

## 2. Gameplay

- Aim with the mouse and use the dotted trajectory to line up a shot.
- Click **Fire** to launch a ball and clear pegs.
- Every second shot is a free revision question and does not consume a ball.
- Question boards display answer pegs A, B, and C.
- Hitting the correct answer destroys that peg and nearby pegs.
- Incorrect answers reveal the correct answer.
- Bonus questions can award an additional ball.

---

## 3. Level 1 — The Phishing Pier

**Revision:** Week 1

### Question 1 — Lookalike domain

**Question:** An email comes from `@wareviIle.thm` (capital I instead of lowercase l). What is this?

- A. A generic greeting
- B. A masked link
- C. A lookalike domain

**Correct answer: C — A lookalike domain**

A lookalike domain imitates a legitimate domain using visually similar characters. Here, an uppercase `I` is used where a lowercase `l` is expected. Inspect the complete sender address and domain instead of trusting the display name alone.

### Question 2 — Multi-stage prompting

**Question:** Why is multi-stage prompting (asking step-by-step questions) better than jumping straight to the final question?

- A. It stops the model using tokens
- B. It helps you understand the topic and spot hallucinations
- C. It makes the model run faster

**Correct answer: B — It helps you understand the topic and spot hallucinations.**

Breaking a complex task into smaller steps makes intermediate results easier to inspect and verify. It can expose incorrect assumptions, although step-by-step prompting does not guarantee correctness.

---

## 4. Level 2 — The Web Portal Tunnel

**Revision:** Week 2

### Question 3 — Finding hidden pages

**Question:** Which tool is used in the room to find hidden pages on the Wareville Gazette?

- A. exiftool
- B. Wireshark
- C. Gobuster

**Correct answer: C — Gobuster**

Gobuster performs directory and file enumeration using a wordlist.

```bash
gobuster dir -u http://TARGET -w /usr/share/wordlists/dirb/common.txt
```

- `-u`: target URL
- `-w`: wordlist
- `-o`: output file

### Question 4 — Parameterized queries

**Question:** Which defence treats user input as data rather than executable SQL code?

- A. Parameterised queries (prepared statements)
- B. Longer passwords
- C. Hiding the login page

**Correct answer: A — Parameterised queries (prepared statements)**

Parameterized queries separate SQL structure from supplied values.

```python
cursor.execute(
    "SELECT * FROM users WHERE username = %s",
    (username,)
)
```

User input is bound as data instead of being interpreted as part of the SQL statement. This is a core SQL injection defence.

### Question 5 — SQL injection

**Question:** What vulnerability lets an attacker manipulate a database query through user input?

- A. IDOR
- B. Cross-site scripting
- C. SQL injection

**Correct answer: C — SQL Injection**

SQL injection occurs when untrusted input changes the intended structure of a SQL statement. Depending on the vulnerable query and database permissions, it can expose or modify data or bypass intended access controls.

### Question 6 — Why `1=1` matters

**Question:** In the payload `' OR 1=1 --`, why does `1=1` matter?

- A. It deletes the password
- B. It is always true, so the condition matches every row
- C. It selects the first user only

**Correct answer: B — It is always true, so the condition matches every row.**

- `OR` adds an alternative condition.
- `1=1` evaluates to TRUE.
- `--` begins a comment in many SQL dialects and may cause the rest of a vulnerable query to be ignored.

The actual impact depends on how the application constructs the query and the database dialect.

### Question 7 — Gobuster wordlist

**Question:** In Gobuster, what does the `-w` flag point to?

- A. The target website
- B. The output file
- C. The wordlist of names to try

**Correct answer: C — The wordlist of names to try.**

The `-w` option specifies the candidate directory or file names Gobuster tests.

### Question 8 — IDOR

**Question:** What does IDOR stand for?

- A. Internal Data Override Request
- B. Insecure Direct Object Reference
- C. Invalid Domain Object Routing

**Correct answer: B — Insecure Direct Object Reference**

IDOR is an access-control vulnerability in which an application exposes an object reference, such as an account or document ID, without properly checking whether the current user is authorised to access that object. The server must verify authorisation for every requested object.

### Question 9 — HTTP method

**Question:** Which HTTP method is used when you submit a form or log in?

- A. POST
- B. DELETE
- C. GET

**Correct answer: A — POST**

POST commonly submits form data or sends information to a server. GET generally retrieves a resource, while DELETE requests removal of a resource. POST is not automatically secure: use HTTPS and implement appropriate validation, session handling, and CSRF protections.

---

## 5. Level 3 — The SOC Blind Spot

**Revision:** Week 3

### Question 10 — EXIF metadata

**Question:** Hidden photo metadata like date, device and GPS location is stored in which standard?

- A. HTML
- B. EXIF
- C. SMTP

**Correct answer: B — EXIF**

EXIF (Exchangeable Image File Format) metadata can include capture date/time, camera model, camera settings, and GPS coordinates.

```bash
exiftool photo.jpg
```

Metadata can support an investigation, but should be verified against other evidence rather than assumed authentic.

### Question 11 — Malware

**Question:** What is "malware" short for?

- A. Malicious software
- B. Managed firmware
- C. Mail hardware

**Correct answer: A — Malicious software**

Malware is software designed to perform harmful or unauthorised actions. Common categories include viruses, worms, Trojans, ransomware, spyware, and rootkits.

### Question 12 — SIEM

**Question:** What does SIEM stand for?

- A. Security Information and Event Management
- B. System Integrity and Encryption Monitor
- C. Secure Internet Email Manager

**Correct answer: A — Security Information and Event Management**

SIEM platforms collect and correlate security events from different systems. SOC analysts use them to investigate alerts, identify suspicious patterns, build timelines, and support incident response. Examples include Splunk, Microsoft Sentinel, IBM QRadar, and Elastic Security.

### Question 13 — Linux SSH authentication logs

**Question:** On many Linux systems, where are SSH authentication events logged?

- A. `/var/log/auth.log`
- B. `/home/user/.bashrc`
- C. `/etc/passwd`

**Correct answer revealed by the game: A — `/var/log/auth.log`**

Debian and Ubuntu systems commonly record authentication events in `/var/log/auth.log`.

```bash
sudo grep -i sshd /var/log/auth.log
```

This can help identify failed logins, successful authentication, invalid usernames, and SSH activity. On many Red Hat-based systems, check `/var/log/secure` instead.

**Run note:** The game displayed its “Missed all the answers” feedback for this question and revealed option A.

### Question 14 — Wireshark Follow Stream

**Question:** Which Wireshark feature reassembles a whole request/response conversation into readable text?

- A. Statistics
- B. Packet bytes
- C. Follow Stream

**Correct answer: C — Follow Stream**

Follow Stream reconstructs exchanged data so an analyst can inspect a conversation in sequence. Depending on the selected packet and protocol, Wireshark offers Follow TCP Stream and Follow UDP Stream.

---

## 6. Level 4 — The Cloud Uplink

**Revision:** Week 4

### Question 15 — Safe impact demonstration

**Question:** To prove impact safely, which action is best?

- A. Briefly pause the simulated heartbeat, then restore it
- B. Delete the controller's configuration
- C. Test the live production grid

**Correct answer: A — Briefly pause the simulated heartbeat, then restore it.**

A controlled simulation demonstrates impact without unnecessarily disrupting production systems. Document the effect, restore the simulated service, and verify normal operation.

### Question 16 — Nmap all-port scan

**Question:** Which Nmap flag scans all 65535 TCP ports?

- A. `-p-`
- B. `-sV`
- C. `-sU`

**Correct answer: A — `-p-`**

```bash
nmap -p- TARGET_IP
```

- `-p-`: TCP ports 1–65535
- `-sV`: service/version detection
- `-sU`: UDP scan

### Question 17 — AWS S3

**Question:** Which AWS service stores files as objects inside buckets?

- A. Lambda
- B. IAM
- C. S3

**Correct answer: C — Amazon S3**

Amazon Simple Storage Service (S3) is object storage. Data is stored as objects inside buckets and commonly used for backups, application files, logs, archives, and data lakes.

### Question 18 — Indirect prompt injection

**Question:** Why is indirect prompt injection especially dangerous?

- A. It only works when the attacker is logged in
- B. It needs admin access to the LLM
- C. An innocent user can trigger it without the attacker being present

**Correct answer: C — An innocent user can trigger it without the attacker being present.**

Indirect prompt injection places malicious instructions in external content such as webpages, emails, or documents. An AI system may process that content during an ordinary user request and encounter the attacker's instructions. Treat external content as untrusted data and authorise sensitive tool actions independently of model-generated instructions.

### Question 19 — AWS IAM roles

**Question:** How is an IAM role different from a user?

- A. It has a stronger password
- B. It has no login of its own — something it trusts has to assume it temporarily
- C. It can only be used by AWS staff

**Correct answer: B — It has no login of its own; a trusted entity assumes it temporarily.**

An IAM user is a long-term identity that can have persistent credentials. An IAM role is an identity with permissions that a trusted entity can assume to obtain temporary credentials, commonly through AWS STS. For example, an EC2 instance can use an attached role to access an authorised S3 bucket without storing long-term access keys.

### Question 20 — Linux root account

**Question:** What is the all-powerful Linux account with user ID 0?

- A. sudo
- B. root
- C. admin

**Correct answer: B — root**

The Linux root account is the superuser identity and has UID 0.

```bash
id root
```

- `root`: superuser account
- `sudo`: command used to run permitted commands with elevated privileges
- `admin`: not automatically a special Linux UID

### Question 21 — Nmap default TCP ports

**Question:** By default, how many TCP ports does Nmap scan?

**Correct answer shown by the game: The 1,000 most common TCP ports.**

A standard Nmap scan checks the 1,000 most common TCP ports by default. Use an explicit selection such as `-p-` when the authorised assessment scope requires all TCP ports.

---

## 7. Technical concepts revised

| Area | Concepts |
|---|---|
| Email security | Phishing, sender inspection, lookalike domains |
| AI security | Multi-stage prompting, hallucinations, indirect prompt injection |
| Web enumeration | Gobuster, directory brute-forcing, wordlists |
| Web application security | SQL injection, parameterized queries, IDOR |
| HTTP | GET and POST |
| Digital forensics | EXIF metadata and evidence validation |
| Malware awareness | Malware terminology and common categories |
| SOC operations | SIEM, event correlation, log investigation |
| Linux | Authentication logs, root UID, elevated privileges |
| Network forensics | Wireshark Follow Stream |
| Network scanning | Nmap default scan and all-port scanning |
| Cloud security | AWS S3, IAM users, IAM roles, temporary credentials |
| Safe testing | Controlled impact demonstration and restoration |

## 8. SOC Analyst and Blue Team takeaways

- **Phishing:** Inspect complete sender domains and look for character substitutions.
- **Web attacks:** Investigate enumeration activity, suspicious parameters, SQL errors, and access to objects owned by other users.
- **Secure development:** Use parameterized queries and enforce server-side authorisation checks.
- **Digital forensics:** Preserve original evidence and validate metadata with other sources.
- **SIEM:** Correlate authentication, endpoint, network, and cloud events to build an incident timeline.
- **Linux investigations:** Review authentication logs for repeated failures, unusual successful logins, and suspicious SSH activity.
- **Network analysis:** Reconstruct relevant conversations and inspect suspicious traffic in Wireshark.
- **Cloud security:** Monitor IAM role assumptions, S3 access, and unexpected service activity.
- **AI security:** Treat retrieved content as untrusted and enforce tool permissions outside the LLM.
- **Safe validation:** Demonstrate impact in an authorised simulation and restore the test environment.

---

## 9. Final completion results

The TryHackMe completion screen showed:

| Metric | Result |
|---|---:|
| Final score | **4,080** |
| Questions right | **23 / 28** |
| Escape routes locked | **4 / 4** |
| Balls remaining | **3** |
| Level 1 — The Phishing Pier | ✅ Complete |
| Level 2 — The Web Portal Tunnel | ✅ Complete |
| Level 3 — The SOC Blind Spot | ✅ Complete |
| Level 4 — The Cloud Uplink | ✅ Complete |
| Advent of Cyber 2026 | ✅ Completed |

All four escape routes were locked, and the final showdown ended with Techo captured.

### Final completion flag

```text
THM{A0C_2026_C0mpl3t3}
```

**Documentation note:** TryHackMe reported 23 correct answers out of 28. This page records the question prompts captured during my run. Because the questions are randomized and not every prompt was saved, this is not an exhaustive answer key for all 28 questions.

## 10. Final reflection

Day 24 brought the four weeks of Advent of Cyber together through a mixed cybersecurity revision challenge. Completing the final level reinforced how reconnaissance, web security, digital forensics, security monitoring, Linux, networking, AI security, and cloud identity contribute to practical security work.

**My final Day 24 result:** 4,080 points · 23/28 questions right · 4/4 escape routes locked.

**Overall achievement:** 24 daily challenges completed and all four weeks of Advent of Cyber 2026 finished.

Thank you to TryHackMe for the hands-on learning experience.

**24 days. Four weeks. Four escape routes. One final victory.**

Merry Christmas! 🎄

## References

- [OWASP — Top 10 Web Application Security Risks](https://owasp.org/www-project-top-ten/)

## Related review write-ups

- [Day 02 — Password Security and Credential Attacks](../day-02/)
- [Day 08 — Hidden Directory Enumeration with Gobuster](../day-08/)
- [Day 10 — SQL Injection and Authentication Bypass](../day-10/)
- [Day 15 — Wireshark PCAP and Network Forensics](../day-15/)
- [Day 16 — SSH Brute-Force Detection in Linux Logs](../day-16/)
- [Day 21 — Linux Privilege Escalation with CVE-2025-32463](../day-21/)
- [Day 23 — AWS IAM Role Escalation and Cloud Security](../day-23/)

---

## Disclaimer

This write-up documents an educational TryHackMe challenge. The final showdown was completed in the platform's intended game environment. All security techniques discussed here are for cybersecurity education, defensive understanding, and authorised testing only.

<p align="center">
  <b>Keep learning. Keep investigating. Keep securing. 🔐</b>
</p>

<p align="center">
  #TryHackMe #AdventOfCyber2026 #CyberSecurity #EthicalHacking #SOC #BlueTeam #DigitalForensics #Wireshark #Nmap #AWS #CloudSecurity #PromptInjection #LearningJourney
</p>

---

## Related write-ups

[Day 23 write-up](../day-23/index.md) · [Advent of Cyber homepage](../index.md)

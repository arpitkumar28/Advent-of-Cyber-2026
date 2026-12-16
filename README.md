# 🎄 TryHackMe Advent of Cyber 2026

![Advent of Cyber 2026](https://img.shields.io/badge/TryHackMe-Advent%20of%20Cyber%202026-red?style=for-the-badge&logo=tryhackme)
![Progress](https://img.shields.io/badge/Progress-14%2F24-brightgreen?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-In%20Progress-blue?style=for-the-badge)

> My 24-day cybersecurity learning journey through TryHackMe Advent of Cyber 2026. Exploring practical security concepts, investigating vulnerabilities, solving hands-on challenges, and documenting every day's learning.

**[TryHackMe Profile](https://tryhackme.com/p/ArpitKumar28)** • **[GitHub Profile](https://github.com/arpitkumar28)** • **[LinkedIn](https://www.linkedin.com/in/arpitkumar0211/)**

---

## 📊 Journey Dashboard

| Metric | Current Progress |
|---|---:|
| Total Challenges | 24 |
| Completed Challenges | **14** |
| Remaining Challenges | **10** |
| Overall Completion | **58.3%** |
| Current Milestone | Day 14 completed; Day 15 in progress |

**Overall progress**

`██████████████░░░░░░░░░░` **14 / 24 — 58.3%**

**One challenge at a time. Building practical cybersecurity skills every day.**

---

## 📅 Challenge Tracker — Updated Day 15

Add this row immediately after Day 14 in your existing challenge tracker:

| Day | Challenge | Main Topics | Status | Write-up |
|---|---|---|---|---|
| 15 | Who Turned Out the Lights? | Wireshark, PCAP, HTTP, Network Traffic Analysis | 🔄 In Progress | [Read](./day-15/) |

Days 16–24 remain pending.

---

## 🌐 Day 15 — Who Turned Out the Lights?

**Focus:** Network Traffic Analysis and Wireshark-Based Investigation

**Platform:** TryHackMe  
**Event:** Advent of Cyber 2026  
**Category:** Network Security · SOC · Blue Team

**Status:** 🔄 In Progress

### Topics covered

- Wireshark packet-capture analysis.
- PCAP and PCAPNG file inspection.
- HTTP display filters.
- Packet-list analysis.
- Following HTTP streams.
- HTTP request and response analysis.
- Basic Authentication.
- Base64 decoding.
- Suspicious User-Agent identification.
- Network threat hunting.
- Extracting evidence from packet captures.

### Practical investigation

Investigated the simulated Wareville blackout using two packet captures:

- `training.pcapng`
- `blackout.pcapng`

The training capture introduced HTTP filtering, packet inspection, Follow HTTP Stream, and Basic Authentication.

The investigation capture was used to identify suspicious GET Bandits traffic, inspect authentication headers, and follow the HTTP check-in communication.

### Task 3 — Verified findings

| Question | Answer |
|---|---|
| HTTP display filter | `http` |
| Destination column | `Destination` |
| Training page title | `welcome` |
| Accepted login credentials | `townhall:gingerbread` |

### Task 4 — Investigation findings

| Question | Finding |
|---|---|
| Attacker User-Agent | `GET-Bandits/1.0` |
| Power-grid endpoint | `/admin/blackout` |
| Power-grid credentials | `gridops:black0ut` |
| Final check-in flag | `THM{gr1d_g03s_d4rk_1n_w4r3v1ll3}` |

### Key technical observations

**1. Attacker identification**

The User-Agent `GET-Bandits/1.0` provides a distinctive indicator for identifying the attacker's requests.

**2. Suspicious HTTP request**

The investigation identified an unsuccessful request to `/admin`, followed by an authenticated POST request to:

```http
POST /admin/blackout HTTP/1.1
```

**3. Authentication investigation**

The Authorization header contained Base64-encoded credentials:

```text
gridops:black0ut
```

Base64 is encoding, not encryption. Credentials sent through unencrypted HTTP can be exposed through packet capture.

**4. Network investigation**

Following HTTP streams helped reconstruct the simulated attack activity and inspect the final check-in response.

### SOC Analyst L1 skills practised

- Network traffic analysis.
- Wireshark and PCAP investigation.
- HTTP request and response inspection.
- Authentication investigation.
- Suspicious User-Agent identification.
- Network evidence collection.
- Threat hunting fundamentals.
- Security incident investigation.

📖 **[Read Complete Day 15 Technical Write-up](./day-15/)**

---

## 🧠 Skills & Technical Knowledge — Additions

Add these rows to your existing skills table:

| Security Domain | Skills and Concepts |
|---|---|
| Network Traffic Analysis | Wireshark, PCAP/PCAPNG inspection, HTTP filters, Follow HTTP Stream |
| Network Authentication | HTTP Basic Authentication, Authorization headers, Base64 decoding |
| HTTP Investigation | User-Agent inspection, request/response analysis, endpoint investigation |
| Network Forensics | Packet inspection, communication reconstruction, evidence collection |
| Blue Team | Network threat hunting, suspicious traffic identification, incident investigation |

---

## 🛠️ Tools & Technologies — Additions

Add these entries to your existing tools table:

| Tool / Technology | Application |
|---|---|
| Wireshark | Packet capture inspection and HTTP traffic analysis |
| PCAP / PCAPNG | Saved network traffic evidence |
| HTTP Display Filters | Filtering relevant web traffic |
| Follow HTTP Stream | Reconstructing HTTP conversations |
| Base64 | Understanding encoding and authentication headers |
| HTTP Basic Authentication | Investigating authentication requests |
| Network Forensics | Analysing captured network communications |

---

## 🎯 Learning Goals — Updated

Keep Days 1–14 checked and add:

- [ ] Complete Day 15 — Who Turned Out the Lights?
- [ ] Complete Day 16–24

---

## 📁 Repository Structure — Updated

Your repository structure should now include:

```text
Advent-of-Cyber-2026/
│
├── README.md
├── sitemap.xml
├── robots.txt
│
├── day-01/
├── day-02/
├── day-03/
├── day-04/
├── day-05/
├── day-06/
├── day-07/
├── day-08/
├── day-09/
├── day-10/
├── day-11/
├── day-12/
├── day-13/
├── day-14/
│
├── day-15/
│   └── index.md
│
└── day-16/ to day-24/
```

---

## 🔄 Daily Documentation Workflow

For every new Advent of Cyber challenge:

1. Complete the TryHackMe room.
2. Verify all accepted answers and challenge flags.
3. Create a detailed write-up in `day-XX/index.md`.
4. Update the challenge tracker.
5. Add relevant topics, skills and technical findings.
6. Update the progress badge and dashboard.
7. Update the live website and sitemap.
8. Update your personal portfolio.
9. Publish the learning experience on LinkedIn.

This keeps the repository, live website, portfolio and professional learning updates consistent.

---

<p align="center">
  <strong>14 Days Completed. Day 15 In Progress. 9 More Challenges Upcoming.</strong>
  <br>
  Learning cybersecurity one challenge at a time. 🚀
</p>

#TryHackMe #AdventOfCyber2026 #CyberSecurity #InfoSec #Wireshark #NetworkSecurity #SOC #BlueTeam #LearningJourney

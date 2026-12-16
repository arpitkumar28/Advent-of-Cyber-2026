# 🎄 TryHackMe Advent of Cyber 2026

![Advent of Cyber 2026](https://img.shields.io/badge/TryHackMe-Advent%20of%20Cyber%202026-red?style=for-the-badge&logo=tryhackme)
![Progress](https://img.shields.io/badge/Progress-15%2F24-brightgreen?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-In%20Progress-blue?style=for-the-badge)

> My 24-day cybersecurity learning journey through TryHackMe Advent of Cyber 2026. Exploring practical security concepts, investigating vulnerabilities, solving hands-on challenges, and documenting every day's learning.

**[TryHackMe Profile](https://tryhackme.com/p/ArpitKumar28)** • **[GitHub Profile](https://github.com/arpitkumar28)** • **[LinkedIn](https://www.linkedin.com/in/arpitkumar0211/)**

---

## 📊 Journey Dashboard

| Metric | Current Progress |
|---|---:|
| Total Challenges | 24 |
| Completed Challenges | **15** |
| Remaining Challenges | **9** |
| Overall Completion | **62.5%** |
| Latest Completed Challenge | Day 15 — Who Turned Out the Lights? |

**Overall progress**

`███████████████░░░░░░░░░` **15 / 24 — 62.5%**

**One challenge at a time. Building practical cybersecurity skills every day.**

---

## 📅 Complete Challenge Tracker

All 24 Advent of Cyber challenges are tracked below. Completed challenges link to their individual technical write-ups.

| Day | Challenge | Main Topics | Status | Write-up |
|---|---|---|---|---|
| 01 | Who's Home? | Windows Security, User Enumeration, Event Logs | ✅ Completed | [Read](./day-01/) |
| 02 | Key Under the Mat | Password Security, Credential Stuffing, MFA | ✅ Completed | [Read](./day-02/) |
| 03 | Gone Phishing | Phishing, Social Engineering, Email Security | ✅ Completed | [Read](./day-03/) |
| 04 | /home Alone | Linux CLI, Filesystem, System Services, Bash | ✅ Completed | [Read](./day-04/) |
| 05 | Open House | OSINT, Website Enumeration, PDF Metadata | ✅ Completed | [Read](./day-05/) |
| 06 | hLLM Alone | LLMs, Next-Token Prediction, AI Security | ✅ Completed | [Read](./day-06/) |
| 07 | Home (Page) Alone | HTML, CSS, JavaScript, DNS, HTTP | ✅ Completed | [Read](./day-07/) |
| 08 | Behind Every Door | Gobuster, Directory Brute-Forcing, Web Enumeration | ✅ Completed | [Read](./day-08/) |
| 09 | Next Door Neighbour | IDOR, Broken Access Control, Account Enumeration | ✅ Completed | [Read](./day-09/) |
| 10 | Let Myself In | SQL Injection, Authentication Bypass, Prepared Statements | ✅ Completed | [Read](./day-10/) |
| 11 | Say the Magic Words | Prompt Injection, LLM Security, AI Security | ✅ Completed | [Read](./day-11/) |
| 12 | Last Cookie Standing | Race Conditions, Concurrent Requests, Backend Security | ✅ Completed | [Read](./day-12/) |
| 13 | Neighbourhood Watch | SOC Fundamentals, SIEM, Log Analysis, Alert Triage | ✅ Completed | [Read](./day-13/) |
| 14 | The Pickpocket | Malware Awareness, Info Stealers, Password Security, MFA | ✅ Completed | [Read](./day-14/) |
| 15 | Who Turned Out the Lights? | Wireshark, PCAP Analysis, HTTP, Network Traffic Analysis | ✅ Completed | [Read](./day-15/) |
| 16 | Upcoming Challenge | To be updated | ⏳ Pending | — |
| 17 | Upcoming Challenge | To be updated | ⏳ Pending | — |
| 18 | Upcoming Challenge | To be updated | ⏳ Pending | — |
| 19 | Upcoming Challenge | To be updated | ⏳ Pending | — |
| 20 | Upcoming Challenge | To be updated | ⏳ Pending | — |
| 21 | Upcoming Challenge | To be updated | ⏳ Pending | — |
| 22 | Upcoming Challenge | To be updated | ⏳ Pending | — |
| 23 | Upcoming Challenge | To be updated | ⏳ Pending | — |
| 24 | Upcoming Challenge | To be updated | ⏳ Pending | — |

**Legend:** ✅ Completed · 🔄 In Progress · ⏳ Pending

---

## 🏔️ Cypher Creek Side Quests

Cypher Creek SideQuests are tracked separately from the regular 24-day Advent of Cyber challenge. Completing a SideQuest does **not** change the daily Advent of Cyber progress shown in the dashboard above.

### SideQuest Tracker

| Challenge | Focus | Category | Difficulty | Points | Status | Write-up |
|---|---|---|---|---:|---|---|
| SQ1: The Unwinnable Game | Client-side score validation, command injection, Linux enumeration, predictable credentials and privilege escalation | Boot 2 Root | Easy | 30 | ✅ Completed — 100% | [Read SQ1 Write-up](./side-quests/sq1-the-unwinnable-game/index.md) |
| SQ2: Box Office | MP4 container inspection, hidden ELF-header recovery, executable reconstruction and terminal puzzle | File Forensics | Medium | 30 | ✅ Completed — 100% | [Read SQ2 Write-up](./side-quests/sq2-box-office/index.md) |

### 🎮 SQ1 — The Unwinnable Game

**Objective:** Take back the town's files, gain access to the machine behind the ransom portal, and identify who operates the relay.

**Investigation summary:**

- Examined the browser-based game and its client-side score-validation flow.
- Investigated the file-recovery feature and the path from web input to operating-system command execution.
- Enumerated the relay user's environment and inspected application files and notes.
- Analysed the deterministic credential-generation logic used for the operator account.
- Investigated the privileged maintenance workflow and the trust boundary around scripts it processes.

**Completion:** All five flags accepted; room completed at 100%.

**Accepted flags:** <details><summary>Reveal SQ1 flags</summary>

| Objective | Accepted flag |
|---|---|
| Claim the prize | `THM{never_trust_a_client_side_scoreboard}` |
| First foothold | `THM{the_stream_gives_up_its_files}` |
| Relay's notes | `THM{the_key_was_hiding_in_the_comments}` |
| Same recipe | `THM{same_recipe_every_time}` |
| Who runs the relay | `THM{the_yeti_trusted_too_soon}` |

</details>

**Room:** [TryHackMe — SQ1: The Unwinnable Game](https://tryhackme.com/room/sq1-the-unwinnable-game-se4d)

📖 [Read the full SQ1 technical write-up](./side-quests/sq1-the-unwinnable-game/index.md)

**Status:** ✅ Completed — 100%

---

### 🎟️ SQ2 — Box Office

**Objective:** Recover the code hidden inside the Bandit Yeti's video message.

**Investigation summary:**

- Inspected the supplied MP4 file and its container structure.
- Located the trailing `free` box containing a hidden message and hexadecimal data.
- Identified the ELF magic bytes (`7f 45 4c 46`) in the embedded data.
- Recovered the 64-byte ELF header and restored it at the beginning of the original file while preserving the remaining data.
- Validated the recovered executable using `file` and `readelf`.
- Ran the recovered x86-64 Linux executable in a compatible lab environment and solved its Sokoban-style puzzle.

**Accepted answer:** <details><summary>Reveal SQ2 code</summary>

```text
BCA-BGHCD
```

</details>

**Room:** [TryHackMe — SQ2: Box Office](https://tryhackme.com/room/sq2-box-office-4npjbgdt)

📖 [Read the full SQ2 technical write-up](./side-quests/sq2-box-office/index.md)

**Status:** ✅ Completed — 100%

---

# 📚 Daily Write-ups & Learning Notes

Each completed room is documented with its objectives, investigation process, commands, technical explanations, security lessons, and key takeaways.

### 🎄 Day 01 — Who's Home?

**Focus:** Windows Security and User Account Investigation

Topics:

- Windows user enumeration.
- Local Users and Groups.
- Administrator group membership.
- Windows Event Viewer.
- Windows security event IDs.
- Investigating suspicious user accounts.

📖 [Read Day 01 Write-up](./day-01/)

**Status:** ✅ Completed — 100%

---

### 🔑 Day 02 — Key Under the Mat

**Focus:** Password Security and Credential Protection

Topics:

- Weak and strong passwords.
- Dictionary attacks.
- Credential stuffing.
- Password security.
- Password managers.
- Multi-factor authentication (MFA).

📖 [Read Day 02 Write-up](./day-02/)

**Status:** ✅ Completed — 100%

---

### 🎣 Day 03 — Gone Phishing

**Focus:** Phishing Detection and Email Security

Topics:

- Social engineering.
- Urgency and psychological pressure.
- Suspicious sender addresses.
- Lookalike domains.
- URL inspection.
- Email header investigation.
- Verification through a second channel.

📖 [Read Day 03 Write-up](./day-03/)

**Status:** ✅ Completed — 100%

---

### 🐧 Day 04 — /home Alone

**Focus:** Linux Command-Line Fundamentals

Topics:

- Linux filesystem navigation.
- User and hostname identification.
- System uptime and distribution information.
- RAM and disk usage.
- Linux services using `systemctl`.
- Apache directories.
- Bash script investigation.

📖 [Read Day 04 Write-up](./day-04/)

**Status:** ✅ Completed — 100%

---

### 🔎 Day 05 — Open House

**Focus:** Open Source Intelligence (OSINT)

Topics:

- Public website investigation.
- `robots.txt` discovery.
- PDF metadata extraction using ExifTool.
- Username investigation.
- Digital footprint analysis.
- Identifying information useful in targeted phishing.

📖 [Read Day 05 Write-up](./day-05/)

**Status:** ✅ Completed — 100%

---

### 🤖 Day 06 — hLLM Alone

**Focus:** Large Language Models and AI-Assisted Security

Topics:

- Large Language Models (LLMs).
- Next-token prediction.
- Transformer architecture.
- AI hallucinations.
- Phishing email analysis using AIDE.
- AI-assisted security research.
- Critical infrastructure security.
- Lighthouse sensor security.

📖 [Read Day 06 Write-up](./day-06/)

**Status:** ✅ Completed — 100%

---

### 🌐 Day 07 — Home (Page) Alone

**Focus:** Web Fundamentals and HTTP Communication

Topics:

- HTML, CSS and JavaScript.
- Webpage structure and styling.
- DNS resolution.
- HTTP and HTTPS.
- GET and POST requests.
- HTTP headers and User-Agent.
- HTTP response status codes.
- Phishing website investigation.

📖 [Read Day 07 Write-up](./day-07/)

**Status:** ✅ Completed — 100%

---

### 🚪 Day 08 — Behind Every Door

**Focus:** Directory Brute-Forcing and Web Enumeration

Topics:

- Hidden website directories and files.
- Directory brute-forcing.
- Gobuster.
- Wordlists and enumeration.
- HTTP status codes.
- Discovering hidden admin panels.
- Exposed `.env` configuration files.
- CMS credential exposure.
- Web application security.

📖 [Read Day 08 Write-up](./day-08/)

**Status:** ✅ Completed — 100%

---

### 🏠 Day 09 — Next Door Neighbour

**Focus:** IDOR and Broken Access Control

Topics:

- Insecure Direct Object References (IDOR).
- Identifying URL parameters.
- Manipulating object identifiers in an authorised lab.
- Subscriber account enumeration.
- Base64 encoding and decoding.
- Authentication vs authorisation.
- Server-side access-control checks.
- Protecting private user data.

📖 [Read Day 09 Write-up](./day-09/)

**Status:** ✅ Completed — 100%

---

### 🔓 Day 10 — Let Myself In

**Focus:** SQL Injection and Authentication Bypass

Topics:

- SQL Injection (SQLi).
- Authentication bypass.
- Vulnerable SQL login queries.
- SQL tautologies such as `1=1`.
- SQL comments using `--`.
- Query manipulation.
- Parameterised queries.
- Prepared statements.
- Secure database interactions.

**Practical investigation:** Examined the Bank of Wareville Admin Portal, studied its Query Preview, and completed the authorised SQL injection login-bypass exercise.

**Challenge flag:**

```text
THM{SN34K3D_P45T_TH3_FR0NT_D00R}
```

📖 [Read Day 10 Write-up](./day-10/)

**Status:** ✅ Completed — 100%

---

### 🧠 Day 11 — Say the Magic Words

**Focus:** Prompt Injection and AI Security

Topics:

- System prompts and context windows.
- Direct prompt injection.
- Indirect prompt injection.
- Chatbot boundary testing.
- AI instruction manipulation.
- Confidential information exposure.
- Input classification.
- Output filtering.
- Protecting sensitive information in AI applications.

**Practical investigation:** Interacted with WarevilleBot, tested its normal behaviour and restrictions, and demonstrated direct prompt injection using an authority-style instruction.

**Challenge flag:**

```text
THM{Pr0mpt_1nj3ct10n_W4r3v1ll3}
```

📖 [Read Day 11 Write-up](./day-11/)

**Status:** ✅ Completed — 100%

---

### 🍪 Day 12 — Last Cookie Standing

**Focus:** Race Conditions and Concurrent Request Handling

Topics:

- Race conditions.
- Concurrent HTTP requests.
- Python `concurrent.futures`.
- HTTP POST requests.
- Backend state validation.
- Atomic operations.
- Database locking.
- Transactions and uniqueness constraints.
- Idempotency controls.

**Practical investigation:** Tested the Wareville Incident Review Portal's token-generation endpoint. After resetting the report, sent ten concurrent requests using Python. All ten returned HTTP 200 and generated different investigation tokens, confirming the race condition.

**Key takeaway:** A report should generate only one investigation token. The backend must enforce this rule even when multiple requests arrive simultaneously.

📖 [Read Day 12 Write-up](./day-12/)

**Status:** ✅ Completed — 100%

---

### 🏘️ Day 13 — Neighbourhood Watch

**Focus:** SOC Fundamentals, SIEM Monitoring and Alert Investigation

Topics:

- Security Operations Centre (SOC) responsibilities.
- Security Information and Event Management (SIEM).
- Host logs and network logs.
- Log collection, normalisation and detection rules.
- Events, logs, alerts and incidents.
- Alert triage and investigation timelines.
- Identifying unapproved network destinations.
- Evidence-based escalation and SOC hand-offs.

**Practical investigation:** Reviewed Wareville Watch records and the SIEM alert for `GRID-TRAIN-01`. The controller contacted an unapproved destination (`10.10.24.19`) repeatedly before its heartbeat stopped. The evidence supported escalation for further investigation, not an unsupported attribution or definitive claim about the cause.

**Challenge flag:**

```text
THM{EV1DENCE_B4_CL41MS}
```

📖 [Read Day 13 Write-up](./day-13/)

**Status:** ✅ Completed — 100%

---

### 🕵️ Day 14 — The Pickpocket

**Focus:** Malware Awareness and Browser Credential Theft

Topics:

- Malware terminology and common malware families.
- Info stealers and spyware.
- Common malware delivery methods, including cracked software and fake downloads.
- Browser-saved password risks and local decryption capability.
- Password managers and locked vaults.
- Multi-factor authentication (MFA).
- Safe software-download habits.

**Practical investigation:** Used the room's safe demonstration tool in the isolated Ubuntu-VNC lab with fictional practice credentials. The script displayed the simulated browser logins and exposed the room flag. When directed at the password-manager vault, it returned no credentials because the vault was protected by a master password not stored with the vault file.

**Challenge flag:**

```text
THM{y0ur_br0ws3r_sp1lls_secr3ts}
```

**Key takeaway:** A password manager, MFA and careful download habits provide complementary layers of protection. A password manager is not a complete defence against every form of malware, but a locked vault helps prevent the simple file-grab demonstrated in the lab.

📖 [Read Day 14 Write-up](./day-14/)

**Status:** ✅ Completed — 100%

---

### 🦺 Day 15 — Who Turned Out the Lights?

**Focus:** Network Traffic Analysis and Wireshark-Based Investigation

**Platform:** TryHackMe  
**Event:** Advent of Cyber 2026  
**Category:** Network Security · SOC · Blue Team  
**Primary Tool:** Wireshark  
**Capture Files:** `training.pcapng`, `blackout.pcapng`

**Scenario:**

Wareville experiences a blackout, and the GET Bandits are suspected of interfering with the town's power grid. McSkidy's SOC has preserved packet captures from before the incident.

The investigation uses Wireshark to inspect network traffic, identify suspicious HTTP requests, reconstruct communication streams, and extract evidence from the captures.

**Topics:**

- Network packets and IP addresses.
- PCAP and PCAPNG file analysis.
- Wireshark interface and packet inspection.
- HTTP display filters.
- Packet source and destination analysis.
- Follow HTTP Stream.
- HTTP request and response inspection.
- HTTP Basic Authentication.
- Authorization headers.
- Base64 encoding and decoding.
- User-Agent analysis.
- Suspicious HTTP endpoint investigation.
- Network threat hunting.
- Network forensics fundamentals.

**Practical investigation:**

The challenge uses two packet captures:

| Capture | Purpose |
|---|---|
| `training.pcapng` | Wireshark basics, HTTP filtering, stream inspection and authentication analysis |
| `blackout.pcapng` | Investigation of the GET Bandits' suspicious network traffic |

**Task 2 — Verified answers:**

| Question | Answer |
|---|---|
| Single envelope of network data | `packet` |
| From and to address information | `IP address` |
| Saved recording of network traffic | `PCAP` |

**Task 3 — Verified answers:**

| Question | Answer |
|---|---|
| HTTP display filter | `http` |
| Destination column | `Destination` |
| Training page title | `welcome` |
| Accepted staff login credentials | `townhall:gingerbread` |

**Task 4 — Investigation findings:**

| Question | Finding |
|---|---|
| Attacker User-Agent | `GET-Bandits/1.0` |
| Power-grid endpoint | `/admin/blackout` |
| Power-grid credentials | `gridops:black0ut` |
| Challenge flag | `THM{gr1d_g03s_d4rk_1n_w4r3v1ll3}` |

**Key technical observations:**

- Used `http` to filter HTTP traffic.
- Used `http.request.uri == "/login"` to isolate login requests.
- Identified a rejected authentication request returning `401 Unauthorized`.
- Inspected the successful request's Authorization header.
- Decoded Base64 credentials and observed the successful `200 OK` response.
- Identified `GET-Bandits/1.0` as the distinctive attacker User-Agent.
- Investigated the `/admin/blackout` endpoint.
- Followed HTTP streams to reconstruct network communication.
- Identified the final challenge flag in the check-in response.

**Security lessons:**

- Base64 is encoding, not encryption.
- Basic Authentication over unencrypted HTTP can expose credentials.
- Suspicious User-Agent values can help identify related network requests.
- HTTP streams help reconstruct communication during an investigation.
- PCAP files provide evidence that can support network incident analysis.

**SOC Analyst L1 relevance:**

Network traffic analysis helps security analysts investigate suspicious connections, inspect communication patterns, identify unusual HTTP requests, and preserve evidence during incident investigations.

This room complements my SOC-focused practical learning in SIEM, log analysis, phishing investigation, and security monitoring.

📖 [Read Day 15 Technical Write-up](./day-15/)

**Status:** ✅ Completed — 100%

---

## 🧠 Skills & Technical Knowledge

| Security Domain | Skills and Concepts |
|---|---|
| Windows Security | User enumeration, account investigation, Event Viewer |
| Authentication | Password security, credential stuffing, MFA |
| Email Security | Phishing detection, URL inspection, sender verification |
| Linux | CLI, filesystem navigation, services, Bash |
| OSINT | Website investigation, metadata extraction, digital footprints |
| Artificial Intelligence | LLMs, next-token prediction, prompt engineering |
| AI Security | Prompt injection, context windows, input classification, output filtering |
| Web Fundamentals | HTML, CSS, JavaScript, DNS, HTTP, HTTPS |
| Web Enumeration | Gobuster, directory brute-forcing, wordlists |
| Web Application Security | IDOR, broken access control, exposed configuration files |
| Database Security | SQL Injection, authentication bypass, parameterised queries |
| Concurrency & Backend Security | Race conditions, concurrent requests, atomic operations, database locking, idempotency |
| SOC Operations | SIEM monitoring, log collection, detection rules, alert triage, evidence-based escalation, analyst hand-offs |
| Malware Awareness | Info stealers, spyware, Trojan delivery, browser credential protection, password managers, MFA |
| Network Traffic Analysis | Wireshark, PCAP/PCAPNG inspection, HTTP display filters, packet analysis |
| Network Authentication | HTTP Basic Authentication, Authorization headers, Base64 decoding |
| Network Forensics | HTTP stream reconstruction, User-Agent analysis, suspicious request investigation |
| File Forensics | MP4 container inspection, file-signature identification, ELF header recovery, binary reconstruction |
| Defensive Security | Threat identification, security analysis, risk assessment |
| Documentation | Technical write-ups, investigation notes, reporting |

---

## 🛠️ Tools & Technologies Explored

| Tool / Technology | Application |
|---|---|
| TryHackMe | Hands-on cybersecurity learning |
| Windows Event Viewer | Windows account and event investigation |
| Linux Terminal | Command-line investigation |
| ExifTool | File metadata analysis |
| Gobuster | Web directory and file enumeration |
| Wordlists | Directory enumeration |
| Browser / Page Source | Webpage and request investigation |
| HTTP | Understanding web communication |
| DNS | Domain resolution |
| SQL | Database query fundamentals |
| CyberChef / Base64 | Encoding and decoding concepts |
| AI Assistants | LLM and phishing investigation exercises |
| WarevilleBot | Prompt injection and AI security lab |
| Python | Concurrent request testing |
| Python (File Forensics) | Parsing MP4 boxes and reconstructing a file header |
| `file` | Identifying file types and executable formats |
| `ffprobe` | Inspecting MP4 container and media-stream metadata |
| `readelf` | Inspecting ELF executable headers and metadata |
| Requests | Sending HTTP requests |
| `concurrent.futures` | Thread-pool execution and concurrent tasks |
| Wareville Watch | Reviewing host/network records and investigation evidence |
| SIEM concepts | Central log collection, detection rules and alert investigation |
| `peek-passwords.sh` (TryHackMe lab) | Safe demonstration using fictional browser-password and vault data |
| Wireshark | Packet capture inspection and network traffic analysis |
| PCAP / PCAPNG | Saved network traffic evidence |
| HTTP Display Filters | Filtering relevant web traffic |
| Follow HTTP Stream | Reconstructing HTTP conversations |
| HTTP Basic Authentication | Investigating authentication requests |
| Network Forensics | Analysing captured network communications |

---

## 🎯 Learning Goals

### Advent of Cyber Challenge Progress

- [x] Complete Day 01
- [x] Complete Day 02
- [x] Complete Day 03
- [x] Complete Day 04
- [x] Complete Day 05
- [x] Complete Day 06
- [x] Complete Day 07
- [x] Complete Day 08
- [x] Complete Day 09
- [x] Complete Day 10
- [x] Complete Day 11
- [x] Complete Day 12
- [x] Complete Day 13
- [x] Complete Day 14
- [x] Complete Day 15
- [ ] Complete Day 16
- [ ] Complete Day 17
- [ ] Complete Day 18
- [ ] Complete Day 19
- [ ] Complete Day 20
- [ ] Complete Day 21
- [ ] Complete Day 22
- [ ] Complete Day 23
- [ ] Complete Day 24

### Cypher Creek SideQuest Progress

- [x] Complete SQ1 — The Unwinnable Game (5/5 flags; 100%).
- [ ] Publish the separate SQ1 technical write-up page.
- [ ] Add original lab screenshots to the SQ1 write-up.
- [x] Complete SQ2 — Box Office (100%).
- [x] Document SQ2 file-forensics methodology.
- [ ] Add original lab screenshots to the SQ2 write-up.
- [ ] Continue with the next available SideQuest.

### SideQuest Documentation Goals

- [x] Complete SQ1 — The Unwinnable Game.
- [ ] Publish one separate technical write-up page for every completed SideQuest.
- [x] Complete SQ2 — Box Office.
- [ ] Add original screenshots and evidence to each SideQuest write-up.

### Portfolio Goals

- [ ] Complete all 24 Advent of Cyber challenges.
- [ ] Publish all 24 detailed GitHub write-ups.
- [ ] Keep the live write-up website updated.
- [ ] Publish cybersecurity learning updates on LinkedIn.
- [ ] Improve practical web application security knowledge.
- [ ] Strengthen AI and application security knowledge.
- [ ] Improve cybersecurity investigation and reporting skills.
- [ ] Develop practical Wireshark and network traffic analysis skills.
- [ ] Connect practical labs with SOC projects.
- [ ] Build a consistent cybersecurity portfolio.

---

## 🌐 Connect & Follow My Journey

| Platform | Profile / Project |
|---|---|
| 💻 GitHub | [github.com/arpitkumar28](https://github.com/arpitkumar28) |
| 🔐 TryHackMe | [ArpitKumar28](https://tryhackme.com/p/ArpitKumar28) |
| 💼 LinkedIn | [Arpit Kumar](https://www.linkedin.com/in/arpitkumar0211/) |
| 🎄 Advent of Cyber | [TryHackMe Advent of Cyber 2026](https://tryhackme.com/adventofcyber26) |
| 🌍 Live Write-ups | [Advent of Cyber Website](https://arpitkumar28.github.io/Advent-of-Cyber-2026/) |

---

## 📁 Repository Structure

```text
Advent-of-Cyber-2026/
│
├── README.md
├── sitemap.xml
├── robots.txt
│
├── day-01/
│   └── index.md
├── day-02/
│   └── index.md
├── day-03/
│   └── index.md
├── day-04/
│   └── index.md
├── day-05/
│   └── index.md
├── day-06/
│   └── index.md
├── day-07/
│   └── index.md
├── day-08/
│   └── index.md
├── day-09/
│   └── index.md
├── day-10/
│   └── index.md
├── day-11/
│   └── index.md
├── day-12/
│   └── index.md
├── day-13/
│   └── index.md
├── day-14/
│   └── index.md
├── day-15/
│   └── index.md
│
├── side-quests/
│   ├── sq1-the-unwinnable-game/
│   │   └── index.md
│   └── sq2-box-office/
│       └── index.md
│
└── day-16/ to day-24/
    └── index.md
```

**Naming convention:** Every daily write-up follows the same folder structure, from `day-01` through `day-24`.

---

## 🔄 Daily Documentation Workflow

For every new Advent of Cyber challenge:

1. Complete the TryHackMe room.
2. Verify all accepted answers and challenge flags.
3. Create a detailed write-up in `day-XX/index.md`.
4. Update the corresponding challenge tracker row.
5. Add the day's topics and key learning points.
6. Update the progress badge, percentage and progress bar.
7. Add the daily write-up section.
8. Update the skills and tools sections where relevant.
9. Mark the corresponding goal as completed.
10. Add the new page to `sitemap.xml`.
11. Publish a LinkedIn post with the learning summary and relevant links.
12. Update the personal portfolio's Cybersecurity Labs section.

This workflow keeps the repository, live website, progress tracker, personal portfolio and professional learning updates consistent throughout all 24 days.

**15 challenges completed. 9 challenges remaining.**

---

## 🧭 SideQuest Documentation Workflow

For each Cypher Creek SideQuest:

1. Complete the SideQuest and confirm the room reaches 100%.
2. Record the room objective, scope, category, difficulty and points.
3. Document the investigation steps and verified findings.
4. Add only commands and outputs that were actually used or verified.
5. Keep challenge codes or flags clearly marked as spoilers.
6. Save the write-up under `side-quests/<sidequest-slug>/`.
7. Add the SideQuest to this separate tracker without changing the 24-day daily progress.
8. Add original screenshots after removing any personal or sensitive information.

---

## ⚠️ Disclaimer

This repository contains personal learning notes, technical explanations, challenge walkthroughs and observations for educational purposes.

All TryHackMe materials, trademarks and intellectual property belong to their respective owners. These notes document my personal learning journey and should be used in accordance with TryHackMe's room rules.

Practical security testing described here is intended for authorised learning environments and systems where permission has been granted.

---

<p align="center">
  <strong>15 Days Completed. 9 More to Go.</strong>
  <br>
  Learning cybersecurity one challenge at a time. 🚀
</p>

#TryHackMe #AdventOfCyber2026 #CyberSecurity #InfoSec #EthicalHacking #SOC #BlueTeam #Wireshark #NetworkSecurity #AISecurity #WebSecurity #LearningJourney

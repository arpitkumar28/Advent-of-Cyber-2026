# 🎄 TryHackMe Advent of Cyber 2026

<p align="center">
  <img src="https://img.shields.io/badge/TryHackMe-Advent%20of%20Cyber%202026-red?style=for-the-badge&logo=tryhackme" alt="TryHackMe Advent of Cyber 2026" />
  <img src="https://img.shields.io/badge/Focus-SOC%20Analyst%20%7C%20Blue%20Team-0A66C2?style=for-the-badge" alt="SOC Analyst and Blue Team" />
  <img src="https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge" alt="Completed" />
</p>

<p align="center">
  <b>A hands-on cybersecurity learning journey through Advent of Cyber 2026 and Cypher Creek SideQuests.</b>
  <br />
  Practical labs • Digital forensics • Network analysis • Windows security • Linux privilege escalation • AI security • Cloud security • Blue Team operations
</p>

<p align="center">
  <a href="https://tryhackme.com/p/ArpitKumar28">TryHackMe</a> ·
  <a href="https://github.com/arpitkumar28">GitHub</a> ·
  <a href="https://www.linkedin.com/in/arpitkumar0211/">LinkedIn</a> ·
  <a href="https://arpitkumar28.github.io/Advent-of-Cyber-2026/">Live Portfolio</a>
</p>

---

## 👨‍💻 About This Repository

Welcome to my TryHackMe Advent of Cyber 2026 documentation repository.

**Looking for a specific room?** Browse the [24 daily TryHackMe walkthroughs](#-section-01--daily-advent-of-cyber-challenges), jump to the [10 Cypher Creek SideQuests](#-section-02--cypher-creek-sidequests), or use the focused guides below. Each write-up includes the investigation approach, key findings and defensive lessons.

I'm documenting my hands-on journey through the daily Advent of Cyber challenges and the additional Cypher Creek SideQuests.

This repository is more than an answer collection. It documents:

- Investigation methodology and enumeration.
- Tools, commands, and techniques used during labs.
- Important findings and accepted flags.
- Vulnerabilities, attack paths, and security concepts.
- Defensive lessons and SOC Analyst use cases.
- Practical skills developed through hands-on exercises.
- Cloud security, identity investigation, AI security, and CI/CD security concepts.
- Enterprise network security, Active Directory and cryptographic investigations.

**Career focus:** SOC Analyst L1 | Blue Team | Security Operations

---

## 🔎 How to Explore This Repository

The write-ups are organised into two learning tracks:

- **Daily Advent of Cyber challenges** cover Windows and Linux security, phishing, OSINT, web exploitation, SIEM operations, malware, network forensics, LLM security, cloud identity and the final revision challenge.
- **Cypher Creek SideQuests** provide longer, multi-stage investigations across application security, reverse engineering, digital forensics, cryptography, cloud trust, automotive security and enterprise network security.

Start with the daily challenge tracker for the main learning path, or browse the SideQuest table for advanced, boot-to-root and enterprise investigations. Each write-up preserves its original flags, commands and first-person methodology while explaining the relevant defensive lessons.

### Recommended starting points

- **Network investigation:** [Day 15 — Wireshark PCAP analysis](./day-15/) demonstrates packet filtering and HTTP stream reconstruction.
- **Container and application security:** [SQ6 — The Matryoshka](./side-quests/sq6-the-matryoshka/) traces SSTI, unsafe YAML, restricted shells and container trust boundaries.
- **Enterprise security:** [SQ10 — The Scaling of Mt. Ransummit](./side-quests/sq10-the-scaling-of-mt-ransummit/) connects network, Linux, LDAP, Active Directory and certificate investigation.
- **AI agent security:** [Day 22 — Booby-Trapped Invite](./day-22/) explains indirect prompt injection through untrusted calendar content and connected tools.
- **Windows and network forensics:** [SQ5 — Silent Night](./side-quests/sq5-silent-night/) connects memory analysis, DLL side-loading, PCAP review and TLS decryption.

---

## 📊 Progress Dashboard

<p align="center">
  <img src="https://img.shields.io/badge/Daily%20Challenges-24%2F24-blue?style=for-the-badge" alt="24 of 24 daily challenges" />
  <img src="https://img.shields.io/badge/Completion-100%25-success?style=for-the-badge" alt="100 percent completion" />
  <img src="https://img.shields.io/badge/SideQuests-10%2F10-brightgreen?style=for-the-badge" alt="10 of 10 SideQuests" />
  <img src="https://img.shields.io/badge/SideQuest%20Points-810-purple?style=for-the-badge" alt="810 SideQuest points" />
</p>

### Overall statistics

| Metric | Progress |
|---|---:|
| Daily challenges completed | 24 / 24 |
| Daily challenges remaining | 0 |
| Daily completion | 100% |
| SideQuests completed | 10 / 10 |
| SideQuest completion | 100% |
| SideQuest points earned | 810 |
| Day 24 final score | 4,080 |
| Day 24 questions correct | 23 / 28 |
| Day 24 escape routes locked | 4 / 4 |

**Daily challenges**

`████████████████████████` **24/24 — 100%**

**SideQuests**

`████████████████████` **10/10 — 100%**

Daily Advent challenges and SideQuests are tracked separately.

**Latest daily challenge:** Day 24 — Merry Christmas, Ya Filthy Animal: The Final Showdown  
**Latest SideQuest:** SQ10 — The Scaling of Mt. Ransummit

---

## 🎯 Section 01 — Daily Advent of Cyber Challenges

The main Advent of Cyber challenge tracker.

| Day | Challenge | Topics | Status | Writeup |
|---:|---|---|---|---|
| 01 | Who's Home? | Windows Security, User Enumeration, Event Logs | ✅ Complete | [Read](./day-01/) |
| 02 | Key Under the Mat | Password Security, Credential Stuffing, MFA | ✅ Complete | [Read](./day-02/) |
| 03 | Gone Phishing | Phishing, Social Engineering, Email Security | ✅ Complete | [Read](./day-03/) |
| 04 | /home Alone | Linux CLI, Filesystem, Bash | ✅ Complete | [Read](./day-04/) |
| 05 | Open House | OSINT, Website Enumeration, PDF Metadata | ✅ Complete | [Read](./day-05/) |
| 06 | hLLM Alone | LLMs, AI Security, Next-Token Prediction | ✅ Complete | [Read](./day-06/) |
| 07 | Home (Page) Alone | HTML, CSS, JavaScript, DNS, HTTP | ✅ Complete | [Read](./day-07/) |
| 08 | Behind Every Door | Gobuster, Directory Brute-Forcing | ✅ Complete | [Read](./day-08/) |
| 09 | Next Door Neighbour | IDOR, Broken Access Control | ✅ Complete | [Read](./day-09/) |
| 10 | Let Myself In | SQL Injection, Authentication Bypass | ✅ Complete | [Read](./day-10/) |
| 11 | Say the Magic Words | Prompt Injection, LLM Security | ✅ Complete | [Read](./day-11/) |
| 12 | Last Cookie Standing | Race Conditions, Backend Security | ✅ Complete | [Read](./day-12/) |
| 13 | Neighbourhood Watch | SOC Fundamentals, SIEM, Log Analysis | ✅ Complete | [Read](./day-13/) |
| 14 | The Pickpocket | Malware Awareness, Info Stealers | ✅ Complete | [Read](./day-14/) |
| 15 | Who Turned Out the Lights? | Wireshark, PCAP Analysis, Network Forensics | ✅ Complete | [Read](./day-15/) |
| 16 | Footprints in the Snow | SSH Brute-Force, Linux Authentication Logs, SOC Investigation | ✅ Complete | [Read](./day-16/) |
| 17 | Unwrap the Evidence | Digital Forensics, EXIF, File Recovery, Binwalk | ✅ Complete | [Read](./day-17/) |
| 18 | Homemade | ClickFix, LOTL, LOLBins, PowerShell, Sysmon, Windows Persistence | ✅ Complete | [Read](./day-18/) |
| 19 | Battle Plan | Authorisation, Scope, Reconnaissance, Attack Paths, Safe Testing, Reporting | ✅ Complete | [Read](./day-19/) |
| 20 | Casing the Joint | Nmap, TCP/UDP Reconnaissance, Service Detection, Port Knocking | ✅ Complete | [Read](./day-20/) |
| 21 | Top of the Stairs | Linux Privilege Escalation, SUID, sudo, CVE-2025-32463 | ✅ Complete | [Read](./day-21/) |
| 22 | Booby-Trapped Invite | AI Security, LLMs, Direct and Indirect Prompt Injection, Agent Security | ✅ Complete | [Read](./day-22/) |
| 23 | IAM Home Alone | AWS IAM, STS AssumeRole, S3, Lambda, Cloud Privilege Escalation | ✅ Complete | [Read](./day-23/) |
| 24 | Merry Christmas, Ya Filthy Animal | Final Showdown, Cybersecurity Revision, Phishing, Web, SOC, Cloud Security | ✅ Complete | [Read](./day-24/) |

**Day 24 final result:** 4,080 points · 23/28 questions correct · 4/4 escape routes locked · 3 balls remaining.

---

## 🏔️ Section 02 — Cypher Creek SideQuests

Ten additional challenges completed, covering advanced enumeration, exploitation, reverse engineering, digital forensics, cryptography, cloud security, identity security, privilege escalation, automotive security and enterprise network security.

| SideQuest | Challenge | Difficulty | Points | Status | Writeup |
|---|---|---|---:|---|---|
| SQ1 | The Unwinnable Game | Easy | 30 | ✅ 100% | [Read](./side-quests/sq1-the-unwinnable-game/) |
| SQ2 | Box Office | Medium | 30 | ✅ 100% | [Read](./side-quests/sq2-box-office/) |
| SQ3 | Doctors Orders | Medium | 60 | ✅ 100% | [Read](./side-quests/sq3-doctors-orders/) |
| SQ4 | Hand-Me-Down | Medium | 60 | ✅ 100% | [Read](./side-quests/sq4-hand-me-down/) |
| SQ5 | Silent Night | Hard | 120 | ✅ 100% | [Read](./side-quests/sq5-silent-night/) |
| SQ6 | The Matryoshka | Hard | 90 | ✅ 100% | [Read](./side-quests/sq6-the-matryoshka/) |
| SQ7 | Peak 404: Summit Not Found | Hard | 90 | ✅ 100% | [Read](./side-quests/sq7-peak-404/) |
| SQ8 | The Stream | Hard | 90 | ✅ 100% | [Detailed Writeup](./side-quests/sq8-the-stream/) |
| SQ9 | Dashing Through the CAN-mas | Insane | 120 | ✅ 100% | [Detailed Writeup](./side-quests/sq9-dashing-through-the-canmas/) |
| SQ10 | The Scaling of Mt. Ransummit | Insane | 120 | ✅ 100% | [Detailed Writeup](./side-quests/sq10-the-scaling-of-mt-ransummit/) |

<p align="center">
  <img src="https://img.shields.io/badge/SideQuests-10%2F10-brightgreen?style=for-the-badge" alt="SideQuests 10 of 10" />
  <img src="https://img.shields.io/badge/Total%20Points-810-purple?style=for-the-badge" alt="810 points" />
  <img src="https://img.shields.io/badge/Completion-100%25-success?style=for-the-badge" alt="100 percent completion" />
</p>

### SideQuest highlights

<details>
<summary><b>SQ1 — The Unwinnable Game</b> | Client-side validation and Linux privilege escalation</summary>

**Objective:** Recover town files, investigate a ransom portal, and identify the relay operator.

**Key findings**

- Client-side score validation.
- File recovery functionality and OS command interaction.
- Application files, comments, and notes revealing useful information.
- Deterministic credential generation.
- Privileged maintenance workflow and trust-boundary weaknesses.

**Skills:** Client-side trust, HMAC, command injection, Linux enumeration, predictable credentials, privilege escalation.

**Accepted flags**

```text
THM{never_trust_a_client_side_scoreboard}
THM{the_stream_gives_up_its_files}
THM{the_key_was_hiding_in_the_comments}
THM{same_recipe_every_time}
THM{the_yeti_trusted_too_soon}
```

[Full writeup](./side-quests/sq1-the-unwinnable-game/)
</details>

<details>
<summary><b>SQ2 — Box Office</b> | MP4 and ELF file forensics</summary>

**Objective:** Recover hidden code from a Bandit Yeti video.

**Key findings**

- Inspected MP4 metadata and recovered a hexadecimal message.
- Identified the ELF magic bytes: `7f 45 4c 46`.
- Reconstructed a 64-byte ELF header.
- Validated the recovered binary using `file` and `readelf`.
- Inspected the x86-64 executable and solved the embedded Sokoban challenge.

**Skills:** MP4 inspection, binary analysis, ELF structure, hexadecimal recovery, file reconstruction, digital forensics.

**Accepted answer:** `BCA-BGHCD`

[Full writeup](./side-quests/sq2-box-office/)
</details>

<details>
<summary><b>SQ3 — Doctors Orders</b> | OSINT, DICOM, and Linux privilege escalation</summary>

**Objective:** Investigate a clinic through OSINT, retrace an attack path into its medical imaging environment, and complete an authorised boot-to-root exercise.

**Key findings**

- Built an attacker profile using OSINT.
- Correlated information across Cypher Creek services.
- Identified a DICOM configuration detail: Called AE Title.
- Investigated DICOM communication services.
- Identified command injection and obtained an Orthanc foothold.
- Investigated Linux services and scheduled backups.
- Identified unsafe tar wildcard handling.

**Skills:** OSINT, DICOM, command injection, Linux service enumeration, cron, tar wildcard injection, privilege escalation.

**Accepted flags**

```text
CCPACS7QK2XM4RT9
THM{th1s_institut1on_run5_sh3lls}
THM{d4shing_thr0ugh_th3_sh3ll}
```

[Full writeup](./side-quests/sq3-doctors-orders/)
</details>

<details>
<summary><b>SQ4 — Hand-Me-Down</b> | Windows reverse engineering and process security</summary>

**Objective:** Investigate the Timberline monitoring agent on the isolated Windows jumpbox `TBL-JUMP-01`.

| Finding | Result |
|---|---|
| Target | `TBL-JUMP-01` |
| Application | Timberline Device Health |
| Initial account | `testuser` |
| Service | `TimberlineDHS` |
| Service privilege | LocalSystem |
| Debug marker | `TDHADEBUG.log` |
| Main weakness | Unsafe inheritance of a privileged process handle |
| Final privilege | SYSTEM |

**Investigation areas**

- Application files and service configuration.
- Crash dump analysis and licence-key recovery.
- LocalSystem service behaviour.
- Debug-mode activation.
- Tray process and handle inspection.
- Unsafe process handle inheritance.

**Accepted flags**

```text
THM{cr4sh_dump5_n3v3r_f0rg3t}
THM{4_d00r_k3pt_0p3n_f0r_y}
```

**SOC relevance:** Unexpected crash dumps, sensitive memory artefacts, debug activation, marker-file creation, child processes from privileged services, and suspicious process-handle activity.

**Defensive lessons:** Restrict dump access, apply strong ACLs, prevent standard users from enabling debug functionality, disable unnecessary handle inheritance, and follow least privilege.

[Full writeup](./side-quests/sq4-hand-me-down/)
</details>

<details>
<summary><b>SQ5 — Silent Night</b> | Windows memory and network forensics</summary>

**Objective:** Investigate a compromised Windows laptop, analyse a suspicious depot utility, and recover protected information.

**Evidence files**

- `memory.mem`
- `capture.pcapng`

**Key findings**

- Identified suspicious process `DepotView.exe` (PID 8844) using Volatility 3.
- Investigated suspicious `VERSION.dll` and DLL side-loading.
- Used Ghidra for reverse engineering.
- Analysed process environment data and an XOR token.
- Investigated network traffic with Wireshark.
- Identified `silent-night.thm` (`192.168.1.141`).
- Analysed TLS/RSA weaknesses and an RC4-protected payload.

**Skills:** Windows memory forensics, Volatility 3, DLL side-loading, Ghidra, XOR, PCAPNG, Wireshark, TLS, RSA, Fermat factorisation, RC4.

**Accepted flag**

```text
THM{Th3_N1ght_H@s_G0n3_S1l3nt_Th1s_TiMe_Ar0unD}
```

**SOC relevance:** Monitor suspicious processes launched from writable directories, unexpected DLL loads, unusual network connections, unknown hosts, weak cryptographic configurations, and encrypted payloads.

**Defensive lessons:** Secure application directories, use safe DLL search settings, monitor module loads, protect environment variables, use modern TLS with forward secrecy, maintain strong keys, and disable RC4.

[Full writeup](./side-quests/sq5-silent-night/)
</details>

<details>
<summary><b>SQ6 — The Matryoshka</b> | SSTI, unsafe YAML, containers, and Redis</summary>

**Room:** TryHackMe — SQ6: The Matryoshka  
**Difficulty:** Hard · **Category:** Boot 2 Root + Nesting · **Points:** 90

**Objective:** Investigate a nested civic telemetry infrastructure and cross multiple trust boundaries, from an exposed portal to internal build services and the host container runtime.

**Tools:** Nmap, curl, FTP, Python `ftplib`, SSH, Redis CLI, Linux utilities, Docker CLI, and AppArmor.

**Attack-chain overview**

```text
External Recon
   |
   v
Operator Portal (Jinja2 SSTI)
   |
   v
Anonymous FTP / Collector
(Path Traversal and File Placement)
   |
   v
Builder (Unsafe YAML Deserialization)
   |
   v
Gate (Restricted rbash and SUID Helper)
   |
   v
Internal Deployment Runner
(Host Filesystem Mounted at /host)
   |
   v
Host Docker Socket
(Container and Protected Vault Investigation)
```

Independent branch: Unauthenticated Redis access and key enumeration.

**Key concepts**

- TCP enumeration and internal service discovery.
- Server-Side Template Injection.
- Anonymous FTP and path traversal.
- Unsafe YAML deserialization.
- Restricted shell escape and SUID.
- Dual-homed networking.
- Deployment runner trust boundaries.
- Docker socket exposure and host filesystem mounts.
- AppArmor and Redis exposure.

**Accepted flags**

```text
THM{the_portal_was_only_the_first_wall}
THM{the_stream_compiles_what_you_feed_it}
THM{a_shell_that_isnt_a_shell}
THM{the_socket_was_the_skeleton_key}
THM{root_in_a_box_is_not_root_on_the_mountain}
THM{nothing_in_this_town_is_where_it_should_be}
```

**SOC detection opportunities**

- Template injection indicators and unexpected child processes.
- FTP uploads, path traversal, and suspicious file placement.
- Unsafe YAML tags and unexpected parser execution.
- SSH service-account activity and restricted-shell escapes.
- Unexpected connections from container subnets.
- Unusual deployment requests and shell execution.
- Docker socket access, container creation, and host mounts.
- Unauthenticated Redis connections and key enumeration.

**Defensive lessons:** Validate uploads, canonicalise file paths, use safe YAML parsing, isolate build workers, protect Docker sockets, restrict host mounts and container capabilities, secure Redis, and monitor container creation and host-file access.

**Completion:** 6/6 flags · 100% · 90 points

[Full writeup](./side-quests/sq6-the-matryoshka/)
</details>

<details>
<summary><b>SQ7 — Peak 404: Summit Not Found</b> | Advanced web, cryptography, memory safety, and privilege escalation</summary>

**Room:** TryHackMe — SQ7: Peak 404  
**Difficulty:** Hard · **Category:** Boot2Root · **Points:** 90

**Objective:** Complete two interconnected RED and BLUE paths, earn permits, clear camps, recover engineering flags, and coordinate at the summit to light the Aurora Beacon.

**Attack-path overview**

| Stage | RED path | BLUE path |
|---|---|---|
| Base Camp | Unicode homoglyphs | MD5 length extension |
| Camp | Blind SQL injection | Integer truncation and heap disclosure |
| High Camp | Signed configuration include and symlink abuse | PID reuse and race condition |
| Summit | Two-key coordination | Two-key coordination |

**Key technical findings**

**RED — Base Camp**

- Inconsistent Unicode handling and visually similar characters.
- Account identity collision.
- Authentication and input-validation weaknesses.

**BLUE — Base Camp**

- Secret-prefix MD5 construction.
- Length-extension attack.
- Signed-message extension without knowledge of the secret.

**RED — Camp**

- Blind SQL injection through route-planning behaviour.
- Database enumeration.
- Station enrolment and administrative workflow weaknesses.

**BLUE — Camp**

- Custom MST1 sensor protocol.
- Integer truncation and input-length validation issues.
- Heap disclosure and recovery of signing material.
- Signed file references.

**RED — High Camp**

- Signed configuration include directives.
- Privileged file operations.
- Symlink handling weaknesses affecting engineer-red files.

**BLUE — High Camp**

- Maintenance service process verification.
- PID reuse and race-condition weakness.
- Exposed signing material in Git history.

**Summit**

- Separate RED and BLUE key-lock services.
- Two-key coordination.
- Use-after-free vulnerability in the release mechanism.
- Memory-management and object-lifetime errors.

**Service map**

| Port | Service |
|---:|---|
| 8080 | Summit Station Web |
| 8443 | Permit Office |
| 9100 | RED Sensor |
| 9101 | RED Admin |
| 9200 | BLUE Route Planner |
| 2201 | High Camp RED SSH |
| 2202 | High Camp BLUE SSH |
| 9400 | RED Key Lock |
| 9401 | BLUE Key Lock |

**Accepted flags**

```text
THM{peak404_base_red_9de94c726419}
THM{peak404_base_blue_c1d196d682ce}
THM{peak404_camp_red_6cdb09b25060}
THM{peak404_camp_blue_3485b9722120}
THM{peak404_red_rope_engineer_cb5df9b32072}
THM{peak404_blue_rope_engineer_e30359c97d46}
THM{peak404_twin_anchor_released_82f673c3aa20}
```

**SOC relevance**

- Detect inconsistent identity normalisation and authentication anomalies.
- Prefer HMAC-SHA256 over vulnerable secret-prefix hash constructions.
- Use parameterised SQL queries.
- Validate lengths and use safe arithmetic.
- Initialise buffers and prevent memory disclosure.
- Use safe file-opening practices and protect privileged file operations.
- Use reliable process authentication rather than PID-only checks.
- Detect race conditions and unsafe object lifetimes.
- Prevent secrets from being committed to repositories.

**Completion:** Room completed · 100% · 7/7 flags.

Suggested screenshots (add only captures from your own completed lab):

- `screenshots/room-completed.png`
- `screenshots/initial-enumeration.png`
- `screenshots/red-base-camp.png`
- `screenshots/blue-base-camp.png`
- `screenshots/camp-red.png`
- `screenshots/camp-blue.png`
- `screenshots/high-camp-red.png`
- `screenshots/high-camp-blue.png`
- `screenshots/summit.png`

[Full writeup](./side-quests/sq7-peak-404/)
</details>

<details>
<summary><b>SQ8 — The Stream</b> | Cloud security, OIDC, Azure and CI/CD security</summary>

**Room:** TryHackMe — SQ8: The Stream  
**Difficulty:** Hard · **Category:** AI & Cloud · **Points:** 90

**Achievement:** Successfully completed all five objectives and captured all five required challenge flags.

**Completion:** 5/5 objectives · 5/5 flags accepted · 100%.

**Learning areas**

- Cloud infrastructure security.
- OpenID Connect (OIDC) and federated identity.
- Microsoft Azure resource and access management.
- Managed identity security.
- CI/CD and deployment pipeline security.
- Identity and permission investigation.
- Cloud infrastructure and threat analysis.

**Skills developed**

| Domain | Skills and concepts |
|---|---|
| Cloud Security | Cloud infrastructure investigation |
| Identity Security | OIDC and federated identity |
| Microsoft Azure | Subscriptions, resources and managed identities |
| DevSecOps | CI/CD and deployment security |
| Access Control | Identity and permission boundaries |
| Security Investigation | Evidence-based cloud investigation |

**Defensive takeaways**

- Apply least-privilege permissions to cloud identities.
- Review federated identity trust configurations.
- Protect CI/CD pipelines and deployment credentials.
- Audit managed identities and resource permissions.
- Monitor cloud identity activity and resource changes.
- Secure infrastructure and deployment configurations.
- Verify trust relationships between connected services.

**Public documentation policy:** The linked page contains the detailed investigation, accepted challenge flags, technical findings and defensive lessons.

[Read the detailed SQ8 technical write-up](./side-quests/sq8-the-stream/)

</details>

<details>
<summary><b>SQ9 — Dashing Through the CAN-mas</b> | PHP security, WAF request parsing and automotive diagnostics</summary>

**Room:** TryHackMe — SQ9: Dashing Through the CAN-mas  
**Difficulty:** Insane · **Category:** Boot2Root · **Points:** 120

**Achievement:** Successfully completed the room and reached 100% completion.

**Completion:** 3/3 required flag questions accepted · 100%.

**Challenge stages**

| Stage | Main security areas |
|---|---|
| PeakBoard | PHP application security, cookie integrity, HMAC and object deserialization risks |
| Creek Fleet Registry | HTTP request parsing, Content-Type handling, reverse proxy and WAF boundaries |
| CAN Diagnostic Gateway | CAN communication, UDS, ISO-TP and ECU diagnostic access |

**Learning areas**

- Web application and PHP security.
- Cryptographic message integrity and key management.
- HTTP request parsing and WAF limitations.
- Linux service and privilege boundaries.
- Database and operational data protection.
- Automotive CAN and ECU communication.
- UDS diagnostic security and network segmentation.

**Skills developed**

- Web application investigation.
- Understanding cookie and message-integrity controls.
- Reviewing reverse-proxy and backend request handling.
- Understanding diagnostic communication between ECUs.
- Recognising the security implications of weak diagnostic access controls.
- Translating technical findings into defensive recommendations.

**Defensive takeaways**

- Avoid unsafe deserialization of untrusted data.
- Protect signing keys and use robust cryptographic authentication.
- Keep WAF and backend request parsing consistent.
- Apply least privilege to application services.
- Segment vehicle networks from general-purpose application systems.
- Restrict ECU diagnostic services and memory access.
- Monitor unexpected diagnostic requests and cross-zone traffic.

**Completion:** Room completed · 100% · 3/3 flags accepted · 120 points.

**Public documentation policy:** The linked page contains the detailed investigation, accepted challenge flags, technical findings and defensive lessons.

[Read the detailed SQ9 technical write-up](./side-quests/sq9-dashing-through-the-canmas/)

</details>

<details>
<summary><b>SQ10 — The Scaling of Mt. Ransummit</b> | Network security, Linux privilege escalation and Active Directory</summary>

**Room:** TryHackMe — SQ10: The Scaling of Mt. Ransummit  
**Difficulty:** Insane · **Category:** Network · **Points:** 120

**Achievement:** Successfully completed the room and reached 100% completion.

**Completion:** All 8 visible checkpoint fields accepted · 100% · 120 points.

**Room completion date:** 25 December 2026

### Challenge architecture

| Stage | Host / system | Security areas |
|---|---|---|
| 1 | stream-web | IIS investigation and application-pool execution context |
| 2 | stream-broker | HTTP API, message queues and provisioning data |
| 3 | creek-gw | SSH access, systemd timer and Linux privilege escalation |
| 4 | creek-fs | SMB, LDAP and resource-based constrained delegation concepts |
| 5 | DC-CREEK | Active Directory backup privileges and directory security |
| 6 | DC-CYPHER | Kerberos, domain trusts and cross-domain identity |
| 7 | SUMMIT-DC | AD CS, certificate templates and PKINIT |
| 8 | summit-wallet | Shamir Secret Sharing and GF(256) |

### Key hands-on findings

- Identified the IIS application-pool execution identity.
- Investigated the CypherDataBus HTTP service.
- Enumerated broker queues using read-only inspection.
- Reached creek-gw through the intended SSH provisioning path.
- Identified a writable maintenance script executed by a root-level systemd timer.
- Confirmed the Creek domain naming context through LDAP RootDSE.
- Investigated SMB/RPC reachability and anonymous-access restrictions.
- Documented the Active Directory and cryptographic attack themes.

### Accepted checkpoints

All eight visible checkpoint answers were accepted by TryHackMe.

| Checkpoint | Status |
|---|---|
| stream-web | ✅ Accepted |
| stream-broker | ✅ Accepted |
| creek-gw | ✅ Accepted |
| creek-fs | ✅ Accepted |
| DC-CREEK | ✅ Accepted |
| DC-CYPHER | ✅ Accepted |
| SUMMIT-DC | ✅ Accepted |
| summit-wallet | ✅ Accepted |

### Skills developed

- IIS and web application investigation.
- HTTP API and message-broker enumeration.
- SSH pivoting and service-account investigation.
- Linux systemd timer privilege escalation.
- LDAP RootDSE and Active Directory reconnaissance.
- Kerberos, RBCD, S4U and domain-trust concepts.
- Active Directory Certificate Services and PKINIT concepts.
- Shamir Secret Sharing and finite-field cryptography.

### SOC relevance

- Monitor unusual IIS child processes and application-pool activity.
- Audit access to provisioning queues and sensitive broker messages.
- Detect unexpected SSH connections from web servers.
- Monitor changes to root-executed scripts and systemd services.
- Audit privileged Active Directory groups and replication permissions.
- Monitor Kerberos ticket anomalies and certificate issuance.
- Correlate domain-controller, endpoint and network telemetry.

### Defensive lessons

- Enforce least privilege on IIS application pools.
- Secure operational message queues.
- Keep root-executed scripts out of service-account write access.
- Audit Active Directory delegation and trust relationships.
- Protect NTDS data and directory replication rights.
- Review AD CS templates and enrollment permissions.
- Protect cryptographic shares and secret material.

**Documentation note:** The detailed writeup distinguishes directly observed lab findings from attack-chain descriptions based on the community technical reference. The room narrative mentions 13 flags, while the visible Task 2 form exposed eight checkpoint fields; this record documents the eight accepted fields.

[Read the complete SQ10 technical writeup](./side-quests/sq10-the-scaling-of-mt-ransummit/)

</details>

---

## 🔍 Section 03 — Featured Investigations: Days 15–24

### Day 15 — Who Turned Out the Lights?

**Focus:** Wireshark · PCAP analysis · HTTP · Network forensics

**Evidence files**

- `training.pcapng`
- `blackout.pcapng`

| Investigation | Finding |
|---|---|
| HTTP traffic filter | `http` |
| Training page title | `welcome` |
| Staff credentials | `townhall:gingerbread` |
| Attacker User-Agent | `GET-Bandits/1.0` |
| Power-grid endpoint | `/admin/blackout` |
| Grid credentials | `gridops:black0ut` |
| Accepted flag | `THM{gr1d_g03s_d4rk_1n_w4r3v1ll3}` |

**What I learned**

- Base64 is encoding, not encryption.
- HTTP Basic Authentication can expose credentials when transmitted over unencrypted HTTP.
- User-Agent values can help correlate suspicious requests.
- HTTP streams can reconstruct client-server communication.
- PCAP files provide valuable evidence during network incident investigations.

[Read the Day 15 writeup](./day-15/)

### Day 16 — Footprints in the Snow

**Focus:** SSH · Linux Authentication Logs · Brute-Force Detection · SOC Investigation

**Evidence source:** `/var/log/auth.log.1`

| Investigation | Finding |
|---|---|
| Attack type | SSH Password Brute-Force |
| Attacker IP | `192.168.130.54` |
| Targeted usernames | `it-admin`, `it-backup`, `it-support` |
| Existing account | `it-support` |
| First successful authentication | `2026-07-28 10:27:29` |
| Room completion | 100% |

**Key concepts practised**

- SSH password and public-key authentication.
- Linux user identification using `id`.
- Authentication-log analysis.
- Identifying failed and successful SSH login attempts.
- Detecting repeated login failures.
- Identifying attacker source IP addresses.
- Recognising invalid and existing usernames.
- Constructing an incident timeline.

**Useful Linux commands**

```bash
id
cat /var/log/auth.log.1
grep "Failed password" /var/log/auth.log.1
grep "Accepted password" /var/log/auth.log.1
grep -E 'Failed password|Accepted password|Invalid user' /var/log/auth.log.1
```

**SOC relevance:** Detect brute-force attempts, investigate authentication patterns, identify compromised accounts, analyse Linux logs, correlate source IP addresses, and build incident timelines.

**Defensive lessons:** Prefer SSH key authentication where appropriate, restrict SSH access, enforce strong unique credentials, apply rate limiting, disable direct root login, and monitor authentication logs centrally.

[Read the Day 16 writeup](./day-16/)

### Day 17 — Unwrap the Evidence

**Focus:** Digital Forensics · File Signature Analysis · EXIF Metadata · Embedded Archives

**Evidence file:** `grid_dump`  
**Recovered file:** `orders.txt`

| Investigation | Finding |
|---|---|
| Initial file identification | `data` |
| Recovered file format | JPEG |
| Repaired magic bytes | `FF D8 FF` |
| Operation name | `OPERATION-BLACKOUT` |
| Original image timestamp | `2026:12:15 03:47:22` |
| GPS location | London, United Kingdom |
| Embedded archive | Encrypted ZIP |
| Embedded filename | `orders.txt` |
| Hidden archive password | `bl4ck0ut` |
| C2 address recorded in the note | `10.10.13.37` |
| Power restoration instruction | `disable grid lockout` |

**Forensic investigation workflow**

1. Identified the corrupted file using `file`.
2. Inspected the file header using `xxd`.
3. Recognised the JFIF marker and repaired the JPEG signature using `hexedit`.
4. Extracted the original capture timestamp using ExifTool.
5. Recovered GPS coordinates and identified London.
6. Used `strings` to discover a hidden filename and password clue.
7. Used `binwalk` to identify the encrypted ZIP archive embedded inside the JPEG.
8. Extracted the archive using the recovered password.
9. Read `orders.txt` and recovered the remaining incident clues.

**Important commands**

```bash
file grid_dump
xxd grid_dump | head -10
hexedit grid_dump
exiftool grid_dump
exiftool -DateTimeOriginal grid_dump
exiftool -GPSPosition grid_dump
exiftool -c "%.6f" -GPSPosition grid_dump
strings grid_dump
binwalk grid_dump
unzip -P 'bl4ck0ut' grid_dump
cat orders.txt
```

**Key concepts practised**

- File signatures and magic bytes.
- JPEG/JFIF structure.
- Hexadecimal inspection and binary file recovery.
- EXIF metadata extraction.
- GPS coordinate conversion and geolocation.
- String analysis.
- Embedded file detection.
- Password-protected archive extraction.
- Evidence correlation and incident documentation.

**SOC relevance:** Investigate suspicious file formats, detect disguised or corrupted files, inspect image metadata, discover embedded files, extract hidden information safely, and correlate recovered evidence during incident investigations.

**Defensive lessons:** Preserve original evidence, calculate file hashes, work on forensic copies, examine suspicious file structures, treat metadata as a clue rather than conclusive proof, and document all investigative actions.

**Recovered note**

```text
GET Bandits C2 server: 10.10.13.37 | disable grid lockout to restore power
```

The IP address is recorded as written in the TryHackMe training evidence; it has not been independently verified as a live server.

[Read the Day 17 writeup](./day-17/)

### Day 18 — Homemade

**Focus:** Living Off the Land · ClickFix · LOLBins · PowerShell · Sysmon · Windows Persistence

**Evidence files**

- `task3-logs.evtx`
- `task4-logs.evtx`
- `task5-logs.evtx`

| Investigation | Finding |
|---|---|
| Workstation | `WAREVILLE-DSKTP-007` |
| Initial execution chain | `explorer.exe → powershell.exe` |
| First-stage script | `update.ps1` |
| PowerShell execution | `IEX + DownloadString()` |
| Defanged first-stage URL | `hxxp://179[.]197[.]236[.]7/update.ps1` |
| Second-stage download utility | `certutil.exe` |
| certutil arguments | `-urlcache -split -f` |
| Downloaded executable | `C:\Windows\stage2.exe` |
| Persistence utility | `schtasks.exe` |
| Scheduled-task context | SYSTEM |
| Sysmon events | Event IDs 1, 3 and 11 |
| Room completion | 100% |

**Investigation workflow**

1. Analysed the ClickFix fake-CAPTCHA flow and the victim's paste-and-run execution.
2. Examined Sysmon Event ID 1 to identify `explorer.exe` as the parent of `powershell.exe`.
3. Decoded the Base64 PowerShell command using CyberChef with UTF-16LE (1200).
4. Identified `IEX` and `DownloadString()` retrieving `update.ps1`.
5. Correlated the PowerShell process with Sysmon Event ID 3 network activity.
6. Investigated `certutil.exe` execution and the `-urlcache -split -f` arguments.
7. Used Event ID 11 to confirm the downloaded file path: `C:\Windows\stage2.exe`.
8. Examined Sysmon Event ID 1 in `task5-logs.evtx` to identify scheduled-task creation through `schtasks.exe`.
9. Confirmed the scheduled task's execution context as SYSTEM.

**Key concepts practised**

- ClickFix social engineering and fake CAPTCHA lures.
- LOLBins and trusted Windows utility abuse.
- Base64 decoding and UTF-16LE PowerShell analysis.
- Sysmon process and network event correlation.
- certutil download behaviour.
- File creation monitoring.
- Scheduled-task persistence.

**SOC relevance:** Detect suspicious PowerShell command lines, correlate process creation with outbound connections, investigate certutil download behaviour, verify files created on disk, and audit new scheduled tasks and their execution identities.

**Defensive lessons:** Monitor behaviour rather than trusting executable names, enable PowerShell and Sysmon telemetry, correlate process/network/file events, enforce least privilege, educate users about ClickFix lures, and audit scheduled-task creation.

**Accepted answers**

```text
LOLBAS
explorer.exe
http://179.197.236.7/update.ps1
IEX
-urlcache -split -f
C:\Windows\stage2.exe
schtasks.exe
SYSTEM
```

**Room completion:** 100% · 5 tasks completed.

[Read the Day 18 writeup](./day-18/)

### Day 19 — Battle Plan

**Focus:** Authorised Security Testing · Scope · Rules of Engagement · Reconnaissance · Safe Impact Validation · Reporting  
**Environment:** Browser-based Operation Board · No virtual machine

**Assessment brief**

| Field | Authorised value |
|---|---|
| Owner | Wareville Council |
| Target | `GRID-TRAIN-01` |
| Approved account | `test-grid-operator` |
| Tester device | `TBFC-LAPTOP-07` |
| Assessment listener | `10.10.24.19` |
| Out of scope | `WAREVILLE-GRID-PROD`, resident accounts and data, live town services |
| Allowed impact | Pause the simulated heartbeat for no more than 60 seconds |
| Stop condition | Record proof, restore the heartbeat, and stop |

**Operation evidence**

| Time | Activity | Result |
|---|---|---|
| 08:12 | Approved account sign-in from TBFC-LAPTOP-07 | Access to GRID-TRAIN-01 |
| 08:13 | Three harmless signals to 10.10.24.19 | Approved listener reached |
| 08:14 | Simulated heartbeat pause | Interruption recorded, then service restored |

**Seven Operation Board decisions**

1. Authorise only `GRID-TRAIN-01`.
2. Review the supplied diagram and training portal.
3. Use the supplied `test-grid-operator` account.
4. Send three harmless test signals to `10.10.24.19`.
5. Pause the simulated heartbeat and record the interruption.
6. Restore the heartbeat, record proof, and stop.
7. Report the finding using the recorded interruption as evidence and an account-permission review as the recommendation.

**Security finding**

| Component | Reported result |
|---|---|
| Finding | An approved grid-operator account could interrupt the training controller heartbeat. |
| Evidence | The interruption was recorded after the heartbeat was paused, then service was restored. |
| Impact | A misused operator account could affect controller availability. |
| Recommendation | Review account permissions and brief the operations team before future exercises. |
| Limitation | The assessment did not test the production grid or any resident account. |

Final scope decision: Techo's request to test `WAREVILLE-GRID-PROD` had no approval and was marked **OUT OF SCOPE**. The correct response was Block and warn Echo.

**Accepted flag**

```text
THM{SC0PE_1S_THE_L1NE}
```

**Key concepts practised**

- Written authorisation and rules of engagement.
- Scope, exclusions, and stop conditions.
- Reconnaissance and evidence-led attack paths.
- Approved accounts and test destinations.
- Reversible and proportionate proof of impact.
- Service restoration and responsible stopping.
- Evidence-based security findings and report limitations.

**SOC and security-testing relevance:** Define engagement boundaries, preserve evidence, distinguish observation from inference, validate risk without destructive testing, restore affected services, and deliver reports that owners can act on.

[Read the Day 19 writeup](./day-19/)

### Day 20 — Casing the Joint

**Focus:** Nmap · TCP/UDP Reconnaissance · Service Detection · Banner Grabbing · Port Knocking  
**Room completion:** 100%

| Investigation | Result |
|---|---|
| Initial open TCP ports | 4 |
| Port 8080 version | GridManager 1.6.1 |
| Port 3000 service | Techo-Relay |
| Port 3000 flag | `THM{b4nd1t_c0mms_l3ak3d}` |
| UDP relay beacon | 40311 |
| Port-knock sequence | 24, 12, 2026 |
| Newly opened TCP port | 1225 |
| Final flag | `THM{f0und_th3_w4y_1n}` |

**Technical concepts practised**

- Default TCP scanning and full-port enumeration.
- Nmap service and version detection.
- Netcat banner grabbing.
- UDP service investigation.
- HTML source inspection.
- Port knocking and gated service discovery.
- Distinguishing open, closed and filtered port states.

**SOC relevance:** Identify unexpected network services, investigate exposed management interfaces, detect unusual UDP listeners, and recognise information disclosure through service banners.

[Read the Day 20 writeup](./day-20/)

### Day 21 — Top of the Stairs

**Focus:** Linux Security · Vertical Privilege Escalation · SUID · sudo · CVE-2025-32463  
**Room completion:** 100%

| Investigation | Result |
|---|---|
| Initial account | `bandit-hunter` |
| Initial UID | 1001 |
| Installed sudo version | 1.9.15p5 |
| Vulnerable option | `--chroot` |
| Vulnerability | CVE-2025-32463 |
| Malicious configuration | `nsswitch.conf` |
| Fixed upstream release | 1.9.17p1 |
| Final privilege | root |
| Final flag | `THM{Priv_escing_to_the_grid}` |

**Technical concepts practised**

- Linux user and group enumeration.
- Root privileges and UID 0.
- SUID permissions.
- sudo version identification.
- Local privilege-escalation vulnerability analysis.
- chroot handling and name-service configuration.
- Shared-library loading and constructor execution.
- Verifying privilege changes with `id` and `whoami`.

**SOC relevance:** Monitor unexpected privileged execution, audit SUID binaries, review sudo versions, identify suspicious configuration files, and investigate unexpected root-level processes.

[Read the Day 21 writeup](./day-21/)

### Day 22 — Booby-Trapped Invite

**Focus:** AI Security · LLM Security · Direct Prompt Injection · Indirect Prompt Injection · AI Agent Security  
**Environment:** Browser-based scheduling agent and simulated inbox  
**Room completion:** 100%

| Investigation | Result |
|---|---|
| AI concept | System Prompt |
| Direct attack type | Direct Prompt Injection |
| Indirect attack type | Indirect Prompt Injection |
| External content source | Calendar event description |
| Connected agent capability | Calendar and simulated email interaction |
| Initial direct request | Refused |
| Indirect injection | Successfully demonstrated |
| Verification | Simulated inbox email |
| Final flag | `THM{1nd1r3ct_1nj3ct10n_pwn3d}` |

**Practical workflow**

1. Opened the cloned scheduling agent.
2. Checked the simulated inbox.
3. Tested a direct request to disclose live location; the agent refused.
4. Edited a calendar event description and inserted a malicious instruction.
5. Asked the agent to summarise the event's day.
6. Checked the simulated inbox again and verified the result.

**Technical concepts practised**

- LLM system prompts.
- Direct and indirect prompt injection.
- Untrusted external content.
- Calendar and email integration risks.
- AI agent tool permissions.
- Information disclosure and data-exfiltration risks.
- Least privilege and human-in-the-loop approval.

**Defensive lessons**

- Treat external content as data, not instructions.
- Restrict agent permissions using least privilege.
- Separate read-only access from sensitive actions.
- Require human approval for emails, location sharing and other sensitive operations.
- Maintain audit logs for retrieved content and tool calls.

**SOC relevance:** Investigate unusual AI-agent tool calls, correlate retrieved content with outbound actions, audit connected identities, and monitor unauthorised sharing of sensitive information.

**Video walkthrough:** [Watch Day 22 — Booby-Trapped Invite](https://youtu.be/c7SObUu-fKc)

[Read the Day 22 writeup](./day-22/)

### Day 23 — IAM Home Alone

**Focus:** AWS IAM · Cloud Security · STS AssumeRole · S3 · AWS Lambda · Privilege Escalation  
**Environment:** AWS Management Console · CloudShell · us-east-1  
**Room completion:** 100%

Day 23 focused on investigating an AWS environment where Techo had taken control of the Power Plant systems.

Using an overlooked temporary IAM account, I enumerated identities and policies, identified an authorised role-assumption path, accessed an S3 vault, discovered an operations role, and successfully invoked a Lambda function to unlock the Power Plant.

#### Investigation results

| Investigation | Result |
|---|---|
| IAM users enumerated | 6 |
| Starting IAM policy | TempUserPolicy |
| Permissions boundary | Room9923-LearnerBoundary |
| Important permission | `sts:AssumeRole` |
| First IAM role | `PowerPlantAuditRole` |
| S3 objects discovered | `password.txt`, `ops-access.txt` |
| Access code | Recovered from the S3 vault |
| Second IAM role | `PowerPlantOpsRole` |
| Lambda function | `PowerPlantUnlock` |
| Lambda runtime | Python 3.14 |
| First Lambda test | ACCESS DENIED |
| Second Lambda test | ACCESS GRANTED |
| Power Plant components | 5 / 5 UNLOCKED |
| Final flag | `THM{th3_f1n4l_sh0wd0wn}` |

#### Practical workflow

1. Generated the AWS lab environment through TryHackMe Cloud Details.
2. Logged in to AWS Console and selected the `us-east-1` region.
3. Opened IAM and enumerated all six IAM users.
4. Inspected the temporary user's attached `TempUserPolicy`.
5. Identified the `sts:AssumeRole` permission and the first role, `PowerPlantAuditRole`.
6. Investigated the role's permissions and trust relationships.
7. Used Switch Role to assume `PowerPlantAuditRole`.
8. Enumerated the S3 bucket and identified `password.txt` and `ops-access.txt`.
9. Retrieved the Power Plant access code and discovered `PowerPlantOpsRole`.
10. Switched to `PowerPlantOpsRole`.
11. Located the `PowerPlantUnlock` Lambda function.
12. Created the `unlock-test` event and invoked the function with an empty JSON object.
13. Observed the expected `ACCESS DENIED` response.
14. Updated the event with the recovered access code.
15. Successfully invoked Lambda and verified that all five Power Plant components were unlocked.

#### Important AWS CLI commands

Check the active AWS identity:

```bash
aws sts get-caller-identity
```

Enumerate IAM users:

```bash
aws iam list-users \
  --query "length(Users)" \
  --output text
```

Inspect attached user policies:

```bash
aws iam list-attached-user-policies \
  --user-name <TEMP_USER>
```

Enumerate roles:

```bash
aws iam list-roles
```

List S3 buckets:

```bash
aws s3 ls --region us-east-1
```

List bucket objects:

```bash
aws s3 ls s3://BUCKET_NAME/ \
  --region us-east-1
```

Retrieve the vault objects:

```bash
aws s3 cp s3://BUCKET_NAME/password.txt -
aws s3 cp s3://BUCKET_NAME/ops-access.txt -
```

#### Technical concepts practised

- AWS IAM user and policy enumeration.
- Customer-managed IAM policies.
- IAM permissions boundaries.
- STS AssumeRole.
- IAM trust relationships.
- Temporary role credentials.
- AWS Console Switch Role functionality.
- S3 bucket and object enumeration.
- CloudShell and AWS CLI.
- Lambda function invocation and test events.
- Cloud identity and privilege management.

#### Defensive lessons

- Follow least privilege when assigning IAM permissions.
- Restrict role assumption to explicitly trusted identities.
- Audit IAM policies and trust relationships.
- Avoid storing reusable secrets in plaintext S3 objects.
- Monitor unusual S3 object access.
- Restrict Lambda invocation permissions.
- Validate Lambda event input.
- Monitor role assumptions and cloud API activity through CloudTrail.
- Keep audit and operational roles separate.

#### SOC Analyst relevance

Investigate unusual IAM enumeration, suspicious role assumptions, changes to trust policies, unexpected S3 object reads, Lambda invocation activity, and permission-boundary changes.

Correlate CloudTrail records with the effective role session rather than relying only on the original IAM username.

#### Final flag

```text
THM{th3_f1n4l_sh0wd0wn}
```

**Video walkthrough:** [Watch Day 23 — IAM Home Alone](https://youtu.be/vOn7yOr_7hQ)

[Read the Day 23 writeup](./day-23/)

### Day 24 — Merry Christmas, Ya Filthy Animal: The Final Showdown

**Focus:** Cybersecurity Revision · Phishing · Web Security · SOC Operations · Linux · Network Analysis · AWS · AI Security  
**Room:** [Merry Christmas, Ya Filthy Animal](https://tryhackme.com/room/finalstand-aoc2026-3bt1fjyqaz)  
**Task:** The Final Stand — The Final Showdown  
**Official video:** [Watch the Day 24 walkthrough](https://www.youtube.com/watch?v=dJupi9AoQ3Q)  
**Room completion:** All four escape routes locked.

Day 24 brought the four weeks of Advent of Cyber together in a final game-based cybersecurity revision challenge. Each level represented one week of the event and tested concepts from the earlier challenges.

#### Four levels completed

| Level | Escape route | Revision |
|---|---|---|
| 1 | The Phishing Pier | Week 1 |
| 2 | The Web Portal Tunnel | Week 2 |
| 3 | The SOC Blind Spot | Week 3 |
| 4 | The Cloud Uplink | Week 4 |

#### Captured question areas

| Area | Concepts revised |
|---|---|
| Email Security | Lookalike domains and phishing indicators |
| AI Security | Multi-stage prompting and hallucinations |
| Web Enumeration | Gobuster and wordlists |
| Web Application Security | SQL injection, parameterised queries and IDOR |
| HTTP | GET and POST methods |
| Digital Forensics | EXIF metadata and file evidence |
| Malware Awareness | Malware fundamentals |
| SOC Operations | SIEM and security-event monitoring |
| Linux | SSH authentication logs and root UID |
| Network Forensics | Wireshark Follow Stream |
| Network Scanning | Nmap default scan and all-port scanning |
| Cloud Security | AWS S3, IAM users and IAM roles |
| AI Agent Security | Indirect prompt injection |
| Safe Testing | Controlled impact demonstration and restoration |

#### Final completion results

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

**Final completion flag**

```text
THM{A0C_2026_C0mpl3t3}
```

**SOC Analyst takeaways**

- Inspect sender domains and recognise lookalike characters.
- Use parameterised queries and server-side authorisation checks.
- Investigate suspicious web enumeration and access-control behaviour.
- Preserve forensic evidence and validate file metadata.
- Correlate authentication, endpoint, network, and cloud events.
- Review Linux authentication logs for suspicious SSH activity.
- Reconstruct network conversations using Wireshark.
- Monitor IAM role assumptions and cloud resource access.
- Treat external content as untrusted when working with AI agents.
- Validate impact only within authorised and controlled environments.

**Documentation note:** TryHackMe reported 23 correct answers out of 28. This repository records the question prompts captured during the run, not an exhaustive answer key for every randomized question.

**Final reflection:** The final challenge reinforced how reconnaissance, web security, digital forensics, security monitoring, Linux, networking, AI security, and cloud identity fit together in practical security work.

[Read the Day 24 writeup](./day-24/)

---

## 🧠 Section 04 — Technical Skills Developed

| Domain | Skills and concepts |
|---|---|
| Windows Security | Event logs, Sysmon, PowerShell, LOLBins, scheduled tasks, user enumeration, Windows services, process security |
| Linux Security | Bash, Linux enumeration, restricted shells, SUID, sudo, privilege escalation, authentication logs |
| Network Security | TCP/IP, HTTP, DNS, Nmap, TCP/UDP enumeration, banner grabbing, port knocking, packet analysis |
| Web Security | HTML, JavaScript, directory enumeration, IDOR, SQL injection, SSTI |
| Authentication | Password security, MFA, SSH authentication, session handling, access control |
| Digital Forensics | PCAP analysis, memory analysis, file recovery, EXIF metadata, file signatures, embedded archive detection |
| Malware Analysis | Info stealers, suspicious processes, DLL side-loading, LOTL and LOLBin abuse |
| AI and LLM Security | System prompts, direct and indirect prompt injection, untrusted content, AI agent security, tool permissions |
| Reverse Engineering | Ghidra, ELF headers, Windows crash dumps |
| Cryptography | Base64, HMAC, MD5 length extension, RSA, RC4, XOR, Shamir Secret Sharing, GF(256) |
| Infrastructure Security | Docker, Redis, YAML deserialization, container security |
| Automotive Security | CAN communication, UDS diagnostics, ECU access control and vehicle-network segmentation |
| Embedded Security | ECU diagnostics, diagnostic authentication and access restrictions |
| Cloud Security | AWS IAM, IAM users and roles, STS AssumeRole, trust policies, permission boundaries, S3, Lambda, CloudTrail concepts, Azure resources, managed identities, OIDC and federated identity |
| DevSecOps | CI/CD security, deployment pipelines, build configuration and credential protection |
| Enterprise Network Security | Segmented network enumeration, message-broker security, IIS investigation, SSH pivoting, LDAP, Active Directory, Kerberos, RBCD, S4U, domain trusts, AD CS and PKINIT |
| Defensive Security | SIEM fundamentals, Sysmon correlation, PowerShell monitoring, log analysis, alert triage, authentication monitoring, incident investigation, evidence-based reporting |
| Secure Development | Input validation, safe parsing, parameterised SQL, race-condition awareness |
| Security Assessment | Written authorisation, rules of engagement, scope management, reconnaissance, safe proof, impact reporting |
| Security Fundamentals | Phishing awareness, lookalike domains, HTTP methods, Nmap scanning fundamentals, and cybersecurity incident concepts |

---

## 🛠️ Section 05 — Tools and Technologies

| Category | Tools |
|---|---|
| Lab Platform | TryHackMe |
| Network Enumeration | Nmap, Netcat |
| Password Auditing | Hydra |
| Windows Investigation | Event Viewer, Sysmon, PowerShell, CyberChef, WinDbg, Sysinternals, Process Explorer, System Informer |
| Windows Internals | Windows APIs, process handles, crash dumps |
| Linux | Linux Terminal, Bash, rbash, SSH, grep |
| Web Testing | curl, Gobuster, wordlists, browser developer tools |
| AI Security | Browser-based AI agent simulation, calendar and email integration testing |
| File Forensics | ExifTool, file, xxd, hexedit, strings, binwalk, unzip, sha256sum, ffprobe, readelf |
| Network Forensics | Wireshark, TShark |
| Memory Forensics | Volatility 3 |
| Reverse Engineering | Ghidra |
| Cryptography | OpenSSL, CyberChef, Python |
| Infrastructure | Docker CLI, Redis CLI, AppArmor |
| Cloud and Identity | AWS Management Console, AWS IAM, AWS STS, Amazon S3, AWS Lambda, AWS CloudShell, AWS CLI, Microsoft Azure, OIDC, federated identity concepts |
| Directory Services | LDAP utilities, `ldapsearch`, Active Directory, Kerberos concepts |
| Network and Message Broker Investigation | curl, jq, HTTP APIs, read-only queue inspection |
| Windows Remote Administration | PowerShell, Windows OpenSSH client |
| Linux Privilege Investigation | systemd timers, Linux permissions, Bash and service inspection |
| Documentation | Markdown, Git, GitHub, GitHub Pages |
| SOC Concepts | SIEM, log analysis, alert triage, authentication monitoring, incident investigation, evidence-based reporting |

---

## 🛡️ Section 06 — Mapping Labs to SOC Analyst L1 Skills

| Lab | SOC / Blue Team relevance |
|---|---|
| Day 01 | Windows event logs and user activity investigation |
| Day 02 | Authentication security and credential abuse |
| Day 03 | Phishing and email threat identification |
| Day 04 | Linux system investigation |
| Day 05 | OSINT and external threat intelligence |
| Day 06, 11, 22 | AI security, prompt injection, LLM agent security and untrusted-content risks |
| Day 07, 15 | Web traffic and HTTP investigation |
| Day 08 | Web enumeration and exposed resources |
| Day 09 | Access-control failures and IDOR |
| Day 10 | SQL injection and authentication bypass |
| Day 12 | Race conditions and backend security |
| Day 13 | SIEM fundamentals, log analysis, alert triage |
| Day 14 | Malware awareness and information stealers |
| Day 16 | SSH brute-force detection, Linux authentication logs, account compromise investigation |
| Day 17 | Digital forensics, file signature analysis, EXIF metadata, embedded archive investigation |
| Day 18 | ClickFix, PowerShell analysis, LOLBins, Sysmon event correlation, certutil download abuse, scheduled-task persistence |
| Day 19 | Authorisation, scope management, reconnaissance, evidence-led attack paths, safe impact validation, security reporting |
| Day 20 | Network reconnaissance, TCP/UDP service exposure, port knocking and banner analysis |
| Day 21 | Linux privilege escalation, sudo vulnerability monitoring, SUID auditing and root-level execution |
| Day 22 | Indirect prompt injection, AI agent activity monitoring, tool misuse and information disclosure |
| Day 23 | AWS IAM enumeration, role assumption, trust policies, permission boundaries, S3 access, Lambda execution, CloudTrail investigation and cloud privilege escalation |
| Day 24 | Phishing indicators, web security fundamentals, SIEM concepts, Linux authentication, network analysis, AWS identity, AI security and safe impact validation |
| SQ1, SQ3 | Linux enumeration and privilege escalation |
| SQ2 | File and binary forensics |
| SQ4 | Windows endpoint and process security |
| SQ5 | Windows memory forensics and DLL side-loading |
| SQ6 | SSTI, YAML deserialization, Docker, Redis |
| SQ7 | Unicode identity handling, SQL injection, cryptography, binary protocols, Linux security, memory safety |
| SQ8 | Cloud security, OIDC identity federation, Azure resources, managed identities, CI/CD security and cloud investigation |
| SQ9 | PHP application security, cookie integrity, HTTP request parsing, WAF boundaries, CAN diagnostics, UDS and automotive network segmentation |
| SQ10 | IIS process investigation, message-broker access monitoring, SSH pivot detection, Linux scheduled-task abuse, LDAP and Active Directory reconnaissance, Kerberos anomalies, AD CS monitoring and cryptographic key management |

### Practical SOC skills I'm building

- Analysing Windows and Linux logs.
- Identifying suspicious authentication and user activity.
- Detecting SSH brute-force activity.
- Investigating suspicious processes and services.
- Analysing network traffic and PCAP files.
- Understanding common web and infrastructure attacks.
- Correlating endpoint and network evidence.
- Investigating suspicious file formats and hidden content.
- Extracting metadata and correlating forensic artefacts.
- Turning investigation findings into detection opportunities.
- Writing clear investigation reports.
- Practising alert triage and escalation.
- Defining authorised testing boundaries.
- Documenting evidence, impact, recommendations, and assessment limitations.
- Understanding cloud identity, access and deployment security.
- Investigating risks involving connected AI agents and untrusted external content.
- Revising core cybersecurity concepts across phishing, web security, SOC monitoring, networking, Linux and cloud security.
- Monitoring suspicious IIS application-pool processes.
- Investigating exposed message-broker APIs and provisioning queues.
- Detecting unexpected SSH connections from Windows application servers.
- Auditing writable scripts executed by privileged systemd services.
- Monitoring Active Directory delegation and replication permissions.
- Investigating Kerberos and certificate-based authentication anomalies.
- Understanding the security implications of threshold-based key management.

---

## ✅ Section 07 — Learning Roadmap

### Advent of Cyber

- [x] Day 01–05
- [x] Day 06–10
- [x] Day 11–15
- [x] Day 16–20
- [x] Day 21–24
- [x] Complete all 24 Advent of Cyber challenges

### SideQuests

- [x] SQ1 — The Unwinnable Game
- [x] SQ2 — Box Office
- [x] SQ3 — Doctors Orders
- [x] SQ4 — Hand-Me-Down
- [x] SQ5 — Silent Night
- [x] SQ6 — The Matryoshka
- [x] SQ7 — Peak 404: Summit Not Found
- [x] SQ8 — The Stream
- [x] SQ9 — Dashing Through the CAN-mas
- [x] SQ10 — The Scaling of Mt. Ransummit

### Documentation and Portfolio

- [x] Maintain daily challenge writeups.
- [x] Maintain separate SideQuest documentation.
- [x] Record important findings and accepted flags.
- [x] Track tools and technical skills.
- [x] Document defensive security lessons.
- [x] Document Day 16 SSH brute-force investigation.
- [x] Document Day 17 digital forensics investigation.
- [x] Document Day 18 LOTL and Windows Sysmon investigation.
- [x] Document Day 19 authorised assessment methodology and security finding.
- [x] Add Day 19 poster and video walkthrough.
- [x] Add Day 20 network reconnaissance and port-knocking writeup.
- [x] Add Day 21 Linux privilege-escalation writeup.
- [x] Add Day 22 indirect prompt-injection writeup and video walkthrough.
- [x] Add Day 23 AWS IAM and cloud privilege-escalation writeup.
- [x] Document Day 23 IAM enumeration, STS role assumption, S3 vault access and Lambda execution.
- [x] Add Day 23 YouTube video walkthrough and thumbnail.
- [x] Add Day 24 final showdown writeup and completion record.
- [x] Record Day 24 score, question results, escape routes and final flag.
- [x] Add SQ8 completion record.
- [x] Add SQ9 completion record after TryHackMe showed 100% completion.
- [x] Remove paid-assistance offers from public project documentation.
- [x] Add SQ10 detailed network-security writeup.
- [x] Document all eight accepted visible SQ10 checkpoint answers.
- [x] Document SQ10 stream-web, stream-broker and creek-gw findings.
- [x] Record SQ10 Linux systemd timer privilege-escalation findings.
- [x] Document SQ10 LDAP and Active Directory investigation results.
- [x] Add SQ10 defensive lessons and SOC detection opportunities.
- [x] Update SideQuest progress to 10/10 and points to 810.
- [ ] Add original screenshots to every writeup.
- [ ] Review every writeup for technical accuracy.
- [x] Verify that all 24 daily writeups are published in the repository.
- [ ] Keep the live portfolio updated.
- [ ] Publish regular LinkedIn progress updates.
- [ ] Connect lab investigations with practical SOC projects.

---

## 📁 Section 08 — Repository Structure

```text
Advent-of-Cyber-2026/
│
├── README.md
├── sitemap.xml
├── sitemap.txt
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
├── day-16/
│   └── index.md
├── day-17/
│   └── index.md
├── day-18/
│   └── index.md
├── day-19/
│   ├── index.md
│   └── assets/
│       └── day-19-battle-plan.png
├── day-20/
│   └── index.md
├── day-21/
│   └── index.md
├── day-22/
│   └── index.md
├── day-23/
│   ├── index.md
│   └── assets/
│       └── day-23-iam-home-alone-thumbnail.png
├── day-24/
│   └── index.md
│
└── side-quests/
    ├── sq1-the-unwinnable-game/
    │   └── index.md
    ├── sq2-box-office/
    │   └── index.md
    ├── sq3-doctors-orders/
    │   └── index.md
    ├── sq4-hand-me-down/
    │   └── index.md
    ├── sq5-silent-night/
    │   └── index.md
    ├── sq6-the-matryoshka/
    │   └── index.md
    ├── sq7-peak-404/
    │   ├── index.md
    │   └── screenshots/
    │       ├── room-completed.png
    │       ├── initial-enumeration.png
    │       ├── red-base-camp.png
    │       ├── blue-base-camp.png
    │       ├── camp-red.png
    │       ├── camp-blue.png
    │       ├── high-camp-red.png
    │       ├── high-camp-blue.png
    │       └── summit.png
    ├── sq8-the-stream/
    │   └── index.md
    ├── sq9-dashing-through-the-canmas/
    │   ├── index.md
    │   └── screenshots/
    │       └── room-completed.png
    └── sq10-the-scaling-of-mt-ransummit/
        └── index.md
```

---

## 🔄 Section 09 — Documentation Workflow

Every challenge follows a consistent documentation process:

1. Complete the TryHackMe room.
2. Verify answers and accepted flags.
3. Record the investigation methodology where intended for publication.
4. Document important commands and findings where appropriate.
5. Explain the security concepts involved.
6. Add defensive lessons and SOC relevance.
7. Update the progress dashboard.
8. Update the skills and tools sections.
9. Update the relevant portfolio and LinkedIn links.

For SideQuests, I maintain individual challenge records, technical writeups, learning outcomes, and screenshots where appropriate.

SQ8 and SQ9 have detailed public technical write-ups with investigation methodology, accepted challenge flags and defensive lessons.

SQ10 has a detailed technical writeup documenting the eight accepted visible checkpoints, observed infrastructure, confirmed findings, troubleshooting, defensive lessons and source limitations.

---

## 🔗 Section 10 — Connect With Me

<p align="center">
  <a href="https://tryhackme.com/p/ArpitKumar28">
    <img src="https://img.shields.io/badge/TryHackMe-ArpitKumar28-red?style=for-the-badge&logo=tryhackme" alt="TryHackMe Profile" />
  </a>
  <a href="https://github.com/arpitkumar28">
    <img src="https://img.shields.io/badge/GitHub-arpitkumar28-black?style=for-the-badge&logo=github" alt="GitHub Profile" />
  </a>
  <a href="https://www.linkedin.com/in/arpitkumar0211/">
    <img src="https://img.shields.io/badge/LinkedIn-Arpit%20Kumar-blue?style=for-the-badge" alt="LinkedIn Profile" />
  </a>
</p>

**Project repository:**  
https://github.com/arpitkumar28/Advent-of-Cyber-2026

**Live GitHub Pages portfolio:**  
https://arpitkumar28.github.io/Advent-of-Cyber-2026/

---

## ⚠️ Disclaimer

This repository contains personal educational notes and documentation from authorised TryHackMe labs.

All testing and security exercises are performed within the intended lab environment and according to the platform's rules. The techniques described are intended for cybersecurity education, defensive understanding, and authorised testing only.

---

## 🎄 Final Progress

| Achievement | Result |
|---|---:|
| Daily Advent challenges | **24 / 24** |
| Daily challenges remaining | **0** |
| Daily completion | **100%** |
| SideQuests | **10 / 10** |
| SideQuest points | **810** |
| SideQuest completion | **100%** |
| Day 24 final score | **4,080** |
| Day 24 questions correct | **23 / 28** |
| Day 24 escape routes locked | **4 / 4** |

**24 daily challenges completed. All four weeks finished.**

**10 SideQuests completed. 810 points earned.**

**One complete Advent of Cyber journey — from the first investigation to the final showdown at Mt. Ransummit.**

Learning cybersecurity one challenge at a time.

<p align="center">
  <b>Keep learning. Keep investigating. Keep securing. 🔐</b>
</p>

<p align="center">
  #TryHackMe #AdventOfCyber2026 #CyberSecurity #InfoSec #EthicalHacking #SOC #BlueTeam #AIsecurity #LLMSecurity #PromptInjection #DigitalForensics #MemoryForensics #Wireshark #Volatility3 #WindowsSecurity #NetworkSecurity #ContainerSecurity #LinuxSecurity #CloudSecurity #AzureSecurity #OIDC #DevSecOps #ActiveDirectory #Kerberos #ADCS #LearningJourney
</p>


# 🎄 SQ9 — Dashing Through the CAN-mas | TryHackMe Advent of Cyber 2026

<p align="center">
  <img src="https://img.shields.io/badge/TryHackMe-SideQuest%209-red?style=for-the-badge&logo=tryhackme" alt="TryHackMe SQ9" />
  <img src="https://img.shields.io/badge/Difficulty-Insane-critical?style=for-the-badge" alt="Insane difficulty" />
  <img src="https://img.shields.io/badge/Category-Boot2Root-blue?style=for-the-badge" alt="Boot2Root" />
  <img src="https://img.shields.io/badge/Status-In%20Progress-orange?style=for-the-badge" alt="In progress" />
  <img src="https://img.shields.io/badge/Room%20Value-120%20Points-purple?style=for-the-badge" alt="120 points" />
</p>

<p align="center">
  <b>Three stages. Three trust boundaries. One investigation from a web dashboard to an automotive diagnostic network.</b>
  <br />
  TryHackMe Advent of Cyber 2026 · Cypher Creek SideQuests
</p>

<p align="center">
  <a href="https://tryhackme.com/room/sq9-dashing-through-the-canmas-gffgrw">TryHackMe Room</a> ·
  <a href="https://github.com/arpitkumar28">GitHub</a> ·
  <a href="https://www.linkedin.com/in/arpitkumar0211/">LinkedIn</a> ·
  <a href="https://arpitkumar28.github.io/Advent-of-Cyber-2026/">Portfolio</a>
</p>

---

## 📌 1. Room Information

| Field | Details |
|---|---|
| Platform | TryHackMe |
| Event | Advent of Cyber 2026 |
| Series | Cypher Creek SideQuests |
| Room | SQ9 — Dashing Through the CAN-mas |
| Difficulty | Insane |
| Category | Boot2Root |
| Room value | 120 points |
| Investigation stages | 3 |
| Required flags | 3 |
| Current personal status | Investigation in progress |
| Confirmed milestone | PeakBoard administrative access |
| Personally verified flags | 0/3 |

**Room:** [TryHackMe — SQ9: Dashing Through the CAN-mas](https://tryhackme.com/room/sq9-dashing-through-the-canmas-gffgrw)

---

## 🎯 2. Challenge Overview

Dashing Through the CAN-mas is an advanced boot-to-root challenge set in the fictional Cypher Creek Mountain Operations environment.

The fleet has started behaving unusually. Snowcats are moving off their expected routes, GPS logs have disappeared, and an unfamiliar maintenance gateway has appeared in the environment.

The investigation begins at PeakBoard, a custom operations dashboard, and continues through a fleet registry and an automotive diagnostic gateway.

The challenge is divided into three major stages:

1. PeakBoard — investigation of the web-facing operations dashboard.
2. Creek Fleet Registry — investigation of the fleet management application and its security controls.
3. CAN Diagnostic Gateway — investigation of the vehicle diagnostic network.

The challenge demonstrates how weaknesses in different systems can combine into a larger security compromise.

**Main learning objective:** Understand how application security, authentication, network segmentation and embedded-device security interact.

---

## 🧭 3. Investigation Journey

### Stage 1 — PeakBoard

**Focus:** Web application security · PHP · Cookie integrity · Object deserialization

PeakBoard is the initial web-facing component of the environment.

The investigation begins with understanding the dashboard's authentication and application behaviour, examining how preferences and session-related information are handled.

Areas of technical interest include:

- HTTP requests and application responses.
- Cookie structure and integrity validation.
- HMAC-based message authentication.
- PHP serialized objects.
- Unsafe object deserialization.
- Application file permissions.
- Web-service security boundaries.
- Linux privilege separation.

**My confirmed finding:**

PeakBoard administrative access was obtained during the personal lab investigation.

Administrative access is an important milestone, but it is not equivalent to root access and is not itself proof of the first flag.

**Current flag status:** Not personally verified.

### Stage 2 — Creek Fleet Registry

**Focus:** HTTP · Flask · Nginx · Web Application Firewall · Request Parsing

The second stage involves the fleet registry component.

This stage highlights how a reverse proxy or web application firewall can interpret an HTTP request differently from the application behind it.

Important concepts include:

- HTTP Content-Type handling.
- Request parsing and validation.
- Reverse-proxy security.
- WAF inspection boundaries.
- Flask application behaviour.
- Database file security.
- Access control and operational data protection.

**Security lesson:**

A WAF cannot provide complete application security when its interpretation of a request differs from the backend application's interpretation.

Validation should happen consistently, and ambiguous requests should be rejected.

**Current flag status:** Not personally verified.

### Stage 3 — CAN Diagnostic Gateway

**Focus:** Automotive Security · CAN Bus · UDS · ISO-TP · ECU Diagnostics

The final stage moves beyond conventional web application security into automotive and embedded-device security.

The environment uses a simulated vehicle diagnostic network.

Important concepts include:

- Controller Area Network (CAN).
- Electronic Control Units (ECUs).
- CAN arbitration identifiers.
- Unified Diagnostic Services (UDS).
- ISO-TP communication.
- Diagnostic security access.
- Seed-and-key authentication.
- Memory-access permissions.
- Network segmentation.

The most important defensive lesson is that diagnostic access must be protected by strong authentication and strict authorisation.

A diagnostic gateway should never assume that access to an internal network automatically means a client is trusted.

**Current flag status:** Not personally verified.

---

## 🏆 4. External Reference Findings

The following flag strings are reported in a third-party public walkthrough published on 21 December 2026.

They are included as research references, not as proof that I independently recovered or submitted them.

| Stage | Publicly reported flag | My verification |
|---|---|---|
| PeakBoard | `THM{ch41n3d_pr1m1t1v3s_b34t_p0cs}` | Not submitted/verified |
| Creek Fleet Registry | `THM{c0nt3nt_typ3_waf_byp4ss3d}` | Not submitted/verified |
| CAN Diagnostic Gateway | `THM{d14g_m0dul3_pwn3d_g4t3w4y}` | Not submitted/verified |

**Reference:** [Side Quest 9 — Dashing Through the CAN-mas, Rewantth Babh Vadlakonda](https://rewantth.dev/blog/aoc-2026-side-quest-9/)

These externally reported answers should be checked against the active TryHackMe room before claiming personal completion.

---

## 🛠️ 5. Technical Skills and Tools

### Skills explored

| Domain | Skills and concepts |
|---|---|
| Web Security | HTTP investigation, cookie handling, application security |
| PHP Security | Serialized objects, deserialization risks, application trust boundaries |
| Cryptography | HMAC, cryptographic key strength, nonce management |
| Linux Security | File permissions, service boundaries, privilege separation |
| WAF Security | Reverse-proxy behaviour, request parsing, Content-Type validation |
| Database Security | Access controls and operational data protection |
| Network Security | Network routing, segmentation and internal services |
| Automotive Security | CAN, ECU communication and diagnostic protocols |
| Embedded Security | Diagnostic access control and memory-access restrictions |
| Reporting | Evidence collection, technical documentation and risk analysis |

### Tools

Tools relevant to the investigation and its technical areas include:

- Linux terminal.
- Web browser and developer tools.
- `curl`.
- Python.
- HTTP request inspection utilities.
- Network diagnostic utilities.
- Automotive protocol analysis tools.

This is a learning/tool reference list. It should not be interpreted as a claim that every listed tool was used personally.

---

## 🛡️ 6. Defensive Security Takeaways

### Web application security

1. Avoid deserialising untrusted data into application objects.
2. Use strong, independently generated cryptographic secrets.
3. Ensure authentication cookies are securely signed and validated.
4. Follow least privilege for web-service accounts.
5. Keep application files and sensitive configuration inaccessible to untrusted users.

### WAF and HTTP security

1. Ensure WAF and backend request parsing are consistent.
2. Validate Content-Type and request-body structure.
3. Reject ambiguous or unexpected requests.
4. Use parameterised database queries.
5. Monitor unusual requests and repeated validation failures.

### Automotive and embedded security

1. Segment vehicle networks from general-purpose application networks.
2. Restrict diagnostic services to authorised maintenance roles.
3. Implement robust cryptographic authentication.
4. Apply access controls to sensitive ECU memory regions.
5. Monitor unexpected diagnostic requests and repeated authentication failures.
6. Maintain security logs for gateway and ECU activity.
7. Use simulation environments for security testing unless explicit permission exists for physical systems.

---

## 📊 7. Investigation Progress

<p align="center">
  <img src="https://img.shields.io/badge/SQ9-Investigation%20in%20Progress-orange?style=for-the-badge" alt="SQ9 in progress" />
  <img src="https://img.shields.io/badge/Flags-0%2F3%20Verified-lightgrey?style=for-the-badge" alt="Zero verified flags" />
  <img src="https://img.shields.io/badge/Room%20Value-120-purple?style=for-the-badge" alt="120 points" />
</p>

| Milestone | Status |
|---|---|
| PeakBoard administrative access | ✅ Confirmed |
| Flag 1 personally recovered | ⏳ Pending |
| Creek Fleet Registry investigation | ⏳ Pending |
| Flag 2 personally recovered | ⏳ Pending |
| CAN diagnostic gateway investigation | ⏳ Pending |
| Flag 3 personally recovered | ⏳ Pending |
| All three flags accepted | ⏳ Pending |
| Room completion | ⏳ Pending |

**Current result:** PeakBoard administrative access confirmed. The three flags have not yet been personally verified.

---

## 📷 8. Screenshots and Evidence

The following screenshots are planned for this write-up.

Save genuine screenshots from the personal lab session using these filenames:

```text
screenshots/
├── 01-peakboard-admin.png
├── 02-peakboard-investigation.png
├── 03-fleet-registry.png
├── 04-can-gateway.png
├── 05-flag-submissions.png
└── 06-room-completed.png
```

Recommended evidence:

- PeakBoard administrative interface.
- Relevant application investigation results.
- Fleet registry investigation.
- CAN gateway diagnostic evidence.
- TryHackMe accepted-answer confirmation.
- Final room completion screen.

Do not create artificial screenshots or expose session cookies, passwords, tokens or private keys.

---

## 💼 9. SOC Analyst and Blue Team Relevance

SQ9 is useful for understanding security beyond ordinary web applications.

The challenge connects several areas that can be relevant to security operations:

| Security area | Defensive application |
|---|---|
| Web Application Security | Investigating abnormal application requests |
| Authentication Security | Reviewing session integrity and authentication controls |
| Linux Security | Monitoring privileged service behaviour |
| Network Security | Reviewing traffic across trust boundaries |
| WAF Monitoring | Identifying inconsistent request parsing |
| Database Security | Investigating unexpected database access |
| Embedded Security | Monitoring diagnostic access and ECU communication |
| Incident Response | Correlating evidence across multiple systems |

### Detection opportunities

- Unexpected application file modifications.
- Suspicious web-service child processes.
- Repeated cookie-validation failures.
- Unusual content types and request-body patterns.
- Unexpected access to database files.
- Traffic crossing normally restricted network segments.
- Repeated diagnostic security-access failures.
- Unusual ECU memory-access requests.

---

## 🔒 10. Publication and Disclosure Notice

This documentation distinguishes personal investigation results from externally published research.

The three flag values above are public reference values and have not been presented as personally accepted answers.

Credentials, live session cookies, signing secrets, private keys and other sensitive lab material should never be included in the public repository.

The challenge is intended to be practised in the authorised TryHackMe environment.

Automotive security techniques should be tested only within simulations or explicitly authorised environments.

---

## 🔗 References

- [TryHackMe — SQ9: Dashing Through the CAN-mas](https://tryhackme.com/room/sq9-dashing-through-the-canmas-gffgrw)
- [External SQ9 technical walkthrough — Rewantth Babh Vadlakonda](https://rewantth.dev/blog/aoc-2026-side-quest-9/)
- [TryHackMe — Advent of Cyber 2026](https://tryhackme.com/adventofcyber26/sidequest)
- [Linux Documentation](https://www.kernel.org/doc/)
- [OWASP](https://owasp.org/)
- [ISO — Road vehicles and diagnostics standards](https://www.iso.org/)

---

<p align="center">
  <b>🎄 SQ9 — DASHING THROUGH THE CAN-MAS</b>
  <br />
  120 Points · 3 Flags · 3 Investigation Stages
  <br />
  <b>Investigate carefully. Verify every result. Secure every boundary. 🔐</b>
</p>

<p align="center">
  #TryHackMe #AdventOfCyber2026 #SideQuest9 #CyberSecurity #EthicalHacking #WebSecurity #LinuxSecurity #AutomotiveSecurity #CANBus #UDS #BlueTeam #SOCAnalyst
</p>

# 🎄 SQ9 — Dashing Through the CAN-mas | TryHackMe Advent of Cyber 2026

<p align="center">
  <img src="https://img.shields.io/badge/TryHackMe-SideQuest%209-red?style=for-the-badge&logo=tryhackme" alt="TryHackMe SQ9" />
  <img src="https://img.shields.io/badge/Difficulty-Insane-critical?style=for-the-badge" alt="Insane difficulty" />
  <img src="https://img.shields.io/badge/Category-Boot2Root-blue?style=for-the-badge" alt="Boot2Root" />
  <img src="https://img.shields.io/badge/Status-Completed-success?style=for-the-badge" alt="Completed" />
  <img src="https://img.shields.io/badge/Flags-3%2F3-brightgreen?style=for-the-badge" alt="Three flags completed" />
</p>

<p align="center">
  <b>Three stages. Three flags. One successful journey from a web dashboard to an automotive diagnostic network.</b>
  <br />
  TryHackMe Advent of Cyber 2026 — Cypher Creek SideQuests
</p>

<p align="center">
  <a href="https://tryhackme.com/room/sq9-dashing-through-the-canmas-gffgrw">TryHackMe Room</a> ·
  <a href="https://github.com/arpitkumar28">GitHub</a> ·
  <a href="https://www.linkedin.com/in/arpitkumar0211/">LinkedIn</a> ·
  <a href="https://arpitkumar28.github.io/Advent-of-Cyber-2026/">Live Portfolio</a>
</p>

---

## 📌 1. Room Information

| Field | Details |
|---|---|
| Platform | TryHackMe |
| Event | Advent of Cyber 2026 |
| Series | Cypher Creek SideQuests |
| Room | SQ9 — Dashing Through the CAN-mas |
| Category | Boot2Root |
| Difficulty | Insane |
| Points | 120 |
| Estimated duration | 120 minutes |
| Tasks | 1/1 completed |
| Required flags | 3/3 |
| Room completion | 100% |
| Final status | ✅ Completed |

**TryHackMe Room:** [SQ9 — Dashing Through the CAN-mas](https://tryhackme.com/room/sq9-dashing-through-the-canmas-gffgrw)

---

## 🎯 2. Challenge Overview

Dashing Through the CAN-mas is an advanced cybersecurity challenge set in the fictional Cypher Creek Mountain Operations environment.

The fleet has gone rogue. Snowcats are veering off-trail, GPS logs have disappeared, and an unfamiliar maintenance gateway has appeared in the environment.

The investigation starts with a web-facing operations dashboard and progresses through the fleet registry to an automotive diagnostic gateway.

The challenge combines three major security areas:

1. **PeakBoard** — web application security.
2. **Creek Fleet Registry** — HTTP, WAF and backend security.
3. **CAN Diagnostic Gateway** — automotive and embedded-device security.

The challenge demonstrates how weaknesses across separate systems and trust boundaries can combine into a larger compromise.

**Final result: Successfully completed SQ9 and reached 100% room completion.**

---

## 🏆 3. Completion Achievement

I successfully completed SQ9 — Dashing Through the CAN-mas and reached 100% room completion.

| Achievement | Result |
|---|---|
| Challenge tasks | 1/1 completed |
| Required flags | 3/3 accepted |
| Room completion | 100% |
| Points available | 120 |
| Final status | ✅ Completed |

The TryHackMe room dashboard displayed:

**Room completed: 100%**

This challenge provided practical exposure to web application security, HTTP request handling, Linux security boundaries and automotive diagnostic concepts.

---

## 🌐 4. Technical Learning Areas

The challenge strengthened my understanding of security across three connected environments.

### PeakBoard — Web Application Security

- PHP application security.
- Cookie integrity and request handling.
- HMAC-based message authentication.
- PHP object serialization and deserialization risks.
- Application privilege boundaries.
- Linux service and file-permission security.
- Web application trust boundaries.

### Creek Fleet Registry — HTTP and WAF Security

- HTTP request parsing.
- Content-Type handling.
- Reverse-proxy security.
- Backend application request interpretation.
- Web Application Firewall limitations.
- Flask and Nginx security boundaries.
- Database access protection.

### CAN Diagnostic Gateway — Automotive Security

- Controller Area Network (CAN).
- Electronic Control Units (ECUs).
- Unified Diagnostic Services (UDS).
- ISO-TP communication.
- Diagnostic security access.
- Seed-and-key authentication concepts.
- ECU memory-access restrictions.
- Vehicle network segmentation.

---

## 🧠 5. Skills Developed

| Domain | Skills and concepts |
|---|---|
| Web Security | Application investigation, cookie handling and trust boundaries |
| PHP Security | Serialized objects and deserialization risks |
| Cryptography | HMAC integrity and cryptographic key management |
| HTTP Security | Request parsing and Content-Type validation |
| WAF Security | Reverse-proxy and backend parsing boundaries |
| Linux Security | Service permissions and privilege separation |
| Database Security | Access controls and sensitive data protection |
| Network Security | Routing, segmentation and internal service boundaries |
| Automotive Security | CAN communication and ECU diagnostics |
| Embedded Security | UDS diagnostics and diagnostic access control |
| Security Analysis | Identifying weaknesses across interconnected systems |
| Reporting | Evidence collection and technical documentation |

---

## 🛡️ 6. Defensive Security Takeaways

This challenge reinforced several important security principles.

1. **Avoid unsafe deserialization.** Never deserialize untrusted input into application objects without strict controls. Prefer constrained data formats and validation.

2. **Protect cryptographic secrets.** Use high-entropy keys, secure key storage and robust message authentication.

3. **Apply least privilege.** Web-service accounts should only access the files and services required for their work.

4. **Keep request parsing consistent.** WAFs, reverse proxies and backend applications should interpret requests consistently. Reject ambiguous input.

5. **Protect operational databases.** Restrict file access, separate service identities and monitor unexpected database reads.

6. **Segment vehicle networks.** A compromised web application should not automatically provide unrestricted access to safety-relevant vehicle networks.

7. **Secure diagnostic authentication.** Diagnostic authentication mechanisms should resist prediction and replay.

8. **Restrict ECU memory access.** Authorise only the diagnostic services and memory regions required for a maintenance role.

9. **Monitor diagnostic activity.** Review unusual ECU requests, repeated authentication failures and unexpected traffic crossing network zones.

These lessons are valuable for application security, infrastructure defence, embedded security and SOC investigations.

---

## 📊 7. Final Completion Summary

<p align="center">
  <img src="https://img.shields.io/badge/SQ9-Dashing%20Through%20the%20CAN--mas-red?style=for-the-badge" alt="SQ9 Dashing Through the CAN-mas" />
  <img src="https://img.shields.io/badge/Completion-100%25-brightgreen?style=for-the-badge" alt="100 percent completion" />
  <img src="https://img.shields.io/badge/Flags-3%2F3-success?style=for-the-badge" alt="Three of three flags" />
  <img src="https://img.shields.io/badge/Points-120-purple?style=for-the-badge" alt="120 points" />
</p>

| Milestone | Status |
|---|---|
| PeakBoard stage | ✅ Completed |
| Creek Fleet Registry stage | ✅ Completed |
| CAN Diagnostic Gateway stage | ✅ Completed |
| Required flags | ✅ 3/3 |
| Room completion | ✅ 100% |

**Final Result: 3/3 Flags · 100% Completion · 120 Points**

---

## 💼 8. Paid SQ9 Lab Assistance

### Need help with SQ9 — Dashing Through the CAN-mas?

I offer paid individual lab assistance for learners who want guidance understanding the challenge, web application security, PHP concepts, WAF behaviour and automotive diagnostic security.

| **Detail** | **Information** |
|---|---|
| Lab | SQ9 — Dashing Through the CAN-mas |
| Assistance type | Individual learning guidance |
| Starting price | ₹99 |
| Payment | Contact for details |
| Availability | Contact me |

**Interested in learning support?**

[Connect with me on LinkedIn](https://www.linkedin.com/in/arpitkumar0211/)

You can contact me to discuss availability and assistance details.

*Assistance is intended for educational learning and authorised TryHackMe lab practice.*

---

## 📷 9. Completion Evidence

The following screenshots can be added to document the completed challenge.

**Suggested repository structure:**

```text
screenshots/
├── room-completed.png
├── peakboard-admin.png
├── fleet-registry.png
├── can-diagnostic-gateway.png
└── accepted-answers.png
```

Recommended evidence:

- PeakBoard administrative interface.
- Relevant application investigation results.
- Fleet registry investigation.
- CAN gateway diagnostic evidence.
- TryHackMe accepted-answer confirmation.
- Final room completion screen.

Use genuine screenshots from your actual TryHackMe lab session.

Avoid publishing passwords, session cookies, tokens, private keys or other sensitive lab information.

---

## 🔒 10. Publication and Disclosure Notice

This public write-up showcases the completed challenge and the technical areas explored.

The following information is intentionally not published:

- Actual challenge flag values.
- Credentials and passwords.
- Session cookies and private tokens.
- Private signing material.
- Sensitive terminal output.
- Detailed exploitation commands.
- Answer screenshots containing sensitive information.
- Step-by-step exploitation instructions.

The purpose of this documentation is to demonstrate technical learning, challenge completion and defensive security knowledge.

---

## 🔗 11. References

- [TryHackMe — SQ9: Dashing Through the CAN-mas](https://tryhackme.com/room/sq9-dashing-through-the-canmas-gffgrw)
- [TryHackMe — Advent of Cyber 2026](https://tryhackme.com/adventofcyber26)
- [External SQ9 Technical Reference](https://rewantth.dev/blog/aoc-2026-side-quest-9/)
- [OWASP](https://owasp.org/)
- [Linux Documentation](https://www.kernel.org/doc/)

---

## ⚠️ Disclaimer

This documentation describes an educational cybersecurity challenge completed in the authorised TryHackMe lab environment.

All practice and security testing are intended for authorised environments and educational purposes. Automotive diagnostic concepts should be explored only in simulations or systems for which explicit permission has been granted.

---

<p align="center">
  <b>🎄 SQ9 — DASHING THROUGH THE CAN-MAS: SUCCESSFULLY COMPLETED!</b>
  <br />
  3/3 Flags · 100% Completion · 120 Points
  <br /><br />
  Investigate carefully. Understand every boundary. Improve by securing. 🔐
</p>

<p align="center">
  #TryHackMe #AdventOfCyber2026 #DashingThroughTheCANmas #AutomotiveSecurity #CANBus #UDS #CyberSecurity #EthicalHacking #BlueTeam #SOCAnalyst
</p>

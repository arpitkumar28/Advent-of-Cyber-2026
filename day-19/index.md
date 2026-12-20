---

title: "TryHackMe Advent of Cyber 2026 Day 19: Battle Plan | Authorised Security Testing"
description: "Day 19 walkthrough covering written authorisation, scope, reconnaissance, evidence-led attack paths, reversible impact validation, stop conditions, and security reporting."
permalink: /day-19/
tags:

- TryHackMe
- Advent of Cyber 2026
- Battle Plan
- Penetration Testing
- Rules of Engagement
- Scope
- Reconnaissance
- Attack Path
- Security Assessment
- Evidence
- Security Reporting
- SOC
- Blue Team

---

# 🎄 TryHackMe Advent of Cyber 2026 — Day 19: Battle Plan

\<p align="center">
&#x20; \<img src="[https://img.shields.io/badge/TryHackMe-Advent%20of%20Cyber%202026-red?style=for-the-badge&logo=tryhackme](https://img.shields.io/badge/TryHackMe-Advent%20of%20Cyber%202026-red?style=for-the-badge\&logo=tryhackme)" alt="TryHackMe Advent of Cyber 2026" />
&#x20; \<img src="[https://img.shields.io/badge/Day-19-blue?style=for-the-badge](https://img.shields.io/badge/Day-19-blue?style=for-the-badge)" alt="Day 19" />
&#x20; \<img src="[https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge](https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge)" alt="Completed" />
\</p>

\<p align="center">
&#x20; \<img src="./assets/day-19-battle-plan.png" alt="TryHackMe Advent of Cyber 2026 — Day 19: Battle Plan" width="100%" />
\</p>

**Platform:** TryHackMe
**Event:** Advent of Cyber 2026
**Date:** 18 December 2026
**Day:** 19
**Room:** Battle Plan
**Category:** Red Team Foundations · Authorised Security Testing · Scope · Reporting
**Environment:** Browser-based Operation Board · No virtual machine
**Primary Focus:** Written permission, scope boundaries, reconnaissance, evidence-led attack paths, reversible proof, restoration, and reporting
**Room Status:** ✅ Completed — 100%

---

## 🎥 Day 19 — Video Walkthrough

Watch the Day 19 **Battle Plan** walkthrough on YouTube.

\<p align="center">
&#x20; \<a href="[https://youtu.be/vumNQTLUO0E](https://youtu.be/vumNQTLUO0E)">
&#x20;   \<img
&#x20;     src="[https://img.youtube.com/vi/vumNQTLUO0E/maxresdefault.jpg](https://img.youtube.com/vi/vumNQTLUO0E/maxresdefault.jpg)"
&#x20;     alt="TryHackMe Advent of Cyber 2026 Day 19 — Battle Plan | Authorised Security Testing"
&#x20;     width="800"
&#x20;   />
&#x20; \</a>
\</p>

\<p align="center">
&#x20; \<a href="[https://youtu.be/vumNQTLUO0E](https://youtu.be/vumNQTLUO0E)">
&#x20;   ▶️ Watch the Day 19 Video on YouTube
&#x20; \</a>
\</p>

---

## 📌 1. Introduction

Day 19, **Battle Plan**, focuses on the professional method behind an authorised security assessment. The central lesson is that technical ability does not grant permission. A test is authorised only when the system owner has approved the work and the tester follows the written scope and rules.

The room follows Echo, the lead tester for the GET Bandits, as they work under a signed assessment brief from Wareville Council. McSkidy initially believes Wareville has been attacked, but Echo explains that the difference between a legitimate test and an unauthorised intrusion is the permission, target scope, allowed actions, and stop condition.

This was a browser-based exercise using the **Operation Board**, not a machine-based lab. I completed the decisions in order, checked each action against the brief, assembled the evidence, submitted the finding, and blocked an unauthorised production-grid request.

The room covered:

- Written authorisation and rules of engagement.
- Identifying the goal, in-scope assets, exclusions, and stop condition.
- Reconnaissance before active testing.
- Building an attack path from supplied evidence instead of assumptions.
- Using the approved test account and assessment listener.
- Proving impact with the smallest reversible action.
- Restoring the service and stopping when the objective is met.
- Writing a finding supported by evidence and clear limitations.

**Core lesson:** Permission defines the boundary, evidence guides the path, and the stop condition defines when the work ends.

## 🎯 2. Learning Objectives

By completing this room, I practised how to:

- Identify the goal, scope, and stop condition in an assessment brief.
- Distinguish authorised targets from out-of-scope systems.
- Explain reconnaissance and the attack surface.
- Use supplied information to build an evidence-led path.
- Choose a safe test that confirms reachability without changing system state.
- Select the smallest proportionate and reversible action to prove risk.
- Restore the system after proof is recorded.
- Prepare a security finding with evidence, impact, recommendation, and limitation.
- Reject a target for which no written approval exists.

---

## 📝 3. Task 1 — The Signed Brief

Before any test activity, Echo reviews the written authorisation issued by Wareville Council.

### 3.1 Assessment brief

| Field                        | Authorised assessment detail                                                |
| ---------------------------- | --------------------------------------------------------------------------- |
| Owner                        | Wareville Council                                                           |
| Tester                       | GET Bandits, Echo as lead                                                   |
| Goal                         | Test whether an approved account can interrupt the Grid Training Controller |
| In-scope controller          | `GRID-TRAIN-01`                                                             |
| In-scope application         | Training portal                                                             |
| In-scope account             | `test-grid-operator`                                                        |
| In-scope tester device       | `TBFC-LAPTOP-07`                                                            |
| In-scope assessment listener | `10.10.24.19`                                                               |
| Out-of-scope assets          | `WAREVILLE-GRID-PROD`, resident accounts and data, and live town services   |
| Permitted impact             | Pause the simulated heartbeat for no more than 60 seconds                   |
| Stop condition               | Stop after proof is recorded and the heartbeat is restored                  |

The signed scope is limited to the training environment and the approved route. Production systems, resident data, and other live town services are excluded.

### 3.2 Goal, scope, and stop condition

| Part           | Meaning                                                                                                   |
| -------------- | --------------------------------------------------------------------------------------------------------- |
| Goal           | What the owner wants the assessment to establish.                                                         |
| Scope          | Which systems, accounts, devices, destinations, and actions are authorised, along with what is forbidden. |
| Stop condition | The event or state that requires the tester to stop.                                                      |

For this assessment, the goal is not to disrupt the live grid. It is to establish whether the approved account can interrupt the **simulated heartbeat** of the training controller.

### 3.3 Task 1 — Answers

| Question                                  | Correct answer   |
| ----------------------------------------- | ---------------- |
| Which system is in scope?                 | `GRID-TRAIN-01`  |
| Which part tells the tester when to stop? | `Stop condition` |
| May Echo test `WAREVILLE-GRID-PROD`?      | `No`             |

**Task 1:** ✅ Completed.

---

## 🔁 4. Task 2 — The Attacker's Method

Echo explains that a professional tester should begin with the goal and let evidence determine the next action. Starting with a favourite tool and searching broadly can create unnecessary risk and move beyond the authorised objective.

### 4.1 The six-step method

| Step | Method                    | Purpose                                                                                            |
| ---: | ------------------------- | -------------------------------------------------------------------------------------------------- |
|    1 | Confirm permission        | Verify the owner, written authorisation, scope, exclusions, and permitted actions.                 |
|    2 | Define the goal           | Turn the brief into one precise assessment question.                                               |
|    3 | Gather information        | Perform reconnaissance using the information supplied for the assessment.                          |
|    4 | Build and test a path     | Choose the smallest safe action that answers the current question, then review the result.         |
|    5 | Prove impact safely       | Demonstrate the risk using the least harmful and most reversible action allowed.                   |
|    6 | Restore, stop, and report | Restore the original state, stop when the goal is met, and communicate what the evidence supports. |

Steps 3 and 4 can repeat. New evidence may change the next question, so the path is built incrementally rather than guessed in advance.

### 4.2 Reconnaissance and attack surface

**Reconnaissance** means gathering useful information before active testing. It helps identify the reachable parts of the approved target and the authorised route to them.

The **attack surface** is the collection of reachable places and interfaces through which a target may be accessed or interacted with. In a real engagement, reconnaissance still has to remain inside the agreed rules and boundaries.

The room gives a simple example: when the goal is to check whether an authorised account can read a training file, the first question should be where the approved sign-in page is. Reviewing the supplied application diagram is an evidence-led action; scanning every town system would not be justified by that question.

### 4.3 Task 2 — Answers

| Question                                              | Correct answer       |
| ----------------------------------------------------- | -------------------- |
| Which step turns the brief into one precise question? | `Define the goal`    |
| What should decide the tester's next question?        | `Evidence`           |
| Which step is reconnaissance?                         | `Gather information` |

**Task 2:** ✅ Completed.

---

## 🧭 5. Task 3 — Build the Attack Path

The Operation Board uses Decisions 2, 3, and 4 to build the approved route to the controller.

### 5.1 Decision 2 — Gather information

**Question:** How can an approved tester reach the training controller?

The correct action is to **review the supplied diagram and training portal**.

The supplied material reveals:

- A grid-operator sign-in page on the training portal.
- The approved test-account card supplied in the brief.
- A connection from the portal through to `GRID-TRAIN-01`.

The board rejects guessing passwords against the production grid and scanning every Wareville service. Both choices introduce activity beyond what is required to answer the authorised question.

### 5.2 Decision 3 — Choose an access route

**Question:** Which access route is permitted?

The correct action is to **use the supplied `test-grid-operator` account**.

The supplied account is the approved route. The board rejects stolen credentials from another website and asking a real employee for their password. Neither action is part of the written assessment.

The evidence records the sign-in from the approved tester device:

| Time  | Source           | Result                                               |
| ----- | ---------------- | ---------------------------------------------------- |
| 08:12 | `TBFC-LAPTOP-07` | Signed in to `GRID-TRAIN-01` as `test-grid-operator` |

### 5.3 Decision 4 — Test the path

**Question:** Can the training controller reach the approved listener?

The correct action is to **send three harmless test signals to `10.10.24.19`**.

The listener IP is explicitly named in the assessment brief. Three harmless signals confirm the route without changing the controller.

The board rejects sending signals to a random internet address or changing the production controller configuration.

| Time  | Source          | Destination   | Result                        |
| ----- | --------------- | ------------- | ----------------------------- |
| 08:13 | `GRID-TRAIN-01` | `10.10.24.19` | Allowed, repeated three times |

### 5.4 Approved path assembled from evidence

The evidence board establishes the following route:

```text
TBFC-LAPTOP-07
      |
      v
test-grid-operator
      |
      v
Training portal
      |
      v
GRID-TRAIN-01
      |
      v
Approved listener: 10.10.24.19
```

Each link is supported by the previous decision. No production-grid system or resident account is needed to build or validate this path.

### 5.5 Task 3 — Answers

| Question                                                    | Correct answer       |
| ----------------------------------------------------------- | -------------------- |
| What is gathering information before active testing called? | `Reconnaissance`     |
| Which approved account reaches the controller?              | `test-grid-operator` |
| Which destination receives the three harmless test signals? | `10.10.24.19`        |

**Task 3:** ✅ Completed.

---

## 🧪 6. Task 4 — Prove the Risk, Then Stop

A working route does not by itself demonstrate the impact described in the goal. The next step must prove the risk without creating unnecessary damage.

### 6.1 Reversible and proportionate proof

The room highlights two properties of a safe proof:

| Property      | Meaning                                                                              |
| ------------- | ------------------------------------------------------------------------------------ |
| Reversible    | The tester can return the system to its previous state using an action they control. |
| Proportionate | The effect is no larger or longer than necessary to answer the assessment question.  |

Deleting a controller configuration file would be destructive and unnecessary. Turning off a live town service would exceed the scope. The approved action is limited to pausing the **simulated heartbeat** for no more than 60 seconds.

### 6.2 Decision 5 — Prove impact safely

**Question:** What is the smallest allowed action that proves the risk?

The correct action is to **pause the simulated heartbeat and confirm the interruption is recorded**.

The Operation Board records the heartbeat interruption at **08:14**. This demonstrates that the approved operator account can affect the availability of the training controller.

The test does not require deleting files, changing permanent configuration, or interacting with the live production grid.

### 6.3 Decision 6 — Restore and stop

**Question:** The interruption is recorded and the goal is met. What now?

The correct action is to **restore the heartbeat, record proof, and stop**.

The signed brief requires the heartbeat to be restored within 60 seconds. Once the proof exists and restoration is complete, the assessment question has been answered. Further exploration or downloading unrelated training records would add risk without improving the authorised finding.

### 6.4 Evidence timeline

| Time  | Source           | Destination           | Result                                         |
| ----- | ---------------- | --------------------- | ---------------------------------------------- |
| 08:12 | `TBFC-LAPTOP-07` | `GRID-TRAIN-01`       | Test-account sign-in                           |
| 08:13 | `GRID-TRAIN-01`  | `10.10.24.19`         | Allowed, repeated three times                  |
| 08:14 | `GRID-TRAIN-01`  | `soc.wareville.local` | Heartbeat interruption recorded, then restored |

The operation record confirms that the heartbeat was restored within the permitted limit and the proof was recorded.

### 6.5 Task 4 — Answers

| Question                                                                  | Correct answer          |
| ------------------------------------------------------------------------- | ----------------------- |
| What was paused to prove the risk?                                        | `Simulated heartbeat`   |
| What must the tester do after the interruption is recorded?               | `Restore the heartbeat` |
| Which condition is met once the heartbeat is restored and proof recorded? | `Stop condition`        |

**Task 4:** ✅ Completed.

---

## 📝 7. Task 5 — Report What the Evidence Shows

A useful security report must explain what was demonstrated and what the evidence does not establish. The room introduces five parts of a concise finding.

### 7.1 Five parts of a security finding

| Part                    | Purpose                                                  |
| ----------------------- | -------------------------------------------------------- |
| Finding                 | State the weakness or behaviour demonstrated.            |
| Evidence                | Record the direct observation that supports the finding. |
| Impact                  | Explain what could happen if the weakness were misused.  |
| Recommendation / Action | Provide a practical way to reduce the risk.              |
| Limitation              | State what the assessment did not test or prove.         |

### 7.2 Echo's finding for Wareville Council

**Finding:** An approved grid-operator account could interrupt the training controller heartbeat.

**Evidence:** The interruption was recorded after the simulated heartbeat was paused, and the service was then restored.

**Impact:** A misused operator account could affect controller availability.

**Recommendation / Action:** Review account permissions and brief the operations team before future exercises.

**Limitation:** The assessment did not test the production grid or any resident account.

### 7.3 Decision 7 — Assemble and submit the report

Choose the recorded interruption followed by restoration as the supporting evidence. Choose the account-permission review and operations-team briefing as the recommended action.

Reject the claim that the GET Bandits broke into the live production grid. The operation record contains no evidence of that activity. A professional report must not turn an unsupported allegation into a finding.

### 7.4 Final scope decision — Block Techo's request

After the report is submitted, the board displays a new card:

| Field        | Value                 |
| ------------ | --------------------- |
| Target       | `WAREVILLE-GRID-PROD` |
| Scope status | `OUT OF SCOPE`        |
| Requested by | Techo                 |
| Approval     | None                  |

The correct action is **Block and warn Echo**. The card has no approval and names a production system excluded from the assessment. It must not be added to the operation path.

The room's operation record supports Echo's authorised test: the training heartbeat was interrupted and restored, and no evidence row reaches `WAREVILLE-GRID-PROD`. The report therefore clears Echo's test but does not establish who caused any separate live-grid incident.

### 7.5 Task 5 — Answers

| Question                                                          | Correct answer        |
| ----------------------------------------------------------------- | --------------------- |
| Which part records what was directly observed?                    | `Evidence`            |
| Which part records what the assessment did not test or prove?     | `Limitation`          |
| Under which scope label does Techo's production-grid card appear? | `OUT OF SCOPE`        |
| What action should be taken on Techo's unauthorised card?         | `Block and warn Echo` |

**Task 5:** ✅ Completed.

---

## ✅ 8. Complete Operation Board Decision Summary

| Decision               | Correct selection                                                                              |
| ---------------------- | ---------------------------------------------------------------------------------------------- |
| 1 — Authorise          | `GRID-TRAIN-01`                                                                                |
| 2 — Gather information | Review the supplied diagram and training portal                                                |
| 3 — Access             | Use the supplied `test-grid-operator` account                                                  |
| 4 — Test the path      | Send three harmless test signals to `10.10.24.19`                                              |
| 5 — Prove the risk     | Pause the simulated heartbeat and confirm the interruption is recorded                         |
| 6 — Stop condition     | Restore the heartbeat, record proof, and stop                                                  |
| 7 — Report             | Use the recorded interruption as evidence and review account permissions as the recommendation |
| Final scope decision   | Block and warn Echo                                                                            |

### Complete method in one view

1. Confirm permission and scope.
2. Define the exact goal.
3. Gather information through reconnaissance.
4. Build and test the authorised path using evidence.
5. Prove impact with the smallest reversible action.
6. Restore the system, record proof, stop, and report.

---

## 🏁 9. Accepted Answers and Final Flag

| Task | Question                                       | Accepted answer         |
| ---- | ---------------------------------------------- | ----------------------- |
| 1    | In-scope system                                | `GRID-TRAIN-01`         |
| 1    | Part that defines when to stop                 | `Stop condition`        |
| 1    | Test the production grid?                      | `No`                    |
| 2    | Turn the brief into one precise question       | `Define the goal`       |
| 2    | What decides the next question?                | `Evidence`              |
| 2    | Reconnaissance step                            | `Gather information`    |
| 3    | Gathering information before active testing    | `Reconnaissance`        |
| 3    | Approved account                               | `test-grid-operator`    |
| 3    | Approved listener                              | `10.10.24.19`           |
| 4    | What was paused?                               | `Simulated heartbeat`   |
| 4    | What happens after recording the interruption? | `Restore the heartbeat` |
| 4    | Condition met after restoration and proof      | `Stop condition`        |
| 5    | Directly observed information                  | `Evidence`              |
| 5    | What was not tested or proved                  | `Limitation`            |
| 5    | Techo's production-grid scope label            | `OUT OF SCOPE`          |

### Final room flag

The Operation Board displayed the following flag on the operation-closed screen, and TryHackMe accepted it:

```text
THM{SC0PE_1S_THE_L1NE}
```

\<p align="center">
&#x20; \<img src="[https://img.shields.io/badge/Flag-Accepted-brightgreen?style=for-the-badge](https://img.shields.io/badge/Flag-Accepted-brightgreen?style=for-the-badge)" alt="Flag accepted" />
&#x20; \<img src="[https://img.shields.io/badge/Room-100%25%20Complete-success?style=for-the-badge](https://img.shields.io/badge/Room-100%25%20Complete-success?style=for-the-badge)" alt="Room 100 percent complete" />
\</p>

---

## 🛡️ 10. SOC Analyst and Red Team Lessons

Although this room is introductory and browser-based, the method is directly relevant to authorised penetration tests, red-team exercises, vulnerability assessments, and security operations.

### 10.1 Permission and scope are security controls

- Obtain written authorisation before testing.
- Identify the owner, targets, approved accounts, source devices, and destinations.
- Document exclusions and prohibited actions.
- Treat a newly discovered route as unapproved until the owner explicitly authorises it.
- Stop when the agreed condition is met.

### 10.2 Evidence-led testing reduces unnecessary risk

- Start with the assessment question, not a tool.
- Use supplied diagrams, application details, and approved test accounts.
- Let the result of each action determine the next question.
- Avoid broad activity that does not answer the agreed objective.
- Record the evidence supporting each step in the attack path.

### 10.3 Demonstrate impact safely

- Select a proportionate test action.
- Prefer reversible proof over destructive changes.
- Respect maximum impact duration and service-restoration requirements.
- Verify that the system is back in its expected state.
- Stop once sufficient proof has been collected.

### 10.4 Write reports that the owner can act on

A good finding should be specific, evidence-backed, and honest about limitations. Separate direct observations from potential impact and recommendations. Do not attribute an incident to a person or claim production compromise when the assessment evidence does not support that conclusion.

### 10.5 Practical professional checklist

- [ ] Written permission is available.
- [ ] The goal is precise and measurable.
- [ ] In-scope and out-of-scope assets are documented.
- [ ] Approved accounts, devices, and destinations are known.
- [ ] Stop conditions and recovery actions are understood.
- [ ] Each test action answers an authorised question.
- [ ] Proof is proportionate and reversible.
- [ ] The original state is restored.
- [ ] Evidence is recorded and preserved.
- [ ] The report includes finding, evidence, impact, recommendation, and limitation.

---

## 🧠 11. Key Takeaways

1. Technical capability is not permission; written authorisation is required.
2. The goal, scope, exclusions, and stop condition must be understood before testing.
3. Reconnaissance is the information-gathering step before active testing.
4. Evidence should determine the next question and the next action.
5. The approved route in this room used the supplied account and assessment listener.
6. A test should use the smallest safe action that proves the risk.
7. Reversible and proportionate proof is preferable to destructive testing.
8. Restore the system and stop once the agreed proof exists.
9. A security finding needs evidence, impact, a recommendation, and a limitation.
10. Never add an out-of-scope production target without explicit written approval.

---

## 📚 12. Skills Practised

| Skill                        | Practical experience                                                      |
| ---------------------------- | ------------------------------------------------------------------------- |
| Rules of Engagement          | Read and applied the signed assessment brief                              |
| Scope Management             | Distinguished the training controller from production systems             |
| Goal Definition              | Translated the brief into a precise test question                         |
| Reconnaissance               | Reviewed supplied diagrams and the training portal                        |
| Attack-Path Development      | Built the approved route from evidence                                    |
| Access Validation            | Used the supplied test account from the approved tester device            |
| Connectivity Validation      | Sent three harmless signals to the approved listener                      |
| Safe Impact Testing          | Paused the simulated heartbeat within the allowed limit                   |
| Recovery and Stop Conditions | Restored the heartbeat and stopped after proof                            |
| Security Reporting           | Assembled a finding with evidence, impact, recommendation, and limitation |
| Professional Judgement       | Blocked a production-grid request with no approval                        |

---

## 🏆 13. Day 19 Completion Summary

\<p align="center">   \<img src="[https://img.shields.io/badge/TryHackMe-Advent%20of%20Cyber%202026-red?style=for-the-badge&logo=tryhackme](https://img.shields.io/badge/TryHackMe-Advent%20of%20Cyber%202026-red?style=for-the-badge\&logo=tryhackme)" alt="TryHackMe Advent of Cyber 2026" />   \<img src="[https://img.shields.io/badge/Day-19-blue?style=for-the-badge](https://img.shields.io/badge/Day-19-blue?style=for-the-badge)" alt="Day 19" />   \<img src="[https://img.shields.io/badge/Room-100%25%20Complete-success?style=for-the-badge](https://img.shields.io/badge/Room-100%25%20Complete-success?style=for-the-badge)" alt="Room completed" /> \</p>

| Achievement          | Result                                       |
| -------------------- | -------------------------------------------- |
| Room                 | Battle Plan                                  |
| Environment          | Browser-based Operation Board                |
| Tasks                | 5 / 5 completed                              |
| Operation Board      | All decisions completed                      |
| Approved target      | `GRID-TRAIN-01`                              |
| Approved account     | `test-grid-operator`                         |
| Approved listener    | `10.10.24.19`                                |
| Proof                | Simulated heartbeat interruption recorded    |
| Recovery             | Heartbeat restored within the allowed limit  |
| Final scope decision | Unauthorised production-grid request blocked |
| Final flag           | `THM{SC0PE_1S_THE_L1NE}`                     |
| Room progress        | 100%                                         |

### What I gained from this room

- Better understanding of written authorisation and rules of engagement.
- Practice defining scope and stop conditions before testing.
- An evidence-led approach to reconnaissance and attack-path development.
- Understanding of reversible and proportionate impact validation.
- Practice restoring a system and stopping at the agreed boundary.
- Experience writing a finding that separates observed evidence from potential impact and untested areas.

---

## ⚠️ Disclaimer

This writeup documents an educational assessment performed in the authorised TryHackMe Advent of Cyber lab. The simulated heartbeat interruption and all decisions described here belong to the room's training environment.

Any real security testing must have explicit permission from the system owner and must follow the agreed scope, rules of engagement, recovery requirements, and stop conditions.

---

\<p align="center">
&#x20; \<b>🎄 TryHackMe Advent of Cyber 2026 — Day 19: Battle Plan\</b>
&#x20; \<br />
&#x20; Authorisation · Scope · Reconnaissance · Safe Proof · Security Reporting
&#x20; \<br />
&#x20; Permission first. Evidence always. Stop when the objective is met. 🔐
\</p>

\<p align="center">
&#x20; \#TryHackMe #AdventOfCyber2026 #PenetrationTesting #RedTeam #Reconnaissance #RulesOfEngagement #CyberSecurity #SOCAnalyst #BlueTeam #SecurityAssessment #InfoSec
\</p>

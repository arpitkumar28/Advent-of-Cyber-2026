---
title: "Day 13: SOC Triage and SIEM Investigation"
description: "Use SIEM events, network and host context, and alert triage to investigate a blackout and produce a defensible SOC hand-off."
permalink: /day-13/
tags:
  - "TryHackMe"
  - "Advent of Cyber 2026"
  - "SOC"
  - "SIEM"
  - "Incident Response"
  - "Blue Team"
---

# Day 13: SOC Triage and SIEM Investigation

## Learning focus

This challenge shows why an alert is not automatically an incident finding. The learning objective is to correlate events, compare activity with approved destinations and document a hand-off that preserves uncertainty.

> **Platform:** TryHackMe  
> **Event:** Advent of Cyber 2026  
> **Day:** 13  
> **Room:** Neighbourhood Watch  
> **Status:** Completed — 100%  
> **Topics:** SOC Fundamentals, SIEM, Log Collection, Host Logs, Network Logs, Alert Triage, Incident Investigation, Security Hand-offs

---

## 1. Introduction

Day 13 introduces the fundamentals of a Security Operations Centre (SOC) through the fictional town of Wareville.

When the town experiences a blackout, McSkidy's SOC remains operational. The analyst must investigate records collected from different devices, understand the SIEM alerts, identify suspicious network activity and prepare a hand-off for the next analyst.

The main lesson is that an alert is not automatically a confirmed security incident. A SOC analyst must investigate the available evidence, compare it with expected activity and make an appropriate decision.

## 2. Learning Objectives

- Understand the role of a Security Operations Centre.
- Explain how a Security Information and Event Management (SIEM) system works.
- Understand host and network log sources.
- Differentiate between events, logs, alerts and incidents.
- Identify source and destination in network records.
- Investigate alerts using timelines and supporting context.
- Identify suspicious connections.
- Decide when an alert should be escalated.
- Write an accurate SOC analyst hand-off.

---

## 3. Task 1 — The Town Goes Dark

### 3.1 Watching a Network

A network connects devices so that they can exchange information.

A network connection record contains two important fields:

- **Source:** The device that started the connection.
- **Destination:** The system the connection was going to.

The firewall checks the connection against its rules.

- **Allowed:** The connection was permitted.
- **Blocked:** The connection was stopped by a firewall rule.

### 3.2 Normal Connection Record

The first record in Wareville Watch showed:

| Field | Value |
|---|---|
| Time | 08:02 |
| Source | SCHOOL-LAPTOP-03 |
| Destination | school.wareville.local |
| Action | Allowed |

This indicates that the school laptop connected to the school website and the connection was permitted.

### 3.3 Accepted Answers

| Question | Answer |
|---|---|
| Which device started the normal connection? | `SCHOOL-LAPTOP-03` |
| Where was the connection going? | `school.wareville.local` |

**Status:** Completed.

---

## 4. Task 2 — How a SIEM Works

### 4.1 What Is a SIEM?

SIEM stands for **Security Information and Event Management**.

A SIEM platform collects logs from different devices across a network, brings the records together, applies detection rules and generates alerts for security analysts to investigate.

Instead of checking every device individually, a SOC analyst can monitor information from one central platform.

### 4.2 Host Log Sources

Host sources are the devices themselves, such as:

- Laptops.
- Workstations.
- Servers.
- Database systems.
- Grid controllers.

Examples from the room:

- SCHOOL-LAPTOP-03
- BANK-SERVER-01
- TBFC-LAPTOP-07
- HOSPITAL-WS-02
- GRID-TRAIN-01

Host logs record activities occurring on individual systems.

### 4.3 Network Log Sources

Network sources monitor communications and traffic between devices.

Examples include:

- Firewalls.
- Proxies.
- DNS servers.

TOWN-DNS-01 is an example of a network source.

Network logs help analysts understand which systems communicated and where traffic was directed.

### 4.4 How Log Collection Works

A small agent or forwarder on a device sends its logs to the central SIEM.

The SIEM performs the following functions:

1. Collects records from different devices.
2. Normalises records into a common format.
3. Stores logs centrally.
4. Correlates related events.
5. Applies detection rules.
6. Generates alerts when suspicious patterns are detected.

The process of gathering logs into the SIEM is called **log collection or ingestion**.

### 4.5 Detection Rules

Detection rules describe activity that requires attention.

Examples include:

- Repeated failed login attempts.
- Access to sensitive systems.
- Connections to unapproved destinations.
- Unusual activity on critical infrastructure.

When a rule matches collected activity, the SIEM raises an alert for an analyst.

### 4.6 Accepted Answers

| Question | Answer |
|---|---|
| What platform collects logs and applies detection rules? | `SIEM` |
| Logs from a laptop or server are which kind? | `host` |
| What does a SIEM apply to collected logs? | `detection rules` |
| What is a stored record of one or more events? | `log` |

**Status:** Completed.

---

## 5. Task 3 — From Events to Alerts

### 5.1 Event, Log, Alert and Incident

The room explains four important SOC terms.

| Term | Meaning |
|---|---|
| Event | A single activity that happened on a device or network. |
| Log | A stored record of one or more events. |
| Alert | A signal raised when a detection rule identifies activity worth checking. |
| Incident | A confirmed security problem that requires handling. |

The progression is:

**Events → Logs → Detection Rules → Alerts → Analyst Investigation → Incident or Closed Case**

An alert is a question, not a verdict. Investigation and supporting evidence determine whether it represents an actual security incident.

### 5.2 Investigating the Generator Alert

The SIEM raised an alert:

| Field | Value |
|---|---|
| Time | 08:05 |
| Source | MCSKIDY-SOC |
| Destination | HOUSE-GENERATOR |
| Alert | Generator controller accessed |

The alert appeared suspicious at first, but the maintenance schedule provided important context.

The schedule showed:

```text
Daily generator status check: 08:05
```

The timing, source and destination matched the planned activity.

The alert was therefore classified as expected activity and closed with a documented reason.

### 5.3 Why Context Matters

The alert was correctly generated because a detection rule matched activity worth reviewing.

However, supporting context showed that the activity was routine.

This demonstrates why analysts should:

- Review the alert.
- Check the timeline.
- Compare the activity with approved schedules.
- Examine supporting records.
- Document why an alert is closed or escalated.

### 5.4 Accepted Answers

| Question | Answer |
|---|---|
| Before a detection rule matches it, what is the generator access called? | `event` |
| Which context showed the generator alert was expected? | `maintenance schedule` |
| Does an alert alone confirm an incident? | `No` |

**Status:** Completed.

---

## 6. Task 4 — Investigating the Blackout

### 6.1 The Grid Controller Alert

The SIEM raised a critical alert:

| Field | Value |
|---|---|
| Alert | Grid controller heartbeat lost |
| Asset | GRID-TRAIN-01 |
| Raised | 08:15 |

A heartbeat is a small, regular message sent by a device to indicate that it is still online.

The missing heartbeat indicated that the grid controller had stopped reporting, but it did not explain why.

### 6.2 Investigating the Timeline

The analyst reviewed records from 08:11 to 08:14.

| Time | Source | Destination | Result |
|---|---|---|---|
| 08:11 | GRID-TRAIN-01 | updates.wareville.local | Allowed |
| 08:12 | TBFC-LAPTOP-07 | GRID-TRAIN-01 | Test account sign-in |
| 08:13 | GRID-TRAIN-01 | 10.10.24.19 | Allowed, repeated three times |
| 08:14 | GRID-TRAIN-01 | soc.wareville.local | Controller heartbeat stopped |

### 6.3 Compare With Approved Destinations

The grid controller was approved to communicate with:

```text
updates.wareville.local
soc.wareville.local
```

The 08:11 update connection was expected because it used an approved destination.

The 08:12 test account sign-in was useful investigation context. However, it did not establish who was using the laptop or prove that the account caused the activity.

The 08:13 connection was different.

The controller contacted:

```text
10.10.24.19
```

This destination was not present on the approved list.

The same connection was made three times. One minute later, the controller stopped sending its heartbeat.

This sequence was the strongest evidence requiring further investigation.

### 6.4 Pin the Supporting Evidence

Four records were pinned in Wareville Watch:

1. 08:11 — Known update check.
2. 08:12 — Unexpected test account sign-in source.
3. 08:13 — Repeated connections to an unapproved destination.
4. 08:14 — Controller stopped reporting.

### 6.5 Choose the Correct Response

There were three possible decisions:

- Close the alert.
- Declare a confirmed attack.
- Escalate for investigation.

The correct decision was:

**Escalate for investigation.**

Closing the alert would discard an important lead. Declaring a confirmed attack would go beyond what the available evidence proves.

The SOC analyst should preserve the evidence and escalate the case.

### 6.6 Accepted Answers

| Question | Answer |
|---|---|
| Which destination was not approved for GRID-TRAIN-01? | `10.10.24.19` |
| What happened immediately after the repeated connections? | Controller stopped sending its heartbeat |
| What should McSkidy do with the alert? | Escalate for investigation |

**Status:** Completed.

---

## 7. Task 5 — From Lead to Hand-off

### 7.1 What Is a SOC Hand-off?

A hand-off is a short investigation note that allows the next analyst or shift to continue working on a case without repeating the investigation.

A good hand-off clearly separates:

- Observed evidence.
- Conclusions supported by the evidence.
- Questions that still need investigation.
- The next recommended action.

An analyst should not guess who caused an activity or claim a cause that has not been established.

### 7.2 Build the Hand-off

The case details were:

**Case:** W-1315

| Field | Correct selection |
|---|---|
| Affected asset | GRID-TRAIN-01 |
| Useful observation | It contacted an unapproved destination three times before its heartbeat stopped |
| Next action | Escalate for further investigation |

### 7.3 Why Attribution Was Not Included

The available records did not establish:

- Who made the connection.
- How the connection was made.
- What information travelled across it.
- Whether other systems were affected.
- Whether the activity caused the wider town blackout.

Therefore, the hand-off should not name an attacker or claim that the activity caused the blackout.

### 7.4 Accepted Answers

| Question | Answer |
|---|---|
| Is the grid activity a confirmed incident or still a lead? | `lead` |
| Should the hand-off name who caused the activity? | `No` |
| What is the case-closed flag? | See below |

### 7.5 Challenge Flag

```text
THM{EV1DENCE_B4_CL41MS}
```

**Status:** Accepted by TryHackMe.

---

## 8. Complete Answer Summary

| Task | Question | Accepted answer |
|---|---|---|
| Task 1 | Device that started the connection | `SCHOOL-LAPTOP-03` |
| Task 1 | Connection destination | `school.wareville.local` |
| Task 2 | Central log collection platform | `SIEM` |
| Task 2 | Laptop/server log source | `host` |
| Task 2 | What SIEM applies | `detection rules` |
| Task 2 | Stored record of events | `log` |
| Task 3 | Single activity before a detection rule matches | `event` |
| Task 3 | Expected generator activity context | `maintenance schedule` |
| Task 3 | Does an alert confirm an incident? | `No` |
| Task 4 | Unapproved destination | `10.10.24.19` |
| Task 4 | Activity after repeated connections | Controller stopped sending its heartbeat |
| Task 4 | Recommended action | Escalate for investigation |
| Task 5 | Confirmed incident or lead | `lead` |
| Task 5 | Name the person responsible? | `No` |
| Task 5 | Challenge flag | `THM{EV1DENCE_B4_CL41MS}` |

**Room Status:** Completed — 100%.

---

## 9. Key Takeaways

- A SOC monitors, detects, investigates and responds to potential security threats.
- A SIEM centrally collects and correlates logs from multiple sources.
- Host logs and network logs provide different but complementary information.
- Events, logs, alerts and incidents represent different stages of security monitoring.
- Detection rules generate alerts for analyst review.
- Supporting context can distinguish expected activity from suspicious behaviour.
- A heartbeat can help a monitoring system determine whether a device is still online.
- An unapproved destination and a subsequent loss of heartbeat can form an important investigation lead.
- An analyst should escalate suspicious activity when evidence warrants further investigation.
- A professional hand-off must separate observed facts from assumptions.
- Do not claim an attacker or root cause without supporting evidence.

---

## 10. Advent of Cyber 2026 Progress

- [x] Day 01 — Who's Home?
- [x] Day 02 — Key Under the Mat
- [x] Day 03 — Gone Phishing
- [x] Day 04 — /home Alone
- [x] Day 05 — Open House
- [x] Day 06 — hLLM Alone
- [x] Day 07 — Home (Page) Alone
- [x] Day 08 — Behind Every Door
- [x] Day 09 — Next Door Neighbour
- [x] Day 10 — Let Myself In
- [x] Day 11 — Say the Magic Words
- [x] Day 12 — Last Cookie Standing
- [x] Day 13 — Neighbourhood Watch
- [ ] Day 14–24 — Upcoming

**Overall Progress: 13/24 challenges completed (54.2%).**

---

**My takeaway:** A good SOC analyst does not simply react to alerts. They investigate the evidence, understand the context, make careful decisions and communicate clearly with the next analyst.

*Personal learning notes from TryHackMe Advent of Cyber 2026 — Neighbourhood Watch.*

#TryHackMe #AdventOfCyber2026 #SOCAnalyst #SIEM #BlueTeam #CyberSecurity #InfoSec #SecurityOperations

---

## Related write-ups

[Day 12 write-up](../day-12/index.md) · [Advent of Cyber homepage](../index.md) · [Day 14 write-up](../day-14/index.md)

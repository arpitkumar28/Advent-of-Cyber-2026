---
title: "Day 03: Gone Phishing — Email Threat Investigation"
description: "Analyse suspicious email indicators, sender context and malicious links in the Gone Phishing challenge, then identify safe checks and verified answers."
permalink: /day-03/
tags:
  - "TryHackMe"
  - "Advent of Cyber 2026"
  - "Phishing"
  - "Social Engineering"
  - "Email Security"
---

# Day 03: Gone Phishing — Email Threat Investigation

## Learning focus

The room teaches a repeatable email-triage method: verify the sender, inspect the real link destination, identify urgency or manipulation and confirm sensitive requests through a separate trusted channel.

> **Platform:** TryHackMe  
> **Event:** Advent of Cyber 2026  
> **Day:** 03  
> **Room:** Gone Phishing  
> **Status:** Completed — 100%  
> **Topics:** Phishing, Social Engineering, Email Security

**Room link:** https://tryhackme.com/room/phishing-aoc2026-o2380uhfet

---

## Overview

Day 3 focused on phishing and how attackers use social engineering to make people click malicious links, share credentials, or follow fraudulent instructions.

The room covered common phishing techniques and provided an inbox simulation in which I had to identify suspicious and legitimate emails.

## Task 2 — Why Phishing Works

Phishing is a type of **social engineering**. It targets people by manipulating their trust, emotions, or decisions rather than relying only on technical vulnerabilities.

Attackers commonly use:

- **Authority:** Pretending to be a manager, company, bank, or trusted organisation.
- **Urgency:** Creating time pressure so the recipient acts without checking.
- **Tempting offers:** Promising rewards, discounts, prizes, or opportunities that encourage a quick response.

### Answers

| Question | Answer |
|---|---|
| What is the general category of attack? | `Social Engineering` |
| What persuasion technique uses time pressure? | `Urgency` |
| What does phishing primarily target? | `People` |

## Task 3 — Reading the Red Flags

Before interacting with an email, check the sender, the destination of its links, and the request being made.

### Five useful checks

1. **Sender address:** Do not trust the display name alone. Check the complete email address and domain.
2. **Lookalike domains:** Watch for misspellings, missing letters, extra words, or characters that look similar, such as lowercase `l` and uppercase `I`.
3. **Links:** The text shown in an email may not match the real destination.
4. **Urgency and pressure:** Be cautious when a message threatens account closure, data loss, or another consequence unless you act immediately.
5. **Greeting and context:** Generic greetings or unexpected requests can be warning signs. Consider whether the message is relevant and expected.

### Safe link checking

- On a computer, **hover** over a link to preview its destination without opening it.
- On a phone, press and hold a link to preview its destination.
- For an unexpected or sensitive request, confirm it using a **second channel**—for example, contact the person or organisation through a phone number or website you already know is genuine.

A professional tone or correct spelling does not prove that an email is safe. A legitimate account can also be compromised, so verify unusual requests independently.

### Answers

| Question | Answer |
|---|---|
| How can you preview a link on a desktop? | `Hover` |
| What is a deceptive domain that imitates a genuine one called? | `Lookalike Domain` |
| How should you independently verify a suspicious request? | `Second Channel` |

## Task 4 — The Verdict: Email Analysis

The practical task presented 11 emails from the fictional Wareville environment. The goal was to decide whether each message was legitimate or a phishing attempt.

### Examples of phishing indicators found

| Email example | Verdict | Warning sign |
|---|---|---|
| Google AI job opportunity | Phishing | Unexpected opportunity with a link to an unrelated domain (`zoom-webinars.us`) |
| CFO gift-card request | Phishing | Urgent request combined with secrecy |
| TBFC account-suspension notice | Phishing | Suspicious support domain (`tbfc-helpdesk-support.com`) and pressure to act |
| Cloud Drive account-blocked notice | Phishing | Lookalike destination (`wareviIle.thm-file-restore.net`) and a threat of losing files |
| Parcel redelivery request | Phishing | Misspelled domain (`warevile-post.thm`) and an unexpected fee |
| Perks membership suspension | Phishing | Unfamiliar payment/reactivation domain (`tbfc-perks-reactivate.net`) |
| Cloud storage upgrade offer | Phishing | Unrelated external domain (`cloud-storage-upgrade.web.id`) |
| Fully paid December-off offer | Phishing | Unusual offer and a domain that needed careful verification (`tbfc-holiday-2026.thm`) |
| TBFC monthly update | Legitimate | Expected internal update using `wareville.thm` |
| TBFC password-expiry notice | Legitimate | Password link used the expected `wareville.thm` domain |

**Note:** My notes do not preserve the contents or verdict for Email 2, so I have not guessed its classification here. The room was completed successfully and awarded the final flag.

### My email-checking process

1. Inspect the full sender address, not just the display name.
2. Read the message carefully and identify any pressure, unusual offer, or unexpected request.
3. Preview links and compare their real destinations with the organisation's genuine domain.
4. Avoid opening suspicious links or providing credentials.
5. Verify sensitive requests through a separate, trusted communication channel.

## Final Flag

The final flag for the room was:

```text
THM{wareville_mcskidy_last_line_of_defense}
```

## Key Takeaways

- Phishing is social engineering that exploits human trust and decision-making.
- Attackers often use authority, urgency, fear, or attractive offers.
- Always inspect the actual sender address and link destination.
- Lookalike domains can imitate trusted organisations with small spelling or character changes.
- Preview links before opening them.
- Confirm unexpected or sensitive requests through a separate trusted channel.
- Do not judge an email only by its appearance or writing quality; verify the sender, destination, and request.

## References

- [CISA — Recognize and Report Phishing](https://www.cisa.gov/audiences/individuals-and-families/recognize-and-report-phishing)
- [Microsoft — Protect yourself from phishing](https://support.microsoft.com/en-us/windows/protect-yourself-from-phishing-0c7ea947-ba98-3bd9-7184-430e1f860a44)

## Advent of Cyber 2026 Progress

- [x] Day 01 — Who's Home?
- [x] Day 02 — Key Under the Mat
- [x] Day 03 — Gone Phishing
- [ ] Day 04–24 — Upcoming

**Progress: 3/24 challenges completed (12.5%).**

---

*These are my personal learning notes from the TryHackMe Advent of Cyber 2026 room.*

---

## Related write-ups

[Day 02 write-up](../day-02/index.md) · [Advent of Cyber homepage](../index.md) · [Day 04 write-up](../day-04/index.md)

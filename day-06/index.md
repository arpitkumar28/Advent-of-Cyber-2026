---
title: "Day 06: hLLM Alone — LLM Security Fundamentals"
description: "Understand next-token prediction, transformer behaviour and LLM hallucinations, with practical phishing analysis and security-research examples."
permalink: /day-06/
tags:
  - "TryHackMe"
  - "Advent of Cyber 2026"
  - "AI Security"
  - "LLM"
  - "Phishing Analysis"
---

# Day 06: hLLM Alone — LLM Security Fundamentals

## Learning focus

This challenge explains next-token prediction, model context and hallucinations, then shows how an LLM assistant can be used to analyse a suspicious email and support security research while still requiring verification.

> **Platform:** TryHackMe  
> **Event:** Advent of Cyber 2026  
> **Day:** 06  
> **Room:** hLLM Alone  
> **Status:** Completed — 100%  
> **Topics:** Large Language Models, Next-Token Prediction, Transformers, AI Hallucinations, Phishing Analysis, AI-Assisted Security Research

---

## 1. Introduction

Day 6 of TryHackMe Advent of Cyber 2026 focuses on Large Language Models (LLMs) and their applications in cybersecurity.

In the Wareville scenario, McSkidy suspects that the highly personalised phishing campaign was generated using AI rather than manually written by a person.

The challenge explores how LLMs generate text and how AI assistants can support phishing investigations and security research.

I worked with two simulated AI agents:

- **ELF (Everyday Language Friend):** Used to explore how LLMs generate text.
- **AIDE (AI Investigation and Detection Engine):** Used for phishing email analysis and security research.

## 2. Learning Objectives

- Understand how Large Language Models generate text.
- Explain next-token prediction.
- Understand the Transformer architecture.
- Identify hallucinations in AI-generated responses.
- Use an LLM for phishing email analysis.
- Apply multi-stage prompting for cybersecurity research.
- Understand the importance of verifying AI-generated information.

---

## 3. Task 1 — Introduction

The room introduced ELF, the AI assistant used in Task 2.

The task required launching the AI agent and confirming that it was available.

**Status:** Completed — no answer required.

---

## 4. Task 2 — The Machine Behind the Message

### 4.1 How do LLMs generate text?

Large Language Models are trained on large amounts of text and learn patterns in language.

They generate responses by predicting which token is most likely to come next, based on the context already provided.

This is known as **next-token prediction**.

For example:

```text
Input: Happy
Possible next token: Christmas
```

The model predicts a token, adds it to the output, and uses the updated context to predict the next token.

This process continues until the response is complete.

### 4.2 Next-Token Prediction

A token is a unit of text processed by an LLM.

A token may represent:

- A complete word.
- Part of a word.
- Punctuation.
- Other text elements.

The generation process can be represented as:

```text
Input Context
     |
     v
Predict Next Token
     |
     v
Append Token to Output
     |
     v
Update Context
     |
     v
Predict Another Token
     |
     v
Continue Until Response Is Complete
```

This is how an LLM generates a sentence or a complete email one token at a time.

### 4.3 Transformer Architecture

Modern LLMs are based on the Transformer architecture.

The important concept introduced in this room is that Transformers use attention mechanisms to consider relationships between different parts of the input.

This helps the model maintain context and generate coherent responses.

For example, when generating a personalised email, the model can use information such as:

- Employee name.
- Job title.
- Manager.
- Previous context.

This helps maintain consistency throughout the generated message.

### 4.4 LLM Hallucinations

An LLM can generate information that sounds correct and convincing but is actually incorrect.

This is called an **AI hallucination**.

Examples include:

- Incorrect statistics.
- Non-existent references.
- Made-up phone numbers.
- Incorrect company policies.
- Unsupported technical explanations.

An important lesson is that fluent and confident output does not automatically mean accurate information.

### 4.5 Practical Exercise — Using ELF

The room introduced ELF as a conversational LLM.

The exercise asked ELF:

```text
Write a short out-of-office message for the Christmas period.
```

ELF generated a naturally structured response.

This demonstrated how LLMs can generate human-like text using learned language patterns and next-token prediction.

### Task 2 — Answers

| Question | Answer |
|---|---|
| What does an LLM predict at each step? | `Next token` |
| What is convincing but incorrect LLM output called? | `Hallucination` |
| What phrase describes the final step-by-step generation process? | `One token at a time` |

---

## 5. Task 3 — Helping McSkidy With LLMs

This task introduced AIDE, an AI assistant designed to help analyse threats, investigate incidents and support security research.

It covered two practical applications:

1. LLM for Email Analysis.
2. LLM for Security Research.

### 5.1 LLM for Email Analysis

The first exercise involved analysing a suspicious phishing email received by Sarah.

**Email sample:**

```text
From: townhall@warevile.thm
To: sarah@wareville.thm

Subject: You've Earned It: A Fully Paid December Off!

Dear Sarah,

We are thrilled to share some wonderful news with you.

In recognition of everything the team has achieved this year,
Wareville is giving you the entire December off, fully paid!

To confirm your holiday and collect your end-of-year gift,
please click the link below before this Friday:

https://tbfc-holiday-2026.thm/confirm

Warmest wishes and a wonderful December,
Wareville Townhall, Human Resources Team
```

### 5.2 Ask AIDE to Analyse the Email

The room provided this prompt:

```text
I will send you an email. Analyse whether it is phishing and explain why.
```

After AIDE confirmed it was ready, I submitted the complete email.

AIDE identified several suspicious indicators.

**Red Flag 1 — Sender Domain**

The sender address was:

```text
townhall@warevile.thm
```

The legitimate domain was:

```text
wareville.thm
```

The suspicious sender domain omitted one `l`.

This technique is called **typosquatting**.

An attacker uses a domain that looks similar to a legitimate domain to make a message appear trustworthy.

**Red Flag 2 — Suspicious URL**

The email included:

```text
https://tbfc-holiday-2026.thm/confirm
```

The link used a different domain rather than the expected official Wareville domain.

**Red Flag 3 — Urgency**

The message instructed Sarah to confirm the offer before Friday.

This created time pressure and encouraged the recipient to act quickly.

**Red Flag 4 — Attractive Reward**

The offer of a fully paid December holiday and an end-of-year gift was designed to attract attention and encourage interaction.

### Task 3 — Email Analysis Answers

| Question | Answer |
|---|---|
| What suspicious URL did AIDE highlight? | `https://tbfc-holiday-2026.thm/confirm` |
| What attack was used to make the sender look trusted? | `Typosquatting` |

### 5.3 LLM for Security Research

The second exercise demonstrated how LLMs can help investigate an unfamiliar environment.

The scenario involved securing Wareville Harbour against a possible attack.

Instead of immediately asking for security controls, the room introduced a multi-stage prompting approach.

### Step 1 — Understand the Environment

Prompt:

```text
What is Wareville Harbour?
```

AIDE described Wareville Harbour as a small dock located beside a lighthouse.

The simulated environment included:

- Boat and yacht arrivals.
- Fishing activities.
- Cargo transportation.
- Christmas deliveries.
- A lighthouse sensor used to guide boats.

AIDE identified three main systems:

1. Booking website.
2. Cargo tracking system.
3. Lighthouse sensor.

### Step 2 — Identify Critical Services

Prompt:

```text
What services are most critical to protect there?
```

AIDE prioritised the lighthouse sensor.

It also identified the cargo tracking system and booking website as important services.

**Priority areas:**

| System | Security concern |
|---|---|
| Lighthouse sensor | Incorrect configuration could affect navigation |
| Cargo tracking system | Shipment information and personal data could be exposed or modified |
| Booking website | Customer information, payment details and staff credentials could be at risk |

### Step 3 — Understand Possible Attacks

Prompt:

```text
How can attackers exploit each of these services?
```

AIDE explained the potential risks.

**Lighthouse Sensor**

An attacker could tamper with its configuration, change coordinates or disrupt its radio signal.

**Cargo Tracking System**

An attacker could access shipment information, obtain personal data or modify delivery information.

**Booking Website**

An attacker could exploit vulnerabilities in the public website or staff login area to gain access to customer information or credentials.

The lighthouse sensor was identified as the highest-priority concern in the simulated scenario.

### 5.4 Securing the Lighthouse Sensor

The room identified the lighthouse sensor as model:

```text
DHT-058M
```

AIDE discussed the programmer console:

```text
PQ-08
```

After confirming the simulated equipment details, AIDE provided security configuration guidance.

The configuration concepts included:

| Setting | Purpose |
|---|---|
| `action_on_config_change=alarm` | Alert when configuration changes are attempted |
| `require_authentication=yes` | Require authentication before configuration changes |
| Password protection | Prevent unauthorised configuration access |

The simulated security exercise also included a configuration confirmation flag.

**Final security flag:**

```text
THM{lighthouse_secured!}
```

This was the flag returned by AIDE for the TryHackMe lab exercise.

---

## 6. How Does AIDE Work?

The room explained that modern LLMs can use several sources of information.

### Training Data

LLMs learn language patterns and general information from large collections of training data.

### External Search

Some AI systems can use external search tools to retrieve current information.

### Connected Knowledge Sources

AI assistants can also be connected to organisational information sources such as:

- Google Drive.
- Gmail.
- Microsoft Teams.
- Internal documentation.

This allows an AI assistant to retrieve information from connected sources when properly configured.

### Why Verification Matters

AI-generated output should always be checked.

An LLM may provide a convincing explanation that contains incorrect assumptions or fabricated details.

In cybersecurity, blindly trusting AI-generated information can result in incorrect investigations or unsafe decisions.

---

## 7. Final Answers

| Question | Answer |
|---|---|
| 1. What does an LLM predict at each step? | `Next token` |
| 2. What is convincing but incorrect LLM output called? | `Hallucination` |
| 3. What phrase describes the generation process? | `One token at a time` |
| 4. Suspicious URL identified by AIDE | `https://tbfc-holiday-2026.thm/confirm` |
| 5. Attack used to make the sender look trusted | `Typosquatting` |
| 6. Lighthouse sensor security flag | `THM{lighthouse_secured!}` |

**Room Status:** Completed — 100%

---

## 8. Key Learnings

- LLMs generate responses through next-token prediction.
- Tokens can represent words, parts of words or punctuation.
- Transformers use attention mechanisms to process relationships across input text.
- LLM hallucinations can produce convincing but incorrect information.
- AI assistants can help investigate suspicious emails.
- Typosquatting uses visually similar domains to imitate legitimate organisations.
- Multi-stage prompting helps structure security research.
- LLM output must be verified before being used for security decisions.
- AI can support security teams, but human judgement remains important.

## References

- [OWASP — LLM Applications Top 10](https://genai.owasp.org/llm-top-10/)
- [NIST — Generative Artificial Intelligence Profile](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf)

## 9. Advent of Cyber 2026 Progress

- [x] Day 01 — Who's Home?
- [x] Day 02 — Key Under the Mat
- [x] Day 03 — Gone Phishing
- [x] Day 04 — /home Alone
- [x] Day 05 — Open House
- [x] Day 06 — hLLM Alone
- [ ] Day 07–24 — Upcoming

**Progress: 6/24 challenges completed (25%).**

---

**My takeaway:** AI can make cybersecurity investigations faster and more efficient, but understanding how LLMs work and recognising their limitations is essential.

*Personal learning notes from TryHackMe Advent of Cyber 2026 — hLLM Alone.*

#TryHackMe #AdventOfCyber2026 #LLM #ArtificialIntelligence #CyberSecurity #PhishingAnalysis #AISecurity #InfoSec

---

## Related write-ups

[Day 05 write-up](../day-05/index.md) · [Advent of Cyber homepage](../index.md) · [Day 07 write-up](../day-07/index.md)

---
title: "Day 09: IDOR and Broken Access Control"
description: "Identify insecure direct object references, test account object identifiers and explain server-side authorization controls for the subscriber portal."
permalink: /day-09/
tags:
  - "TryHackMe"
  - "Advent of Cyber 2026"
  - "IDOR"
  - "Broken Access Control"
  - "Web Security"
---

# Day 09: IDOR and Broken Access Control

## Learning focus

This walkthrough identifies object-level authorization failures and distinguishes authentication from server-side authorization. Encoding an object identifier does not itself prevent an IDOR.

> **Platform:** TryHackMe  
> **Event:** Advent of Cyber 2026  
> **Day:** 09  
> **Room:** Next Door Neighbour  
> **Status:** Completed — 100%  
> **Topics:** IDOR, Insecure Direct Object References, Broken Access Control, HTTP Parameters, Account Enumeration, Base64 Encoding, Authentication and Authorisation

---

## 1. Introduction

Day 9 of TryHackMe Advent of Cyber 2026 focuses on **IDOR (Insecure Direct Object Reference)**, a web application vulnerability that can allow users to access other users' private information.

In the Wareville scenario, McSkidy investigates the Gazette's subscriber portal. The portal contains sensitive subscriber information, including names, addresses and account notes.

The objective is to understand how an insecure application handles account identifiers and why changing a number in a URL can expose another user's private information.

## 2. Learning Objectives

- Understand what IDOR is.
- Identify object references in web addresses.
- Recognise insecure direct object references.
- Understand how account enumeration works.
- Learn why Base64 encoding does not provide security.
- Understand why random identifiers alone do not fix IDOR.
- Differentiate authentication from authorisation.
- Learn the importance of server-side access-control checks.

---

## 3. Task 1 — The Portal Has Been Busy

The story introduced the Gazette subscriber portal.

The portal stored information about thousands of Wareville residents, including:

- Subscriber names.
- Addresses.
- Subscription information.
- Payment-related details.
- Private account notes.

McSkidy had her own subscriber account and wanted to investigate whether the portal properly protected individual accounts.

**Status:** Completed — no answer required.

---

## 4. Task 2 — One Number Away

### 4.1 Understanding IDOR

IDOR stands for **Insecure Direct Object Reference**.

It occurs when an application uses a user-controlled identifier to retrieve a resource without properly checking whether the authenticated user is authorised to access it.

For example:

```text
https://example.com/account.php?user_id=54
```

Here:

- `account.php` is the requested page.
- `user_id` is the parameter.
- `54` is the account identifier.

If the application trusts the supplied identifier without checking ownership, another user's account may become accessible.

### 4.2 Logging In to the Subscriber Portal

The room provided McSkidy's lab credentials:

```text
Username: mcskidy
Password: h0meAl0ne2026
```

After logging in, the account page displayed McSkidy's subscriber information.

The URL contained:

```text
http://TARGET_IP/account.php?user_id=54
```

This showed that the application used the `user_id` parameter to decide which subscriber account to display.

### 4.3 Identifying the IDOR Vulnerability

The account identifier was directly visible in the address bar.

Changing the value from `54` to another account identifier caused the application to display a different subscriber's account.

The important issue was that the server did not properly verify whether the logged-in user was authorised to access the requested account.

This demonstrated an IDOR vulnerability.

### 4.4 Accessing the Head of Security's Account

The room instructed us to inspect the oldest account:

```text
user_id=1
```

The head of security's account contained private notes and the challenge flag.

The investigation demonstrated how an attacker could use sequential identifiers to enumerate subscriber accounts.

### 4.5 Account Enumeration

Account enumeration is the process of systematically testing identifiers to discover existing accounts or resources.

For example:

```text
user_id=1
user_id=2
user_id=3
user_id=4
```

When an application fails to enforce ownership checks, this can expose information belonging to other users.

### Task 2 — Answers

| Question | Accepted answer |
|---|---|
| Name of the URL parameter deciding which account is displayed | `user_id` |
| Flag stored in the head of security's account notes | Accepted by TryHackMe; record the exact flag from your lab notes |

---

## 5. Task 3 — Hiding the Number Is Not a Fix

This task explained why disguising an account identifier does not eliminate IDOR.

### 5.1 Attempt 1 — Base64 Encoding

One proposed approach is to encode account identifiers using Base64.

For example:

```text
Original value: 54
Base64 value:   NTQ=
```

The encoded value may look less obvious, but it is not encrypted.

It can easily be decoded:

```bash
echo "NTQ=" | base64 -d
```

Output:

```text
54
```

An attacker can decode the value, change it and encode another identifier.

Therefore, Base64 encoding does not solve IDOR.

### 5.2 Attempt 2 — Random Identifiers

Another approach is to replace sequential identifiers with long, random identifiers.

This makes guessing account identifiers harder.

However, it is not a complete fix.

An attacker might obtain a valid identifier from:

- A shared link.
- A forwarded email.
- A leaked request.
- Another exposed source.

If the server still does not verify permissions, possessing a valid identifier may be enough to access the resource.

Random identifiers reduce discoverability, but they do not replace authorisation.

### 5.3 Correct Solution — Server-Side Authorisation

The correct defence is to verify access permissions on the server every time a protected resource is requested.

The application must check:

1. Who is authenticated?
2. Which resource is being requested?
3. Is this user authorised to access that resource?

Example of the security principle:

```text
User requests account 54
          |
          v
Server identifies logged-in user
          |
          v
Server checks account ownership
          |
      +---+---+
      |       |
  Authorised  Not authorised
      |       |
      v       v
 Return data  Deny access
```

The browser should never be trusted to enforce access controls because users can modify browser requests.

### 5.4 Authentication vs Authorisation

| Concept | Question | Purpose |
|---|---|---|
| Authentication | Who are you? | Verifies identity |
| Authorisation | Are you allowed to access this resource? | Verifies permissions |

Logging in successfully does not automatically give a user permission to access every other user's information.

The Gazette portal performed authentication but failed to enforce proper authorisation for individual subscriber accounts.

---

## 6. Final Answer Summary

| Question | Answer |
|---|---|
| URL parameter controlling account display | `user_id` |
| Head of security's account identifier | `1` |
| Base64 representation of 54 | `NTQ=` |
| Final room status | Completed — 100% |

**Task 3:** No answer required.

**Flag:** The flag was accepted in the lab; insert its exact value from your saved account notes before publishing this write-up.

---

## 7. Key Security Takeaways

- IDOR is an example of broken access control.
- User-controlled IDs must never be trusted as proof of authorisation.
- Sequential identifiers can make account enumeration easier.
- Base64 is encoding, not encryption.
- Random identifiers do not replace access-control checks.
- Authentication and authorisation are different security controls.
- Server-side permission checks must be performed for every protected resource request.
- Applications should deny access when the authenticated user does not have permission to view a requested record.

## References

- [OWASP — Insecure Direct Object Reference Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Insecure_Direct_Object_Reference_Prevention_Cheat_Sheet.html)
- [OWASP — Broken Access Control](https://owasp.org/Top10/A01_2021-Broken_Access_Control/)

---

## 8. Advent of Cyber 2026 Progress

- [x] Day 01 — Who's Home?
- [x] Day 02 — Key Under the Mat
- [x] Day 03 — Gone Phishing
- [x] Day 04 — /home Alone
- [x] Day 05 — Open House
- [x] Day 06 — hLLM Alone
- [x] Day 07 — Home (Page) Alone
- [x] Day 08 — Behind Every Door
- [x] Day 09 — Next Door Neighbour
- [ ] Day 10–24 — Upcoming

**Overall Progress: 9/24 challenges completed (37.5%).**

---

**My takeaway:** IDOR shows that authentication alone is not enough to protect private information. Every application must verify authorisation on the server before returning a user's data.

*Personal learning notes from TryHackMe Advent of Cyber 2026 — Next Door Neighbour.*

#TryHackMe #AdventOfCyber2026 #IDOR #BrokenAccessControl #WebSecurity #CyberSecurity #EthicalHacking #InfoSec

---

## Related write-ups

[Day 08 write-up](../day-08/index.md) · [Advent of Cyber homepage](../index.md) · [Day 10 write-up](../day-10/index.md)

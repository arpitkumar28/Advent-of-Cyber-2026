---
title: "Day 02: Password Security and Credential Attacks"
description: "Learn weak-password risks, credential stuffing, password managers and MFA through the Advent of Cyber challenge and its defensive password practices."
permalink: /day-02/
tags:
  - "TryHackMe"
  - "Advent of Cyber 2026"
  - "Password Security"
  - "Credential Attacks"
  - "Authentication"
---

# Day 02: Password Security and Credential Attacks

## Learning focus

This walkthrough separates password-strength concepts from credential reuse and MFA. It is useful for understanding why one stolen password can create multiple login risks and which account controls reduce that impact.

> **Platform:** TryHackMe  
> **Event:** Advent of Cyber 2026  
> **Completion:** 100%  
> **Category:** Password Security / Credential Stuffing / MFA

[Open the TryHackMe room](https://tryhackme.com/room/passwordsecurity-aoc2026-vo0cxhha12) · [Back to all write-ups](../index.md)

---

## Objective

Learn why weak and reused passwords are dangerous, how attackers use leaked credentials, and how password managers and multi-factor authentication (MFA) help protect accounts.

## Lab scope

The room uses a simulated credential-reuse scenario. The supplied usernames and passwords were tested only within TryHackMe's training services. A successful login in the game demonstrates the effect of reused credentials; it is not evidence that a real MailBox, NorthBank or Snapgram account was accessed.

## 1. What Makes a Password Weak

A weak password is one that an attacker can guess, crack, or find with minimal effort.

Common password mistakes include:

- Keyboard patterns, such as `qwerty`
- Personal information, such as a name and birth year
- Dictionary words and common phrases
- Reusing the same password across multiple services
- Poor password storage

### Common Attack Techniques

| Technique | How it works | What it exploits |
|---|---|---|
| Brute Force | Tries possible character combinations systematically | Short passwords and limited character variety |
| Dictionary Attack | Tests lists of common words, phrases, and leaked passwords | Dictionary words and predictable patterns |
| Credential Stuffing | Reuses leaked username/password pairs on other services | Password reuse across accounts |

**Task 2 answers**

1. Technique that reuses leaked passwords across services: **Credential Stuffing**
2. Error made by choosing sequences such as `qwerty` or `tyuiop`: **Keyboard Walk Pattern**

## 2. A Password Nobody Can Guess

The room explains three important password principles:

1. **Length:** Longer passwords increase the number of combinations an attacker must try.
2. **Unpredictability:** Use random, unrelated words rather than familiar themes or personal details.
3. **Uniqueness:** Use a different password for every account.

Adding numbers and symbols can add complexity, but predictable substitutions such as `P@ssw0rd!` are not a replacement for length and randomness.

**Task 3 answer:** **Length**

## 3. Managing and Protecting Passwords

### Password Managers

A password manager acts as a secure vault. It can generate and store a unique random password for each account, so the user only needs to remember the master password.

Examples mentioned in the room:

- **1Password:** An online password manager that stores passwords in the cloud.
- **KeePass:** An offline password manager that stores passwords locally.

### Multi-Factor Authentication (MFA)

MFA requires two or more authentication factors from different categories:

- **Something you know:** Password or PIN
- **Something you have:** Phone, authenticator app, or hardware key
- **Something you are:** Fingerprint or face

MFA provides another layer of protection if a password is stolen.

**Task 4 answer:** **Master Password**

## 4. Task 5 — Save Wareville Passwords (PassSec)

Elf Robin's PassSec game contains three mini-challenges. The following flags were confirmed in the completed TryHackMe room.

### The Break-In

```text
THM{Ch3ckl1st_B34ts_H4ck3rs}
```

### The Stalker's Notebook

```text
THM{Y0ur_P0st5_4r3_Clu35}
```

### The Spare Key

This challenge demonstrates the risk of password reuse and credential stuffing. The game provided a leaked PizzaGo login for Elf Sam. I tested the supplied credentials across the simulated services:

| Service | Result |
|---|---|
| MailBox | Login succeeded |
| NorthBank | Password rejected |
| Snapgram | Login succeeded |
| ShopMart | Password rejected |

This showed how one leaked password can unlock other accounts when a user reuses credentials. Email access is especially sensitive because an email inbox may be used to reset passwords on other services.

The challenge also demonstrated MFA: CloudDrive accepted the password but requested a six-digit verification code sent to Elf Sam's phone. This illustrated how a second factor can prevent access when an attacker has only the password.

Finally, the password-manager stage generated new unique passwords for accounts that had reused the leaked password. When the original leaked password was tested again, the previously vulnerable reused-password logins were rejected.

**Flag:**

```text
THM{MFA_St0ps_Br34ch3s}
```

## Final Answers

| Question | Answer |
|---|---|
| Technique that reuses leaked passwords | Credential Stuffing |
| Pattern such as `qwerty` or `tyuiop` | Keyboard Walk Pattern |
| Most important password best practice | Length |
| Password to remember for a password manager | Master Password |
| The Break-In flag | `THM{Ch3ckl1st_B34ts_H4ck3rs}` |
| The Stalker's Notebook flag | `THM{Y0ur_P0st5_4r3_Clu35}` |
| The Spare Key flag | `THM{MFA_St0ps_Br34ch3s}` |

## Key Takeaways

- Avoid common, predictable, and personal-data-based passwords.
- Never reuse passwords across different services.
- Use a password manager to generate and store unique passwords.
- Protect the password manager with a strong master password.
- Enable MFA wherever it is available.
- Secure email accounts carefully because they can be used for password resets.

If a password is exposed, containment should start with the affected account and all accounts that reused it. Revoke active sessions, reset the password, enable MFA and review sign-in events before remediating later accounts. A password-manager change is most effective when it is combined with unique passwords rather than a stronger password in only one location.

## References

- [CISA — Use Strong Passwords](https://www.cisa.gov/audiences/individuals-and-families/use-strong-passwords)
- [CISA — Protect Your Accounts with MFA](https://www.cisa.gov/audiences/individuals-and-families/mfa)
- [NIST SP 800-63B — Digital Identity Guidelines](https://pages.nist.gov/800-63-4/sp800-63b.html)

---

**Advent of Cyber 2026 progress: 2/24 completed.**  
[Back to the project homepage](../index.md)

---

## Related write-ups

[Day 01 write-up](../day-01/index.md) · [Advent of Cyber homepage](../index.md) · [Day 03 write-up](../day-03/index.md)

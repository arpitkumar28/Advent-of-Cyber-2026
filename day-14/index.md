---
title: "Day 14: Info-Stealer Malware and Password Security"
description: "Learn how info-stealer malware targets browser credentials and compare browser storage with password managers and multi-factor authentication."
permalink: /day-14/
tags:
  - "TryHackMe"
  - "Advent of Cyber 2026"
  - "Malware Awareness"
  - "Info Stealers"
  - "Password Security"
  - "MFA"
---

# Day 14: Info-Stealer Malware and Password Security

## Learning focus

This page explains how information-stealing malware targets browser credentials and why a password manager, MFA and disciplined software-installation habits reduce different parts of the risk.
Platform: TryHackMe
Event: Advent of Cyber 2026
Day: 14
Room: The Pickpocket
Status: Completed — 100%
Topics: Malware Awareness, Info Stealers, Browser Credential Theft, Password Managers, MFA, Safe Software Downloads

## 1. Introduction
Day 14 focuses on info stealers, a type of malware designed to secretly collect sensitive information from a victim's device. In this room's story, McSkidy discovers a small program that has been quietly extracting saved browser passwords from Wareville residents.

The room explains how this malware gets onto a machine, why saved browser passwords can be attractive targets, and how everyday security habits can reduce the risk.

The practical exercise uses a safe stand-in tool and fictional practice credentials inside the TryHackMe lab. It does not access a real browser or real account.
## 2. Learning Objectives
- Understand what malware is and clear up common malware myths.
- Recognise common malware families and how they differ.
- Understand how an info stealer targets saved browser credentials.
- Learn why a password manager provides a separate protection boundary.
- Understand the role of multi-factor authentication (MFA).
- Practise safer software-download habits.
- Observe a safe password-stealing simulation and compare browser storage with a locked password-manager vault.
## 3. Task 1 — Introduction
The story takes place during Wareville's blackout week. McSkidy discovers a quiet background program that has been collecting saved browser passwords.

The key idea is that malware does not need to be noisy or visibly damage a computer. Some malware is designed to stay unnoticed while collecting information.

Status: Completed — no answer needed.
## 4. Task 2 — What Is Malware?
### 4.1 Definition
Malware is short for malicious software. It is software designed to perform harmful actions against a user, computer or information, often without the user realising it.

Malware is still software; its purpose is what makes it malicious.
### 4.2 Common Malware Myths
The room challenges four common misconceptions:
1. “I'd know if my computer was infected.” Not necessarily. Malware may be designed to operate quietly while the computer continues to appear normal.
2. “It only happens if I visit dodgy websites.” Malware can also arrive through ordinary-looking downloads, email attachments and malicious advertisements.
3. “Antivirus means I'm completely safe.” Antivirus is useful, but it is not a guarantee that every threat will be detected. Safe habits remain important.
4. “It's only a problem for big companies.” Individuals are also targeted because their account credentials and personal information have value.
### 4.3 Main Types of Malware

| Type | Description | Everyday analogy from the room |
| --- | --- | --- |
| Virus | Hides inside a file or program and spreads when it is run. | A cold spreading when people share things. |
| Worm | Spreads by itself across a network. | A weed spreading on its own. |
| Trojan | Pretends to be safe or legitimate so a person will open it. | A gift box containing something harmful. |
| Ransomware | Locks files and demands payment to unlock them. | A burglar changing the locks and charging for the key. |
| Spyware / info stealer | Secretly watches activity or steals information. | A pickpocket taking items unnoticed. |
| Adware | Displays unwanted advertisements and may track activity. | Unwanted junk mail that never stops. |



### 4.4 Accepted Answers

| Question | Answer |
| --- | --- |
| What two words is “malware” short for? | Malicious Software |
| Which type of malware pretends to be safe so that you will open it? | Trojan |
| Which type of malware quietly watches and steals your data? | Spyware |



Status: Completed.
## 5. Task 3 — There's No Such Thing as Free Software
### 5.1 How an Info Stealer Gets onto a Device
An info stealer needs to be run before it can perform its actions. The room describes several common delivery tricks:
- Cracked or “free” versions of paid software.
- Fake download websites that imitate legitimate sources.
- Malicious advertisements or sponsored search results.
- Email attachments and links that persuade someone to open them.
The example attack chain is:

Download → Run → Read saved browser passwords → Send the stolen information to the attacker → Attacker attempts to access the accounts

The central warning is to be suspicious of downloads that appear to offer paid software or features for free.
### 5.2 Why Saved Browser Passwords Are a Target
When a user asks a browser to remember a password, the browser stores the credential on the computer in encrypted form.

The room explains the important weakness: the browser also needs access to the decryption key so it can autofill the saved password. The password data and the key are therefore available on the same computer.

Malware running as the logged-in user may be able to access the same information the browser uses and retrieve saved credentials. The room's point is that the attacker may not need to guess or crack the passwords.
### 5.3 Browser Storage vs Password-Manager Vault

| Browser-saved passwords | Password-manager vault |
| --- | --- |
| Convenient autofill for saved credentials. | Dedicated application for storing credentials. |
| Encrypted data and the browser's decryption capability are available on the same computer. | The vault is protected by a master password that the user knows and enters. |
| An info stealer running as the user may be able to retrieve credentials. | Copying a locked vault file alone does not provide the master password needed to open it. |



A password manager is not magic: malware that is already running may sometimes capture a master password as it is typed. However, a properly locked vault can prevent the simple file-grab demonstrated in this room.
### 5.4 Three Habits That Reduce the Risk
1. Use a password manager. Store unique, strong passwords in a dedicated vault rather than relying on browser password storage. After moving passwords, clear the browser's saved-password store.

2. Enable multi-factor authentication (MFA). MFA requires another factor in addition to the password, such as an authenticator-app code, approval prompt or security key. It adds another layer if a password is stolen. It is not a complete defence against every form of malware or session theft.

3. Download software carefully. Prefer the software maker's official website or a trusted app store. Avoid cracked software, unexpected attachments and download links from suspicious advertisements or messages.
### 5.5 Accepted Answers

| Question | Answer |
| --- | --- |
| What should you use instead of your browser to store passwords? | Password Manager |
| What security habit is also called two-step verification? | Multi-Factor Authentication |
| The decryption key is kept on the same ___ as the passwords. | computer |
| Is a cracked copy of expensive software a safe way to save money? | Nay |



Status: Completed.
## 6. Task 4 — Catch It in the Act
### 6.1 Lab Scope and Safety
The room provides an Ubuntu-VNC lab machine with fictional Wareville resident accounts. The supplied tool is a safe stand-in for an info stealer. The task explicitly states that it reads practice data only and does not touch a real browser or real account.
### 6.2 Inspect the Recovered Tool
Open a terminal in the lab machine and move to the provided directory:
cd ~/recovered-tool
ls
The directory contains:
- peek-passwords.sh — the script used for the demonstration.
- peek-passwords.py — its helper.
### 6.3 Simulate the Browser Password Theft
Run the supplied script:
./peek-passwords.sh
The practice tool reads the simulated browser-password data and displays the fictional residents' usernames and passwords in plain text.

One of the entries contains the room's flag in place of a password.

Flag found among the simulated stolen logins:
THM{y0ur_br0ws3r_sp1lls_secr3ts}
This demonstrates the risk described in Task 3: when credentials are stored in a location that malware running as the user can access, the information may be exposed quickly.
### 6.4 Test the Password-Manager Vault
The room then asks us to point the same safe tool at Van Freezy's password-manager vault:
./peek-passwords.sh --target vault
The tool returns no credentials. The vault is locked by a master password that is not stored in the vault file on the machine.

Result: The tool stole Nothing from the password-manager vault.

This demonstrates the protection provided by a separate locked vault against the simple file-grab used in the simulation. It does not mean a password manager can protect against every possible action by malware already running on a device.
### 6.5 Accepted Answers

| Question | Answer |
| --- | --- |
| What is the flag hidden among the stolen logins? | THM{y0ur_br0ws3r_sp1lls_secr3ts} |
| What did the tool manage to steal from the password-manager vault? | Nothing |
| Understand what an info stealer is and the habits that stop it. | No answer needed |



Status: Completed — 100%.
## 7. Complete Answer Summary

| Task | Question | Accepted answer |
| --- | --- | --- |
| Task 2 | What does malware stand for? | Malicious Software |
| Task 2 | Malware that pretends to be safe | Trojan |
| Task 2 | Malware that quietly watches and steals data | Spyware |
| Task 3 | What should replace browser password storage? | Password Manager |
| Task 3 | What is two-step verification also called? | Multi-Factor Authentication |
| Task 3 | The key is stored on the same ___ as the passwords | computer |
| Task 3 | Is cracked paid software a safe way to save money? | Nay |
| Task 4 | Flag found among the simulated stolen logins | THM{y0ur_br0ws3r_sp1lls_secr3ts} |
| Task 4 | What did the tool steal from the password-manager vault? | Nothing |



Room Status: Completed — 100%.
## 8. Key Takeaways
- Malware means malicious software; it may operate quietly without obvious symptoms.
- A Trojan disguises itself as legitimate software, while spyware secretly monitors or collects information.
- Info stealers commonly rely on users running a malicious download or attachment.
- Cracked software and fake download pages are common delivery lures.
- Browser password storage is convenient, but the browser's ability to decrypt saved credentials can also be abused by malware running as the user.
- A password manager protects credentials in a separate vault that requires a master password to unlock.
- MFA adds another authentication layer if a password is compromised.
- Download applications from official sources and avoid unexpected attachments or suspicious advertisements.
- The lab demonstration used fictional credentials and a safe stand-in tool, not real accounts.
- A password manager is a valuable layer of defence, not a substitute for keeping malware off the device.
## 9. Advent of Cyber 2026 Progress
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
- [x] Day 14 — The Pickpocket
- [x] Days 15–24 — Completed (see the individual write-ups)
Overall Progress: 24/24 challenges completed (100%).
My takeaway: The easiest password for an attacker to steal may be the one a user has already saved. A password manager, MFA and careful download habits work together to make an info stealer's job much harder.

## References

- [NIST — Malware glossary definition](https://csrc.nist.gov/glossary/term/malware)

Personal learning notes from TryHackMe Advent of Cyber 2026 — The Pickpocket.

#TryHackMe #AdventOfCyber2026 #CyberSecurity #InfoSec #MalwareAwareness #InfoStealer #PasswordSecurity #MFA #BlueTeam

---

## Related write-ups

[Day 13 write-up](../day-13/index.md) · [Advent of Cyber homepage](../index.md) · [Day 15 write-up](../day-15/index.md)

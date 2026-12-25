---
title: "Day 10: SQL Injection and Authentication Bypass"
description: "Understand SQL comments and query manipulation through a login form, then compare vulnerable logic with parameterized query protections."
permalink: /day-10/
tags:
  - "TryHackMe"
  - "Advent of Cyber 2026"
  - "SQL Injection"
  - "Authentication Bypass"
  - "Web Security"
---

# Day 10: SQL Injection and Authentication Bypass

## Learning focus

This page explains how user-controlled SQL syntax can change login-query logic and why parameterized queries keep data values separate from SQL structure.

> **Platform:** TryHackMe  
> **Event:** Advent of Cyber 2026  
> **Day:** 10  
> **Room:** Let Myself In  
> **Status:** Completed — 100%  
> **Topics:** SQL Injection, Authentication Bypass, SQL Comments, Parameterised Queries, Prepared Statements, Web Application Security

---

## 1. Introduction

Day 10 of TryHackMe Advent of Cyber 2026 focuses on SQL Injection and authentication bypass.

In the Wareville scenario, McSkidy investigates the Bank of Wareville Admin Portal after discovering that the GET Bandits have bypassed its login page.

The objective is to understand how attackers can manipulate SQL queries through vulnerable login forms, bypass authentication, and how developers can prevent these attacks.

## 2. Learning Objectives

- Understand authentication bypass.
- Understand SQL Injection (SQLi).
- Identify how user input can manipulate SQL queries.
- Perform a SQL injection login bypass in the authorised lab.
- Understand SQL comments.
- Learn how parameterised queries prevent SQL injection.

---

## 3. Task 1 — Introduction

The story introduced the Bank of Wareville Admin Portal and the authentication bypass incident.

The room explained that the GET Bandits had accessed the admin portal without valid credentials.

The investigation focused on understanding the SQL injection technique used to bypass the login.

**Status:** Completed — no answer required.

---

## 4. Task 2 — Breaking In

### 4.1 What Is an Authentication Bypass?

Authentication bypass occurs when an attacker gains access to an application without providing valid credentials.

Common examples discussed in the room included:

- Default or weak credentials.
- Application logic flaws.
- Session and token manipulation.
- SQL injection.

In this challenge, the focus was SQL injection.

### 4.2 What Is SQL?

SQL stands for **Structured Query Language**.

Web applications commonly use SQL to communicate with databases containing information such as:

- Usernames.
- Passwords.
- Account details.
- Financial records.

A typical login query looks like this:

```sql
SELECT * FROM users
WHERE username = 'mcskidy'
AND password = 'letmein';
```

The application checks whether a database record matches the supplied username and password.

### 4.3 What Is SQL Injection?

SQL Injection (SQLi) is a vulnerability that occurs when an application handles user input in an unsafe way, allowing that input to alter the SQL query executed by the database.

An attacker can supply SQL syntax through an input field instead of ordinary data.

This may change the meaning of the original query and potentially bypass authentication.

### 4.4 Understanding the Login Bypass

The room demonstrated the following SQL injection payload:

```sql
' OR 1=1 --
```

The vulnerable login query originally looked like:

```sql
SELECT * FROM users
WHERE username = 'mcskidy'
AND password = 'letmein';
```

After injection, the query becomes:

```sql
SELECT * FROM users
WHERE username = ''
OR 1=1 -- ' AND password = '';
```

### 4.5 Breaking Down the Payload

| Payload component | Explanation |
|---|---|
| `'` | Closes the original username string |
| `OR` | Adds another condition |
| `1=1` | An expression that is always true |
| `--` | Starts an SQL comment, causing the remaining query text to be ignored |

The original password condition is commented out.

Since `1=1` is always true, the vulnerable query can return database rows without validating the intended username and password combination.

The application may then treat the returned result as a successful login.

This is an authentication bypass through SQL injection.

### 4.6 Practical Lab — Bank of Wareville Admin Portal

The room provided a simulated Bank of Wareville login portal with a Query Preview panel.

The panel displayed the SQL query being constructed as input was entered.

This helped identify:

- Where the username was inserted.
- Where the password was inserted.
- How quotes surrounded the input.
- How SQL injection changed the query's logic.

The authorised lab exercise demonstrated how the login could be bypassed.

After successful authentication bypass, the admin dashboard displayed the challenge flag and the GET Bandits' Operation Files.

### 4.7 Final Dashboard Flag

```text
THM{SN34K3D_P45T_TH3_FR0NT_D00R}
```

<badge color="success">Flag captured — accepted by TryHackMe</badge>

---

## 5. Preventing SQL Injection

The room explained how the Bank of Wareville should have protected its login system.

### 5.1 Parameterised Queries

Parameterised queries treat user input as data instead of executable SQL code.

This prevents an input such as:

```sql
' OR 1=1 --
```

from changing the meaning of the database query.

### 5.2 Prepared Statements

Prepared statements are another name for the parameterised-query approach discussed in the room.

The SQL structure is defined separately from the supplied values.

The database therefore treats the supplied input as a value rather than interpreting it as additional SQL instructions.

### 5.3 Vulnerable vs Safer Query Design

| Vulnerable approach | Safer approach |
|---|---|
| Builds SQL by directly joining user input into query text | Uses parameterised queries |
| Input can alter SQL syntax | Input is treated as data |
| Can allow authentication bypass | Prevents this class of SQL injection |

**Main lesson:** Never allow untrusted user input to alter the intended structure of a SQL query.

---

## 6. SQL Comments

In SQL, the `--` sequence starts a single-line comment.

The room used it to demonstrate how the remainder of a vulnerable login query could be ignored.

Example:

```sql
-- This is a SQL comment
```

In the challenge payload, the comment prevented the remaining password condition from being evaluated as part of the query.

---

## 7. Complete Answer Summary

| Question | Accepted answer |
|---|---|
| What vulnerability allows manipulation of SQL queries through user input? | `SQL Injection` |
| What is the admin dashboard flag? | `THM{SN34K3D_P45T_TH3_FR0NT_D00R}` |
| What defence treats user input as data rather than executable code? | `Parameterised Queries` |
| What is the `--` sequence called? | `Comment` |

**Room Status:** Completed — 100%.

---

## 8. Key Takeaways

- SQL injection occurs when user input can alter a database query.
- Authentication bypass can allow unauthorised access to protected areas.
- `OR 1=1` is a tautology because it always evaluates to true.
- SQL comments can cause the remainder of a query line to be ignored.
- Parameterised queries treat user input as data.
- Prepared statements help prevent SQL injection.
- A Query Preview can expose how an application constructs SQL queries.
- Secure database interaction is essential for protecting login systems.

## References

- [OWASP — SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html)
- [OWASP — SQL Injection](https://owasp.org/www-community/attacks/SQL_Injection)

---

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
- [ ] Day 11–24 — Upcoming

**Overall Progress: 10/24 challenges completed (41.7%).**

---

**My takeaway:** A single unsafe SQL query can allow an attacker to bypass authentication. Parameterised queries and prepared statements are essential for ensuring user input remains data rather than executable SQL.

*Personal learning notes from TryHackMe Advent of Cyber 2026 — Let Myself In.*

#TryHackMe #AdventOfCyber2026 #SQLInjection #SQLi #WebSecurity #AuthenticationBypass #CyberSecurity #InfoSec

---

## Related write-ups

[Day 09 write-up](../day-09/index.md) · [Advent of Cyber homepage](../index.md) · [Day 11 write-up](../day-11/index.md)

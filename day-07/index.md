---
title: "Day 07: Web Page, DNS and HTTP Investigation"
description: "Investigate HTML, CSS, JavaScript, DNS resolution and HTTP GET/POST behaviour to understand the suspicious Wareville web page."
permalink: /day-07/
tags:
  - "TryHackMe"
  - "Advent of Cyber 2026"
  - "Web Security"
  - "HTML"
  - "CSS"
  - "JavaScript"
  - "HTTP"
---

# Day 07: Web Page, DNS and HTTP Investigation

## Learning focus

This walkthrough connects browser-rendered HTML, CSS and JavaScript with DNS resolution and HTTP request behaviour. It helps readers distinguish what the browser receives from what the web server processes.

> **Platform:** TryHackMe  
> **Event:** Advent of Cyber 2026  
> **Day:** 07  
> **Room:** Home (Page) Alone  
> **Status:** Completed — 100%  
> **Topics:** HTML, CSS, JavaScript, DNS, HTTP, GET and POST Requests, HTTP Headers, Web Fundamentals

---

## 1. Introduction

Day 7 of TryHackMe Advent of Cyber 2026 focuses on web fundamentals and investigating the suspicious website used in the phishing campaign that tricked Wareville's employees into taking a holiday.

The suspicious link from the previous day's investigation was:

```text
https://tbfc-holiday-2026.thm/confirm
```

The goal was to understand how the website works, inspect its underlying HTML and CSS, and investigate how a browser communicates with a web server.

## 2. Learning Objectives

- Understand the building blocks of a web page: HTML, CSS and JavaScript.
- Learn how browsers locate websites through DNS.
- Understand HTTP requests and responses.
- Explore GET and POST methods.
- Identify HTTP headers and response status codes.
- Investigate the malicious holiday website.

---

## 3. Task 1 — Introduction

The story introduces McSkidy's investigation into the suspicious holiday email and its embedded URL.

The task explained the scenario and learning objectives.

**Status:** Completed — no answer required.

---

## 4. Task 2 — How a Web Page Is Made

### 4.1 The Three Building Blocks of a Website

Web browsers use three main technologies to display modern websites.

| Technology | Purpose |
|---|---|
| HTML | Defines the structure and content |
| CSS | Controls appearance, colours and layout |
| JavaScript | Adds animation and interactivity |

### 4.2 HTML — HyperText Markup Language

HTML defines the structure of a webpage.

It uses tags to identify different elements, such as:

- `<h1>` — heading
- `<p>` — paragraph
- `<img>` — image
- `<form>` — form
- `<input>` — input field

Example:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <title>AoC Website</title>
</head>
<body>
    <h2>Welcome to Wareville!</h2>
    <p>Welcome to our town.</p>
</body>
</html>
```

The `<head>` contains page information, while the `<body>` contains the content displayed in the browser.

### 4.3 CSS — Cascading Style Sheets

CSS controls how HTML elements look.

It can define:

- Background colours.
- Text colours.
- Font families.
- Element sizes.
- Alignment and spacing.

The phishing website contained this CSS:

```css
body {
    background: #fdf6e3;
    font-family: Arial;
}

h1 {
    color: #1a4731;
}

button {
    background: #c9a84c;
    color: #1a4731;
}
```

**Important observation:** The actual phishing page's background colour was `#fdf6e3`. The lesson also showed a separate example using `#f0f4f8`, which was not the correct answer for the phishing page.

### 4.4 JavaScript

JavaScript adds interactivity to web pages.

It can be used for:

- Animations.
- Pop-ups.
- Notifications.
- Interactive forms.
- Dynamic content.

Without JavaScript, a page can still display HTML and CSS, but interactive functionality may be limited.

### 4.5 Investigating the Phishing Form

The malicious website presented itself as a TBFC Holiday Gift Portal.

It requested information including:

1. Full name.
2. Department or team.
3. Systems and applications used daily.
4. Current system password.
5. Security tools used by the employee's team.

The form contained:

```html
<form method="POST" action="/submit">
```

This means that submitting the form sends a POST request to the `/submit` endpoint.

The password field was:

```html
<input type="password" />
```

The field's purpose was to collect the employee's current system password.

**Security red flag:** A legitimate HR holiday confirmation form should not ask employees to disclose their existing system password.

A password input only masks the characters displayed on screen. It does not make sending the password to an untrusted website safe.

### Task 2 — Answers

| Question | Accepted answer |
|---|---|
| Language defining webpage structure | `HTML` |
| Website background hex value | `#fdf6e3` |
| Language used for animation and interactivity | `JavaScript` |

---

## 5. Task 3 — GET Bandits and Their Site

This task introduced the GET Bandits, Echo and Techno, and explained the process behind locating and communicating with a website.

### 5.1 DNS — Domain Name System

When a user enters a domain name into a browser, the browser needs to locate the server hosting that website.

DNS translates human-readable domain names into IP addresses.

For example:

```text
Domain:
tbfc-holiday-2026.thm

IP Address:
10.10.87.42
```

This allows the browser to connect to the correct server.

### 5.2 How a Browser Loads a Website

The website-loading process can be represented as:

```text
User enters website URL
          |
          v
Browser performs DNS lookup
          |
          v
DNS returns server IP address
          |
          v
Browser connects to the server
          |
          v
Browser sends HTTP request
          |
          v
Server processes request
          |
          v
Server returns HTTP response
          |
          v
Browser displays the webpage
```

### 5.3 HTTP — Hypertext Transfer Protocol

HTTP defines how browsers and web servers communicate.

The browser sends a request, and the server returns a response.

The room introduced three HTTP methods:

| Method | Purpose |
|---|---|
| GET | Requests a resource from a server |
| POST | Sends data to a server |
| DELETE | Requests deletion of a resource |

### 5.4 GET Request

When an employee opened the malicious URL, the browser made an HTTP GET request.

Example:

```http
GET /confirm HTTP/1.1
Host: tbfc-holiday-2026.thm
User-Agent: Mozilla/5.0
```

The GET method was used to request the phishing page.

### 5.5 POST Request

When an employee clicked the "Claim My Gift" button, the browser sent the form information to the server using POST.

The form specified:

```html
<form method="POST" action="/submit">
```

The POST request could send the information entered into the form, including confidential employee details and the requested password.

### 5.6 HTTP Headers

HTTP headers provide additional information about a request or response.

One important request header is:

```http
User-Agent: Mozilla/5.0
```

The User-Agent header describes the client making the request, such as information about its browser and operating system.

### 5.7 HTTP Status Codes

A server returns an HTTP status code to indicate the result of a request.

Examples:

| Status code | Meaning |
|---|---|
| `200` | OK — request succeeded |
| `404` | Not Found |
| `500` | Internal Server Error |

The malicious website returned:

```http
HTTP/1.1 200 OK
```

This means the server successfully handled the request. It does not mean that the website itself is trustworthy.

### 5.8 HTTPS

HTTPS is the secure version of HTTP.

It encrypts communication between the browser and server, helping prevent unauthorised parties from reading data transmitted over the connection.

However, HTTPS does not automatically make a website legitimate. A phishing website can also use HTTPS.

### Task 3 — Answers

| Question | Accepted answer |
|---|---|
| IP address of malicious `tbfc-holiday-2026.thm` | `10.10.87.42` |
| User-Agent header provided by the browser | `Mozilla/5.0` |
| HTTP status code returned by the web server | `200` |

---

## 6. Complete Answer Summary

| Task | Question | Answer |
|---|---|---|
| Task 2 | HTML webpage structure language | `HTML` |
| Task 2 | Website background colour | `#fdf6e3` |
| Task 2 | Language for interactivity | `JavaScript` |
| Task 3 | Malicious domain IP address | `10.10.87.42` |
| Task 3 | User-Agent header | `Mozilla/5.0` |
| Task 3 | HTTP response status | `200` |

**Room status:** Completed — 100%.

---

## 7. Key Learnings

- HTML defines the structure of web pages.
- CSS controls webpage appearance and styling.
- JavaScript provides interactivity.
- DNS resolves domain names into IP addresses.
- GET requests retrieve resources from servers.
- POST requests submit data to servers.
- HTTP headers provide additional request information.
- HTTP status code `200` represents a successful request.
- HTTPS encrypts communication, but does not guarantee that a website is trustworthy.
- Phishing websites can imitate legitimate HR portals to collect sensitive employee information.

## 8. Security Takeaways

The malicious holiday website demonstrated several important security warning signs:

1. It requested an existing system password through an unexpected HR form.
2. It collected information about employee roles, applications and security tools.
3. It used an attractive holiday reward to encourage employees to submit information.
4. Its form sent information to a server using POST.

Before submitting information to a website, always verify its domain, purpose and legitimacy.

## References

- [MDN — HTTP overview](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Overview)
- [MDN — DNS overview](https://developer.mozilla.org/en-US/docs/Glossary/DNS)

## 9. Advent of Cyber 2026 Progress

- [x] Day 01 — Who's Home?
- [x] Day 02 — Key Under the Mat
- [x] Day 03 — Gone Phishing
- [x] Day 04 — /home Alone
- [x] Day 05 — Open House
- [x] Day 06 — hLLM Alone
- [x] Day 07 — Home (Page) Alone
- [ ] Day 08–24 — Upcoming

**Overall progress: 7/24 rooms completed (29.2%).**

---

**My takeaway:** Understanding how websites communicate with servers is essential for cybersecurity. A convincing webpage can hide a malicious purpose, so inspecting its code, URL, requests and behaviour can reveal important warning signs.

*Personal learning notes from TryHackMe Advent of Cyber 2026 — Home (Page) Alone.* 

#TryHackMe #AdventOfCyber2026 #WebSecurity #HTML #CSS #JavaScript #HTTP #DNS #CyberSecurity #InfoSec

---

## Related write-ups

[Day 06 write-up](../day-06/index.md) · [Advent of Cyber homepage](../index.md) · [Day 08 write-up](../day-08/index.md)

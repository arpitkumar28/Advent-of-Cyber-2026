---
title: "SQ2: Box Office MP4 and ELF Forensics"
description: "Recover hidden ELF data from an MP4 container, reconstruct an executable and run the recovered binary to validate the final finding."
permalink: /side-quests/sq2-box-office/
tags:
  - TryHackMe
  - Advent of Cyber 2026
  - Cypher Creek
  - SideQuest
  - File Forensics
  - MP4
  - ELF
  - Linux
---

# SQ2: Box Office MP4 and ELF Forensics

## Learning focus

This page shows how to preserve container evidence, locate hidden ELF bytes, reconstruct a binary and validate the recovered executable before relying on its embedded result.

> **The Bandit Yeti sent a video message. Look deep within.**

| Challenge Detail | Information |
|---|---|
| Platform | TryHackMe |
| Event | Advent of Cyber 2026 — Cypher Creek |
| Room | SQ2: Box Office |
| Category | File Forensics |
| Difficulty | Medium |
| Points | 30 |
| Status | Completed — 100% |
| Main File | MP4 video |
| Primary Concepts | MP4 Analysis, ELF Recovery, Binary Forensics |

---

## 1. Introduction

In **SQ2: Box Office**, the Bandit Yeti sends a mysterious video message containing a hidden clue.

The objective is to investigate the video file, discover the concealed data, recover an executable, and solve the puzzle launched by that executable to obtain the Yeti's code.

Unlike traditional TryHackMe machine-based rooms, this challenge does not provide a target machine.

The investigation focuses entirely on the downloaded video file.

This challenge introduced me to file-container inspection, ELF file identification, binary reconstruction, and executable analysis.

## 2. Objective

Recover the hidden code from the Yeti's video message.

The required answer format is:

```text
ABC-DEFGH
```

The final code must contain three letters, a hyphen, and five letters.

**Scope:** The supplied video message only.

## 3. Tools Used

| Tool | Purpose |
|---|---|
| Linux | File analysis and executable execution |
| Python 3 | Binary inspection and file reconstruction |
| `file` | File-type identification |
| `ffprobe` | Video metadata inspection |
| `readelf` | ELF header analysis |
| TryHackMe AttackBox | Compatible Linux environment |

## 4. Initial File Investigation

After downloading the challenge video, I started by identifying the file type and examining its metadata.

```bash
file message.mp4
```

Inspect the media information:

```bash
ffprobe -hide_banner message.mp4
```

The uploaded video used for this investigation had the following properties:

| Property | Value |
|---|---|
| Container | MP4 |
| Resolution | 1920 × 1080 |
| Frame rate | 25 FPS |
| Duration | 46.12 seconds |
| Video codec | H.264 |
| Audio codec | AAC |

An MP4 file is made up of structured components known as **boxes**, sometimes called atoms.

Each box contains information such as its size, type, and payload.

The important clue was that the video contained more than ordinary video and audio data.

## 5. Finding the Hidden Data

The Yeti's message contains several hints:

- "Look deep within" — investigate the file itself.
- "First bytes you bend" — modify the beginning of the file.
- "Sixty-four runes" — look for a 64-byte header.
- "The elf beneath" — identify the hidden ELF executable.

Further inspection revealed a trailing MP4 `free` box.

Its payload contained a message followed by hexadecimal data.

The hexadecimal sequence began with:

```text
7f454c46
```

These bytes represent the ELF magic signature.

**ELF** stands for Executable and Linkable Format. It is commonly used for Linux executables and other binary files.

The hidden hexadecimal data represents a complete 64-byte ELF header.

## 6. Understanding the Recovery Technique

The challenge's message provides the essential recovery instruction:

The hidden ELF header must replace the first 64 bytes of the original video.

The important distinction is that the complete executable is not simply the small hexadecimal payload.

The remaining data in the original MP4 must be preserved.

The reconstruction process is:

1. Inspect the MP4 box structure.
2. Find the trailing `free` box.
3. Locate the embedded hexadecimal ELF header.
4. Decode the hexadecimal data into bytes.
5. Validate the 64-byte header.
6. Replace the first 64 bytes of the original file.
7. Save the reconstructed file separately.

The original video should remain unchanged.

## 7. Recovering the Executable

The following commands demonstrate the recovery workflow using a Python recovery script.

Save the recovery script as:

```text
solve_box_office.py
```

Run it against the downloaded video:

```bash
python3 solve_box_office.py message.mp4
```

The script should produce:

```text
message_recovered
```

The recovered file is the original video data with the hidden 64-byte ELF header restored at the beginning.

Make sure to work with a separate output file rather than modifying the original evidence.

## 8. Validating the Recovered ELF

After reconstruction, identify the recovered file:

```bash
file message_recovered
```

The recovered file was identified as:

```text
ELF 64-bit LSB executable, x86-64,
version 1 (SYSV), statically linked, no section header
```

Next, examine the ELF header:

```bash
readelf -h message_recovered
```

The recovered header confirmed the following:

| ELF Property | Value |
|---|---|
| ELF Class | ELF64 |
| Data Encoding | Little Endian |
| Type | EXEC (Executable file) |
| Machine | Advanced Micro Devices X86-64 |
| Entry Point | `0xd63e16` |
| ELF Header Size | 64 bytes |

This confirmed that the reconstructed file was an ELF64 executable for the Linux x86-64 architecture.

**Environment note:** The executable is intended for Linux x86-64. Use the TryHackMe AttackBox or a compatible isolated environment. It will not run natively as an x86-64 Linux binary on an Apple Silicon Mac.

## 9. Running the Hidden Game

After recovering the executable, run:

```bash
chmod +x message_recovered
./message_recovered
```

The program launches a terminal-based Sokoban-style puzzle.

The game instructions explain that crates labelled A, B, C, and D must be pushed onto the letter tiles.

The final positions must ascend from left to right.

The resulting letters form the required answer.

The game is a useful reminder that recovering a hidden executable is only one part of an investigation. Understanding and interacting with the recovered program is also necessary to complete the challenge.

## 10. Final Answer

<details>
<summary>Click to reveal the accepted answer</summary>

```text
BCA-BGHCD
```

The answer was submitted successfully and accepted by TryHackMe.

The room progress subsequently showed **100% completion**.

</details>

**Important:** This challenge does not use the standard `THM{...}` flag format. It requires the specific `ABC-DEFGH` code format.

## 11. What I Learned

Through this challenge, I practised:

- Inspecting MP4 files beyond their visible media content.
- Understanding the structure of MP4 container boxes.
- Identifying hidden data inside a file.
- Recognising ELF magic bytes.
- Understanding a 64-byte ELF header.
- Reconstructing a binary by restoring its header.
- Using Python for binary file manipulation.
- Identifying executable formats with `file`.
- Inspecting ELF metadata using `readelf`.
- Analysing and solving an embedded terminal puzzle.

## 12. SOC Analyst / Blue Team Relevance

This challenge connects with several practical file-forensics tasks that can be useful in a SOC environment.

An analyst should not blindly trust a file extension when examining suspicious attachments.

For example, a file presented as a normal media document may contain unexpected structures or embedded executable data.

The techniques practised in this challenge relate to:

**File Triage**
- Identifying actual file types.
- Comparing file extensions with file signatures.
- Inspecting container structures.

**Digital Forensics**
- Identifying unexpected embedded data.
- Preserving original evidence.
- Working with reconstructed copies.
- Recording investigation findings.

**Incident Response**
- Recognising suspicious file characteristics.
- Collecting evidence for further investigation.
- Documenting reproducible analysis steps.

Finding an embedded executable is a reason to investigate further. It does not independently prove that the file is malicious.

Context, provenance, and further analysis are necessary before making that conclusion.

## 13. Evidence and Screenshots

The following evidence can be added to make this writeup more complete:

- [ ] Initial MP4 file identification.
- [ ] MP4 metadata inspection using `ffprobe`.
- [ ] Hidden `free` box and hexadecimal ELF header.
- [ ] Python recovery process.
- [ ] Recovered ELF identification using `file`.
- [ ] ELF header inspection using `readelf`.
- [ ] Screenshot of the puzzle.
- [ ] Screenshot showing the completed TryHackMe room at 100%.

**Note:** Use your own screenshots from the lab. Do not upload the original challenge video or recovered executable into the public repository.

## 14. Conclusion

SQ2: Box Office was an interesting file-forensics challenge that required looking beyond the visible contents of a video.

The investigation involved identifying a hidden ELF header, reconstructing the executable, validating its structure, and solving the embedded puzzle.

More importantly, it reinforced an essential defensive-security habit: inspect the actual structure of a file instead of relying only on its extension or appearance.

**Challenge completed successfully — 100%.**

---

## Challenge References

- [TryHackMe — SQ2: Box Office](https://tryhackme.com/room/sq2-box-office-4npjbgdt)
- [TryHackMe Advent of Cyber 2026](https://tryhackme.com/adventofcyber26)
- [My TryHackMe Profile](https://tryhackme.com/p/ArpitKumar28)
- [My GitHub Profile](https://github.com/arpitkumar28)
- [Advent of Cyber 2026 Repository](https://github.com/arpitkumar28/Advent-of-Cyber-2026)

---

*Part of my hands-on cybersecurity learning journey, documenting practical labs and developing skills toward a SOC Analyst L1 / Blue Team career.*

---

## Related write-ups

[Cypher Creek SideQuest index](../../index.md) · [Previous SideQuest: SQ1](../sq1-the-unwinnable-game/index.md) · [Day 24 final showdown](../../day-24/index.md) · [Next SideQuest: SQ3](../sq3-doctors-orders/index.md)

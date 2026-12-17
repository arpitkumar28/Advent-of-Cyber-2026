---
title: "TryHackMe Advent of Cyber 2026 Day 17: Unwrap the Evidence | Digital Forensics"
description: "Complete Day 17 walkthrough covering JPEG file signature repair, EXIF metadata analysis, GPS investigation, hidden ZIP archive detection, and digital forensics."
permalink: /day-17/
tags:
  - TryHackMe
  - Advent of Cyber 2026
  - Unwrap the Evidence
  - Digital Forensics
  - JPEG
  - EXIF Metadata
  - Binwalk
  - File Signatures
  - Steganography
  - SOC
  - Blue Team
---

# 🎄 TryHackMe Advent of Cyber 2026 — Day 17: Unwrap the Evidence

<p align="center">
  <img src="https://img.shields.io/badge/TryHackMe-Advent%20of%20Cyber%202026-red?style=for-the-badge&logo=tryhackme" alt="TryHackMe Advent of Cyber 2026" />
  <img src="https://img.shields.io/badge/Day-17-blue?style=for-the-badge" alt="Day 17" />
  <img src="https://img.shields.io/badge/Category-Digital%20Forensics-purple?style=for-the-badge" alt="Digital Forensics" />
</p>

**Platform:** TryHackMe  
**Event:** Advent of Cyber 2026  
**Day:** 17  
**Room:** Unwrap the Evidence  
**Category:** Digital Forensics · File Signatures · EXIF Metadata · Embedded Files  
**Primary Evidence:** `grid_dump`  
**Recovered Archive:** `orders.txt`  
**Primary Focus:** Digital Forensics and Hidden-Data Investigation  
**Investigation Status:** ✅ Evidence recovered across all four tasks  
**Room Completion:** Confirm 100% on the TryHackMe dashboard after submitting all answers.

---

## 📌 1. Introduction

In Day 17 of TryHackMe Advent of Cyber 2026, I investigated a corrupted evidence file connected to the GET Bandits attack on Wareville.

The investigation began with a file named `grid_dump`, which Linux could not initially identify as an image.

Instead of trusting the filename or extension, I examined the file's hexadecimal contents and identified clues indicating that it was originally a JPEG image.

After repairing its corrupted file signature, I recovered information from the image's EXIF metadata and discovered that the image contained another hidden file.

The embedded file was an encrypted ZIP archive. By examining readable strings in the image, I discovered the archive password and successfully extracted a hidden note containing additional incident information.

The investigation demonstrated how digital forensic analysts can recover information from seemingly ordinary or corrupted files.

The practical objectives were to:

- Identify and repair a corrupted JPEG file signature.
- Understand magic bytes and hexadecimal file analysis.
- Extract timestamps and GPS coordinates from EXIF metadata.
- Identify the city associated with the recovered GPS location.
- Search binary files for readable strings.
- Detect embedded archives using Binwalk.
- Recover a password-protected ZIP archive hidden inside an image.
- Read the recovered note and identify the incident clues.

This room connects directly to digital forensics, incident response, and SOC investigations.

---

## 🎯 2. Learning Objectives

Through this room, I practised the following skills:

- Understand file signatures and magic bytes.
- Identify file types using the Linux `file` command.
- Inspect binary files using `xxd`.
- Repair corrupted file headers using `hexedit`.
- Understand JPEG and JFIF signatures.
- Extract EXIF metadata using ExifTool.
- Recover original image timestamps.
- Convert GPS coordinates into decimal format.
- Identify suspicious information using `strings`.
- Detect embedded file structures using `binwalk`.
- Extract password-protected ZIP archives.
- Analyse recovered notes and correlate forensic evidence.
- Understand how attackers can hide information inside apparently normal files.

---

## 🖥️ 3. Lab Environment

| Detail | Information |
|---|---|
| Platform | TryHackMe |
| Event | Advent of Cyber 2026 |
| Challenge | Day 17 |
| Room | Unwrap the Evidence |
| Operating Environment | Ubuntu |
| Evidence Directory | `~/Desktop` |
| Evidence Filename | `grid_dump` |
| Recovered File | `orders.txt` |
| Investigation Type | Digital Forensics |
| Tools Used | file, xxd, hexedit, exiftool, strings, binwalk, unzip |

### 3.1 Evidence File

The room provided the following evidence file:

```text
grid_dump
```

I moved to the Desktop directory:

```bash
cd ~/Desktop
```

Then listed the available files:

```bash
ls -lah
```

The `grid_dump` file was present in the directory.

---

# 🔍 4. Task 1 — Introduction

The room introduces the digital forensics investigation.

The GET Bandits blacked out Wareville, and McSkidy recovered a corrupted evidence file.

The file was not immediately recognisable as a normal image. The objective was to restore the evidence, inspect its metadata, and uncover information hidden inside it.

The investigation introduced three important areas of digital forensics:

**File Recovery**

A file's internal signature can reveal its original format, even when its header has been damaged.

**Metadata Analysis**

Images may contain timestamps and GPS coordinates that help investigators establish a timeline and identify a location.

**Hidden-Data Analysis**

Files can contain additional data appended or embedded inside them. Tools such as `strings` and `binwalk` can help identify and recover this information.

**Task 1:** ✅ Introduction completed.

---

# 🧩 5. Task 2 — Bringing the Evidence Back to Life

The first technical challenge was to recover the corrupted image.

The evidence file was named:

```text
grid_dump
```

## 5.1 Identify the File Type

I started by using the Linux `file` command:

```bash
file grid_dump
```

**Output:**

```text
grid_dump: data
```

Linux identified the file only as `data`.

This indicated that the system could not recognise its format from the available file header.

However, this did not mean the file was completely unusable.

The file could still contain valid image data, even if its signature had been damaged.

## 5.2 Inspect the Hexadecimal Contents

To investigate the file further, I used `xxd`:

```bash
xxd grid_dump | head -10
```

The beginning of the file contained:

```text
0000 00e0 0010 4a46 4946
```

The important part was:

```text
4A 46 49 46
```

When interpreted as ASCII, these hexadecimal bytes represent:

```text
JFIF
```

JFIF stands for JPEG File Interchange Format.

This was an important clue indicating that the original file was likely a JPEG image.

## 5.3 Understanding JPEG Magic Bytes

A normal JPEG file commonly begins with the following three bytes:

```text
FF D8 FF
```

These bytes identify the JPEG format.

They are called:

- Magic bytes.
- File signature.
- File header signature.

Applications use file signatures to help recognise file types.

The file extension alone is not sufficient to prove a file's actual format.

For example, renaming a text file to `photo.jpg` does not turn it into a JPEG image.

## 5.4 Repair the Corrupted JPEG Header

I opened the evidence file using `hexedit`:

```bash
hexedit grid_dump
```

I repaired the first three bytes to match the JPEG signature:

```text
FF D8 FF
```

After saving the modifications, I checked the file again:

```bash
file grid_dump
```

**Result:**

The file was now recognised as JPEG image data using the JFIF standard.

The recovered image metadata also identified an image resolution of:

```text
1200x924
```

The file was successfully recognised as a JPEG image.

## 5.5 Recover the Operation Name

The operation name recovered during this task was:

```text
OPERATION-BLACKOUT
```

This was the operation associated with the GET Bandits incident.

## 5.6 Task 2 — Final Answers

| Question | Answer |
|---|---|
| What did the `file` command report initially? | `data` |
| What was the original file type? | `JPEG` |
| Which magic bytes were restored? | `FF D8 FF` |
| What was the operation name? | `OPERATION-BLACKOUT` |

**Task 2:** ✅ Evidence file successfully repaired.

### What I Learned

- The `file` command identifies file formats using their contents.
- `xxd` helps investigate the hexadecimal representation of a file.
- `hexedit` allows direct modification of binary data.
- JPEG magic bytes are important for identifying JPEG files.
- File extensions should never be trusted as the only method of file identification.

---

# 📍 6. Task 3 — What the File Remembers

After repairing the image, the next step was to examine the metadata embedded inside it.

This task introduced EXIF metadata analysis.

## 6.1 What Is Metadata?

Metadata means data about data.

A photograph contains the actual image pixels, but it may also contain additional information about the photograph.

This information can include:

- Original capture date and time.
- GPS latitude.
- GPS longitude.
- Camera model.
- Image dimensions.
- Software used to modify the image.

The EXIF standard stores much of this information in digital photographs.

For investigators, metadata can provide important clues about when and where an image was captured.

## 6.2 Read Image Metadata Using ExifTool

The room's example used:

```bash
exiftool seized_photo.jpg
```

However, that example filename was not present in my Desktop directory.

My actual evidence file was:

```text
grid_dump
```

Therefore, I used:

```bash
exiftool grid_dump
```

The command successfully displayed the image metadata.

Important information from the output:

```text
File Type                 : JPEG
File Type Extension       : jpg
MIME Type                 : image/jpeg
JFIF Version              : 1.01

Date/Time Original        : 2026:12:15 03:47:22

GPS Version ID            : 2.3.0.0
GPS Latitude Ref          : North
GPS Longitude Ref         : West

GPS Latitude              : 51 deg 30' 26.64" N
GPS Longitude             : 0 deg 7' 40.08" W

GPS Position              : 51 deg 30' 26.64" N, 0 deg 7' 40.08" W

Image Width               : 1200
Image Height              : 924
```

Two important clues were discovered:

1. The original capture timestamp.
2. The GPS coordinates of the image.

## 6.3 Extract the Original Date and Time

Instead of displaying all metadata, I extracted only the original capture timestamp:

```bash
exiftool -DateTimeOriginal grid_dump
```

**Output:**

```text
Date/Time Original : 2026:12:15 03:47:22
```

The recovered timestamp was:

```text
2026:12:15 03:47:22
```

The `DateTimeOriginal` field records the original capture date and time.

The metadata did not specify a timezone, so I preserved the timestamp exactly as recorded.

## 6.4 Extract GPS Coordinates

Next, I extracted the GPS position:

```bash
exiftool -GPSPosition grid_dump
```

**Output:**

```text
GPS Position : 51 deg 30' 26.64" N, 0 deg 7' 40.08" W
```

The coordinates were displayed in degrees, minutes, and seconds.

Most mapping services can work with decimal coordinates, so the room introduces the following ExifTool option:

```bash
exiftool -c "%.6f" -GPSPosition grid_dump
```

This requests GPS coordinates formatted to six decimal places.

## 6.5 Convert GPS Coordinates

The recovered GPS position was:

```text
51 deg 30' 26.64" N, 0 deg 7' 40.08" W
```

After conversion into decimal coordinates:

```text
Latitude:  51.507400
Longitude: 0.127800
```

Because the longitude reference was West, I added a negative sign.

The final coordinates for Google Maps were:

```text
51.507400, -0.127800
```

### Understanding GPS Coordinate Signs

| Direction | Decimal Sign |
|---|---|
| North (N) | Positive |
| South (S) | Negative |
| East (E) | Positive |
| West (W) | Negative |

This matters because incorrectly entering a West or South coordinate can point to a different geographical location.

## 6.6 Identify the City

I entered the recovered decimal coordinates into a mapping service.

The location pointed to:

```text
London
```

**Location:** London, United Kingdom.

The GPS coordinates provided a geographical clue associated with the evidence.

## 6.7 Task 3 — Final Answers

| Question | Answer |
|---|---|
| What is the original date and time the photograph was taken? | `2026:12:15 03:47:22` |
| Which city do the GPS coordinates point to? | `London` |

**Task 3:** ✅ Timestamp and geographical location recovered.

### What I Learned

- EXIF metadata can reveal information not visible in the photograph itself.
- `exiftool` makes it possible to extract specific metadata fields.
- GPS coordinates can help investigators identify geographical locations.
- The `-c "%.6f"` option formats GPS coordinates into decimal form.
- West and South coordinates require negative signs in decimal notation.
- Metadata is useful investigative evidence, but a timestamp or GPS field should not automatically be treated as proof of an event's exact circumstances.

---

# 🗝️ 7. Task 4 — The Bandits' Hidden Stash

The final investigation focused on data hidden inside the repaired JPEG.

Attackers may hide readable notes or entire files inside other files.

A normal image viewer may display the photograph without showing the additional content.

To investigate this possibility, I used two important tools:

- `strings`
- `binwalk`

The recovered archive was password-protected, so I also used `unzip`.

## 7.1 Search for Readable Strings

I started by running:

```bash
strings grid_dump
```

The command scans through the binary contents and prints sequences that can be interpreted as readable text.

Most of the output contained random-looking characters and fragments from the image data.

However, two important clues appeared:

```text
orders.txt
orders.txt
GET Bandits note: vault key is bl4ck0ut
```

The important findings were:

**Suspicious filename:**

```text
orders.txt
```

**Recovered password clue:**

```text
bl4ck0ut
```

The filename suggested that another file might be embedded inside the JPEG.

The note revealed the possible password for that hidden file.

## 7.2 Identify Hidden Files Using Binwalk

Next, I used `binwalk`:

```bash
binwalk grid_dump
```

This tool searches for known file signatures and identifies embedded file structures.

**Relevant output:**

```text
DECIMAL       HEXADECIMAL     DESCRIPTION
--------------------------------------------------------------------------------
0             0x0             JPEG image data, JFIF standard 1.01
30            0x1E            TIFF image data, big-endian, offset of first image directory: 8
600587        0x92A0B         Zip archive data, encrypted at least v2.0 to extract, compressed size: 86, uncompressed size: 75, name: orders.txt
600837        0x92B05         End of Zip archive, footer length: 22
```

The most important entry was:

```text
Zip archive data, encrypted at least v2.0 to extract
```

This confirmed that an encrypted ZIP archive was embedded inside the JPEG.

### Important Findings

| Field | Value |
|---|---|
| Embedded File Type | ZIP archive |
| Archive Filename | `orders.txt` |
| Decimal Offset | `600587` |
| Hexadecimal Offset | `0x92A0B` |
| Archive Protection | Encrypted |
| Uncompressed Size | 75 bytes |

The embedded ZIP archive was discovered at offset `600587`.

This was the key evidence confirming that the JPEG contained another file.

## 7.3 Attempt to Extract the Archive

I first attempted to extract the archive without a password:

```bash
unzip grid_dump
```

The terminal displayed:

```text
Archive:  grid_dump
warning [grid_dump]:  600587 extra bytes at beginning or within zipfile
(attempting to process anyway)
[grid_dump] orders.txt password:
```

The archive requested a password.

The warning appeared because the ZIP archive was embedded inside the JPEG, meaning the image data appeared before the archive data.

The password clue had already been discovered through the `strings` command.

## 7.4 Use the Recovered Password

The password found inside the image was:

```text
bl4ck0ut
```

I used it to extract the hidden archive:

```bash
unzip -P 'bl4ck0ut' grid_dump
```

**Output:**

```text
Archive:  grid_dump
warning [grid_dump]:  600587 extra bytes at beginning or within zipfile
(attempting to process anyway)
inflating: orders.txt
```

The archive extraction succeeded.

The recovered file was:

```text
orders.txt
```

The ZIP warning was expected because the archive was embedded within the JPEG.

## 7.5 Read the Recovered Note

After extraction, I checked the files:

```bash
ls -lah
```

Then I read the recovered note:

```bash
cat orders.txt
```

**Recovered contents:**

```text
GET Bandits C2 server: 10.10.13.37 | disable grid lockout to restore power
```

The note revealed two important pieces of information.

### Finding 1 — GET Bandits Control Server

The recovered note identified the following address as the GET Bandits' C2 server:

```text
10.10.13.37
```

C2 stands for Command and Control.

In cybersecurity, a command-and-control server is infrastructure used by an attacker to communicate with compromised systems.

This IP address is recorded as a clue from the TryHackMe training evidence. I did not independently verify that it was a live or reachable server.

### Finding 2 — Power Restoration Instruction

The recovered note also stated:

```text
disable grid lockout
```

This was the instruction required to restore the power in the room's scenario.

## 7.6 Task 4 — Final Answers

| Question | Answer |
|---|---|
| What password was hidden inside the file? | `bl4ck0ut` |
| According to Binwalk, what type of file was hidden inside the image? | `ZIP` |
| What is the GET Bandits' C2 server IP address in the note? | `10.10.13.37` |
| What must be disabled to restore the power? | `grid lockout` |

**Task 4:** ✅ Hidden archive extracted and note recovered.

### What I Learned

- `strings` can reveal readable text hidden among binary data.
- `binwalk` can identify files embedded inside other file formats.
- Archives can be appended to images without changing how the image appears in a normal viewer.
- A ZIP archive can be encrypted even when embedded inside a JPEG.
- Password clues may be discoverable through other parts of the evidence.
- Extracted files can contain additional information relevant to an investigation.

---

# ✅ 8. Complete Room Answer Summary

The following table summarises the answers recovered during the investigation.

| Task | Question | Answer |
|---|---|---|
| Task 2 | What did `file` report initially? | `data` |
| Task 2 | What was the original file type? | `JPEG` |
| Task 2 | Which magic bytes were restored? | `FF D8 FF` |
| Task 2 | What was the operation name? | `OPERATION-BLACKOUT` |
| Task 3 | What was the original capture timestamp? | `2026:12:15 03:47:22` |
| Task 3 | Which city did the GPS coordinates identify? | `London` |
| Task 4 | What was the hidden archive password? | `bl4ck0ut` |
| Task 4 | What type of file was embedded? | `ZIP` |
| Task 4 | What was the C2 server IP in the note? | `10.10.13.37` |
| Task 4 | What needed to be disabled to restore power? | `grid lockout` |

<p align="center">
  <img src="https://img.shields.io/badge/Tasks-Investigated-success?style=for-the-badge" alt="Tasks investigated" />
  <img src="https://img.shields.io/badge/Focus-Digital%20Forensics-purple?style=for-the-badge" alt="Digital Forensics" />
</p>

**Investigation Result:** The corrupted JPEG was repaired, its metadata was recovered, an embedded encrypted ZIP archive was identified, and the hidden note was successfully extracted.

---

## 🛡️ 9. SOC Analyst L1 — Digital Forensics and Incident Response

This room demonstrates techniques that are relevant to SOC analysts, digital forensic investigators, and incident response teams.

### 9.1 Why File Signature Analysis Matters

Attackers may disguise files by changing their extensions or modifying their headers.

A SOC analyst should not rely only on a filename to determine the actual file type.

For example:

```text
invoice.jpg
```

The extension suggests an image, but the file could contain a different format or additional embedded data.

Useful checks include:

```bash
file suspicious_file
xxd suspicious_file | head
binwalk suspicious_file
```

These commands help identify unusual file structures.

### 9.2 Why EXIF Analysis Matters

Image metadata can provide investigative clues.

A forensic analyst may use EXIF data to:

- Establish a possible timeline.
- Identify a location associated with an image.
- Compare timestamps across different pieces of evidence.
- Investigate suspicious photographs.
- Correlate image metadata with other incident information.

However, metadata can be modified or removed. It should be correlated with other evidence rather than treated as independently conclusive.

### 9.3 Why Strings Analysis Matters

Binary files do not always contain only unreadable information.

Readable strings may reveal:

- Filenames.
- Embedded passwords.
- Internal messages.
- URLs.
- IP addresses.
- Configuration information.
- Other useful investigative clues.

Command:

```bash
strings suspicious_file
```

### 9.4 Why Binwalk Matters

`binwalk` is useful when a file may contain embedded data.

It can identify known signatures such as:

- ZIP archives.
- JPEG images.
- PNG images.
- Other file formats.

Command:

```bash
binwalk suspicious_file
```

It is particularly useful in firmware analysis, malware analysis, and digital forensics.

### 9.5 Recommended SOC Investigation Workflow

When an analyst receives a suspicious image or file, a reasonable workflow is:

1. Preserve the original evidence.
2. Record the source, acquisition details, and relevant timestamps.
3. Calculate a cryptographic hash.
4. Work on a forensic copy rather than modifying the original.
5. Identify the file type and inspect its signature.
6. Examine metadata and other embedded information.
7. Search for readable strings and embedded file structures.
8. Extract suspicious embedded files into a controlled analysis environment.
9. Inspect recovered content without executing unknown files.
10. Correlate the findings with other available evidence.
11. Document the investigation and preserve the results.

### 9.6 Useful Defensive Tools

| Tool | Purpose |
|---|---|
| `file` | Identify file types |
| `xxd` | Inspect hexadecimal data |
| `hexedit` | Modify binary bytes when recovery requires it |
| `exiftool` | Extract metadata |
| `strings` | Find readable text |
| `binwalk` | Identify embedded file structures |
| `unzip` | Extract ZIP archives |
| `sha256sum` | Calculate file hashes |

Forensic integrity is important. In a real investigation, avoid modifying the original evidence. Preserve a read-only copy and document every analysis or repair step.

---

## 💻 10. Useful Linux Commands Reference

| Command | Investigation Purpose |
|---|---|
| `cd ~/Desktop` | Move to the evidence directory |
| `ls -lah` | List files and details |
| `file grid_dump` | Identify the file format |
| `xxd grid_dump \| head -10` | Inspect the first bytes |
| `hexedit grid_dump` | Edit the file's hexadecimal bytes |
| `exiftool grid_dump` | Display image metadata |
| `exiftool -DateTimeOriginal grid_dump` | Extract the original timestamp |
| `exiftool -GPSPosition grid_dump` | Extract GPS position |
| `exiftool -c "%.6f" -GPSPosition grid_dump` | Format GPS coordinates in decimal form |
| `strings grid_dump` | Search for readable text |
| `binwalk grid_dump` | Identify embedded files |
| `unzip grid_dump` | Attempt to extract an embedded ZIP archive |
| `unzip -P 'bl4ck0ut' grid_dump` | Extract the encrypted archive |
| `cat orders.txt` | Read the recovered note |
| `sha256sum grid_dump` | Calculate the SHA-256 hash |

### Useful Investigation Examples

**Check file format:**

```bash
file grid_dump
```

**Inspect file signature:**

```bash
xxd grid_dump | head -10
```

**Extract important metadata:**

```bash
exiftool -DateTimeOriginal -GPSPosition grid_dump
```

**Find readable text:**

```bash
strings grid_dump
```

**Detect embedded files:**

```bash
binwalk grid_dump
```

**Read recovered note:**

```bash
cat orders.txt
```

---

## 🧠 11. Key Takeaways

1. File extensions do not always represent the actual file format.
2. Magic bytes help identify a file's original format.
3. JPEG files commonly begin with `FF D8 FF`.
4. The `file` command identifies formats based on file content.
5. `xxd` and `hexedit` are useful for hexadecimal inspection and recovery.
6. EXIF metadata may contain timestamps and GPS coordinates.
7. GPS coordinates must be interpreted with the correct North, South, East, and West references.
8. The `strings` command can reveal useful text hidden inside binary files.
9. `binwalk` can discover files embedded inside other files.
10. Password-protected archives may be concealed inside ordinary-looking images.
11. A recovered note may provide valuable investigative clues.
12. Preserving original evidence and documenting modifications are essential parts of forensic work.

---

## 📚 12. Skills Practised

| Skill | Practical Experience |
|---|---|
| File Signature Analysis | Identified and repaired a corrupted JPEG signature |
| Hexadecimal Analysis | Inspected file bytes with `xxd` |
| Binary File Editing | Used `hexedit` to restore magic bytes |
| EXIF Analysis | Recovered the original timestamp and GPS position |
| Geolocation | Converted GPS coordinates and identified London |
| String Analysis | Found a hidden password clue and filename |
| Embedded File Detection | Used `binwalk` to identify an encrypted ZIP archive |
| Archive Extraction | Recovered `orders.txt` using a password |
| Evidence Analysis | Identified an IP address and incident instruction |
| Digital Forensics | Combined multiple evidence sources into an investigation |

---

## 🏆 13. Day 17 Completion Summary

<p align="center">
  <img src="https://img.shields.io/badge/TryHackMe-Advent%20of%20Cyber%202026-red?style=for-the-badge&logo=tryhackme" alt="TryHackMe Advent of Cyber 2026" />
  <img src="https://img.shields.io/badge/Day-17-blue?style=for-the-badge" alt="Day 17" />
  <img src="https://img.shields.io/badge/Investigation-Evidence%20Recovered-success?style=for-the-badge" alt="Evidence recovered" />
</p>

| Achievement | Result |
|---|---|
| Room | Unwrap the Evidence |
| Evidence File | `grid_dump` |
| Corrupted File Recovered | JPEG |
| Original Timestamp | `2026:12:15 03:47:22` |
| Identified City | London |
| Hidden Archive | ZIP |
| Recovered File | `orders.txt` |
| Hidden Password | `bl4ck0ut` |
| C2 Address in Recovered Note | `10.10.13.37` |
| Power Restoration Instruction | `grid lockout` |

### What I Gained From This Room

- Practical experience recovering a corrupted image.
- Understanding of file signatures and magic bytes.
- Experience extracting EXIF metadata.
- Understanding of GPS-based forensic investigation.
- Experience discovering embedded files.
- Practical use of `strings` and `binwalk`.
- Experience extracting a password-protected archive.
- Better understanding of evidence correlation in digital forensics.

---

## ⚠️ Disclaimer

This walkthrough documents an educational investigation performed in the authorised TryHackMe Advent of Cyber lab environment.

The recovered IP address is reproduced as written in the challenge evidence. It is not an endorsement to connect to or interact with that address.

All techniques should be used only on systems and files for which appropriate authorisation has been granted.

---

<p align="center">
  <b>🎄 TryHackMe Advent of Cyber 2026 — Day 17: Unwrap the Evidence</b>
  <br />
  Digital Forensics · File Signatures · EXIF Metadata · Hidden Archives
  <br />
  Keep Learning. Keep Investigating. Keep Securing. 🔐
</p>

<p align="center">
  #TryHackMe #AdventOfCyber2026 #DigitalForensics #CyberSecurity #DFIR #SOCAnalyst #BlueTeam #Linux #ExifTool #Binwalk #InfoSec
</p>

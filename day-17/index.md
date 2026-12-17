---

title: "TryHackMe Advent of Cyber 2026 Day 17: Unwrap the Evidence | Digital Forensics"
description: "Complete Day 17 walkthrough covering JPEG file signature repair, EXIF metadata analysis, GPS investigation, hidden ZIP archive detection, and digital forensics."
permalink: /day-17/
tags:

- TryHackMe
- Advent of Cyber 2026
- Unwrap the Evidence
- Digital Forensics
- File Signatures
- EXIF Metadata
- JPEG
- Binwalk
- File Recovery
- SOC
- Blue Team

---

# 🎄 TryHackMe Advent of Cyber 2026 — Day 17: Unwrap the Evidence

\<p align="center">
&#x20; \<img src="[https://img.shields.io/badge/TryHackMe-Advent%20of%20Cyber%202026-red?style=for-the-badge&logo=tryhackme](https://img.shields.io/badge/TryHackMe-Advent%20of%20Cyber%202026-red?style=for-the-badge\&logo=tryhackme)" alt="TryHackMe Advent of Cyber 2026" />
&#x20; \<img src="[https://img.shields.io/badge/Day-17-blue?style=for-the-badge](https://img.shields.io/badge/Day-17-blue?style=for-the-badge)" alt="Day 17" />
&#x20; \<img src="[https://img.shields.io/badge/Category-Digital%20Forensics-purple?style=for-the-badge](https://img.shields.io/badge/Category-Digital%20Forensics-purple?style=for-the-badge)" alt="Digital Forensics" />
\</p>

**Platform:** TryHackMe
**Event:** Advent of Cyber 2026
**Day:** 17
**Room:** Unwrap the Evidence
**Category:** Digital Forensics · File Signatures · EXIF Metadata · Embedded Files
**Primary Evidence:** `grid_dump`
**Recovered Archive:** `orders.txt`
**Primary Focus:** Digital Forensics and Hidden-Data Investigation
**Write-up Status:** Complete

---

## 🎥 Day 17 — Video Walkthrough

Watch my TryHackMe Advent of Cyber 2026 Day 17 walkthrough.

\<p align="center">
&#x20; \<a href="[https://youtu.be/DVUDvMBvzsA](https://youtu.be/DVUDvMBvzsA)">
&#x20;   \<img
&#x20;     src="[https://img.youtube.com/vi/DVUDvMBvzsA/maxresdefault.jpg](https://img.youtube.com/vi/DVUDvMBvzsA/maxresdefault.jpg)"
&#x20;     alt="TryHackMe Advent of Cyber 2026 Day 17 — Unwrap the Evidence"
&#x20;     width="800"
&#x20;   />
&#x20; \</a>
\</p>

\<p align="center">
&#x20; \<a href="[https://youtu.be/DVUDvMBvzsA](https://youtu.be/DVUDvMBvzsA)">
&#x20;   ▶️ Watch the Complete Video on YouTube
&#x20; \</a>
\</p>

---

## 📌 1. Introduction

In Day 17 of TryHackMe Advent of Cyber 2026, I investigated a corrupted evidence file connected to the GET Bandits attack on Wareville.

The investigation began with a file named `grid_dump`, which Linux initially identified only as unknown data.

Instead of trusting the filename or extension, I examined the file's hexadecimal contents and discovered clues indicating that it was originally a JPEG image.

After repairing its corrupted file signature, I examined the image's EXIF metadata and recovered its original timestamp and geographical location.

The investigation did not stop there. I suspected that additional information might be hidden inside the image.

Using `strings` and `binwalk`, I discovered a password-protected ZIP archive embedded inside the JPEG. I recovered its password, extracted the archive, and read the hidden note.

The recovered note revealed the GET Bandits' stated command-and-control server address and an instruction related to restoring Wareville's power.

This room demonstrated how digital forensic investigators can recover information from corrupted files and discover hidden data that is not visible when opening an image normally.

### Investigation objectives

- Identify and repair a corrupted JPEG file signature.
- Understand magic bytes and hexadecimal file analysis.
- Extract EXIF metadata from a recovered image.
- Recover the original image timestamp.
- Extract GPS coordinates and identify the city.
- Search binary files for readable strings.
- Detect embedded files using Binwalk.
- Recover a password-protected ZIP archive.
- Analyse the recovered note and correlate the evidence.
- Understand the relevance of these techniques to SOC and DFIR investigations.

---

## 🎯 2. Learning Objectives

Through this room, I practised the following skills:

- File signature and magic-byte analysis.
- Identifying file formats with the Linux `file` command.
- Hexadecimal inspection using `xxd`.
- Binary file editing using `hexedit`.
- JPEG and JFIF file structure.
- EXIF metadata extraction using ExifTool.
- Original timestamp investigation.
- GPS coordinate conversion and geolocation.
- Readable string extraction using `strings`.
- Embedded file detection using `binwalk`.
- Password-protected archive extraction.
- Evidence correlation and documentation.
- Digital forensics and incident response fundamentals.

---

## 🖥️ 3. Lab Environment

| Detail                | Information                                           |
| --------------------- | ----------------------------------------------------- |
| Platform              | TryHackMe                                             |
| Event                 | Advent of Cyber 2026                                  |
| Challenge             | Day 17                                                |
| Room                  | Unwrap the Evidence                                   |
| Operating Environment | Ubuntu                                                |
| Evidence Directory    | `~/Desktop`                                           |
| Evidence Filename     | `grid_dump`                                           |
| Recovered Archive     | `orders.txt`                                          |
| Investigation Type    | Digital Forensics                                     |
| Tools Used            | file, xxd, hexedit, exiftool, strings, binwalk, unzip |

### 3.1 Lab Setup

The TryHackMe lab provided an Ubuntu environment containing the evidence file.

I moved to the Desktop directory:

```bash
cd ~/Desktop
```

Then listed the available files:

```bash
ls -lah
```

The evidence file was:

```text
grid_dump
```

The room's example used the filename `seized_photo.jpg`, but that file was not present in my Desktop directory. I therefore used the actual evidence filename, `grid_dump`, throughout the investigation.

---

# 🔍 4. Task 1 — Introduction

The investigation begins with McSkidy recovering a corrupted evidence file after the GET Bandits blacked out Wareville.

The file contains important information, but its contents cannot immediately be understood.

The investigation introduces three important areas of digital forensics.

### File Recovery

A file's internal signature can reveal its original format, even when its header has been damaged.

### Metadata Analysis

Images can store information such as their original capture timestamp and GPS coordinates.

### Hidden-Data Analysis

Additional data, including messages or entire files, can be embedded inside apparently ordinary files.

Tools such as `strings` and `binwalk` help investigators discover these hidden structures.

**Task 1:** Introduction completed.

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

This meant that the system could not recognise the format from the damaged file header.

However, this did not necessarily mean that the file was unusable. Its internal image data could still be present.

## 5.2 Inspect the Hexadecimal Contents

To investigate the file further, I used `xxd`:

```bash
xxd grid_dump | head -10
```

The beginning of the file contained the following hexadecimal sequence:

```text
0000 00e0 0010 4a46 4946
```

The important bytes were:

```text
4A 46 49 46
```

When interpreted as ASCII, these bytes represent:

```text
JFIF
```

JFIF stands for JPEG File Interchange Format.

This was an important clue indicating that the original file was probably a JPEG image.

## 5.3 Understand JPEG Magic Bytes

A normal JPEG file commonly begins with the following three bytes:

```text
FF D8 FF
```

These bytes are called:

- Magic bytes.
- File signature.
- File header signature.

File identification tools use signatures like these to recognise file formats.

A file extension alone cannot prove a file's actual format. Renaming a text file to `.jpg`, for example, does not turn it into a JPEG image.

## 5.4 Repair the Corrupted JPEG Header

I opened the evidence file using `hexedit`:

```bash
hexedit grid_dump
```

I restored the first three bytes to the JPEG signature:

```text
FF D8 FF
```

After saving the changes, I checked the file again:

```bash
file grid_dump
```

**Result:**

The file was now recognised as JPEG image data using the JFIF standard.

The recovered image also had the following dimensions:

```text
1200x924
```

The evidence was successfully identified as a JPEG image.

## 5.5 Recover the Operation Name

The operation name recovered during this investigation was:

```text
OPERATION-BLACKOUT
```

This was the operation associated with the GET Bandits incident.

## 5.6 Task 2 — Final Answers

| Question                                      | Answer               |
| --------------------------------------------- | -------------------- |
| What did the `file` command report initially? | `data`               |
| What was the original file type?              | `JPEG`               |
| Which magic bytes were restored?              | `FF D8 FF`           |
| What was the operation name?                  | `OPERATION-BLACKOUT` |

**Task 2:** ✅ Evidence file successfully repaired.

### What I Learned

- The `file` command identifies file formats using their contents.
- `xxd` displays file contents in hexadecimal.
- `hexedit` allows direct modification of binary data.
- JPEG magic bytes are important for identifying JPEG files.
- File extensions should not be trusted as the only method of file identification.

---

# 📍 6. Task 3 — What the File Remembers

After repairing the image, the next step was to examine its EXIF metadata.

This task introduced a useful digital forensics technique: extracting information stored inside image files.

## 6.1 What Is Metadata?

Metadata means data about data.

A photograph contains actual image pixels, but it may also contain additional information about the photograph.

Examples include:

- Original capture date and time.
- GPS latitude.
- GPS longitude.
- Camera model.
- Image dimensions.
- Software used to edit the image.

EXIF stands for Exchangeable Image File Format. It is a standard used to store metadata in digital photographs.

For investigators, metadata can provide clues about when and where an image was captured.

## 6.2 Read Image Metadata Using ExifTool

The room's example used:

```bash
exiftool seized_photo.jpg
```

However, this example file was not present in my Desktop directory.

My actual evidence file was:

```text
grid_dump
```

Therefore, I executed:

```bash
exiftool grid_dump
```

The command successfully displayed the image metadata.

Important fields from my actual output:

```text
File Type                 : JPEG
File Type Extension       : jpg
MIME Type                 : image/jpeg
JFIF Version              : 1.01

Date/Time Original        : 2026:12:15 03:47:22

GPS Version ID            : 2.3.0.0
GPS Latitude Ref           : North
GPS Longitude Ref          : West

GPS Latitude              : 51 deg 30' 26.64" N
GPS Longitude             : 0 deg 7' 40.08" W

GPS Position              : 51 deg 30' 26.64" N, 0 deg 7' 40.08" W

Image Width               : 1200
Image Height              : 924
```

Two important clues were discovered:

1. The original capture timestamp.
2. The GPS coordinates associated with the image.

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

The metadata did not specify a timezone, so I preserved the timestamp exactly as recorded rather than assuming it was UTC or local time.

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

The room introduced the following ExifTool option to format GPS coordinates as decimal values:

```bash
exiftool -c "%.6f" -GPSPosition grid_dump
```

This requests coordinates formatted to six decimal places.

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
| --------- | ------------ |
| North (N) | Positive     |
| South (S) | Negative     |
| East (E)  | Positive     |
| West (W)  | Negative     |

This is important because incorrectly entering a West or South coordinate can point to a different geographical location.

## 6.6 Identify the City

I entered the recovered decimal coordinates into a mapping service.

The location pointed to:

**London, United Kingdom.**

Coordinates:

```text
51.507400, -0.127800
```

This provided a geographical clue associated with the evidence.

## 6.7 Task 3 — Final Answers

| Question                                                     | Answer                |
| ------------------------------------------------------------ | --------------------- |
| What is the original date and time the photograph was taken? | `2026:12:15 03:47:22` |
| Which city do the GPS coordinates point to?                  | `London`              |

**Task 3:** ✅ Timestamp and geographical location recovered.

### What I Learned

- EXIF metadata can reveal information that is not visible in a photograph.
- `exiftool` can extract specific metadata fields.
- GPS coordinates can help investigators identify geographical locations.
- The `-c "%.6f"` option formats coordinates as decimal values.
- West and South coordinates require negative signs when using decimal coordinates.
- Metadata is useful investigative evidence, but timestamps and GPS fields should be correlated with other evidence rather than treated as conclusive proof.

---

# 🗝️ 7. Task 4 — The Bandits' Hidden Stash

The final investigation focused on data hidden inside the repaired JPEG.

Attackers can take advantage of the fact that a file is a stream of bytes. Readable notes or even entire files can be embedded inside another file.

A normal image viewer may display the photograph without showing the additional content.

To investigate this possibility, I used:

- `strings`
- `binwalk`
- `unzip`

## 7.1 Search for Readable Strings

I started by running:

```bash
strings grid_dump
```

The command scans binary data and prints sequences that can be interpreted as readable text.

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

The note revealed a possible password for that hidden file.

This was the first indication that the JPEG contained something beyond its visible image data.

## 7.2 Identify Hidden Files Using Binwalk

Next, I used `binwalk`:

```bash
binwalk grid_dump
```

This tool searches for known file signatures and identifies embedded file structures.

**Actual relevant output from my lab:**

```text
DECIMAL       HEXADECIMAL     DESCRIPTION
--------------------------------------------------------------------------------
0             0x0             JPEG image data, JFIF standard 1.01
30            0x1E            TIFF image data, big-endian, offset of first image directory: 8
600587        0x92A0B         Zip archive data, encrypted at least v2.0 to extract,
                              compressed size: 86, uncompressed size: 75,
                              name: orders.txt
600837        0x92B05         End of Zip archive, footer length: 22
```

The most important entry was:

```text
Zip archive data, encrypted at least v2.0 to extract
```

This confirmed that an encrypted ZIP archive was embedded inside the JPEG.

### Important Findings

| Field              | Value        |
| ------------------ | ------------ |
| Embedded file type | ZIP archive  |
| Archive filename   | `orders.txt` |
| Decimal offset     | `600587`     |
| Hexadecimal offset | `0x92A0B`    |
| Archive protection | Encrypted    |
| Compressed size    | 86 bytes     |
| Uncompressed size  | 75 bytes     |

The ZIP archive was located at decimal offset `600587`, which is hexadecimal `0x92A0B`.

This confirmed that another file had been concealed inside the image.

## 7.3 Attempt to Extract the Hidden Archive

I first tried to extract the archive without a password:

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

The warning appeared because the ZIP archive was embedded inside the JPEG. In other words, the image data appeared before the archive data.

The password clue had already been discovered through the `strings` command.

## 7.4 Extract the Archive Using the Recovered Password

The password found inside the image was:

```text
bl4ck0ut
```

I supplied it to `unzip`:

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

The extraction succeeded.

The recovered file was:

```text
orders.txt
```

The ZIP warning was expected because the archive was embedded within the JPEG.

## 7.5 Read the Recovered Note

After extraction, I checked the available files:

```bash
ls -lah
```

Then I read the recovered note:

```bash
cat orders.txt
```

**Actual recovered contents:**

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

| Question                                                             | Answer         |
| -------------------------------------------------------------------- | -------------- |
| What password was hidden inside the file?                            | `bl4ck0ut`     |
| According to Binwalk, what type of file was hidden inside the image? | `ZIP`          |
| What is the GET Bandits' control server IP address in the note?      | `10.10.13.37`  |
| What must be disabled to restore the power?                          | `grid lockout` |

**Task 4:** ✅ Hidden archive extracted and note recovered.

### What I Learned

- `strings` can reveal readable text hidden among binary data.
- `binwalk` can identify files embedded inside other file formats.
- Archives can be appended to images without changing how the image appears in a normal viewer.
- ZIP archives can be encrypted even when embedded inside JPEG files.
- Password clues may be discoverable through other parts of the evidence.
- Extracted files can contain additional information relevant to an investigation.

---

## ✅ 8. Complete Room Answer Summary

The following table summarises the answers recovered during the investigation.

| Task   | Question                                     | Answer                |
| ------ | -------------------------------------------- | --------------------- |
| Task 2 | What did `file` report initially?            | `data`                |
| Task 2 | What was the original file type?             | `JPEG`                |
| Task 2 | Which magic bytes were restored?             | `FF D8 FF`            |
| Task 2 | What was the operation name?                 | `OPERATION-BLACKOUT`  |
| Task 3 | What was the original capture timestamp?     | `2026:12:15 03:47:22` |
| Task 3 | Which city did the GPS coordinates identify? | `London`              |
| Task 4 | What was the hidden archive password?        | `bl4ck0ut`            |
| Task 4 | What type of file was embedded?              | `ZIP`                 |
| Task 4 | What was the C2 server IP in the note?       | `10.10.13.37`         |
| Task 4 | What needed to be disabled to restore power? | `grid lockout`        |

\<p align="center">
&#x20; \<img src="[https://img.shields.io/badge/Tasks-4%20Investigated-success?style=for-the-badge](https://img.shields.io/badge/Tasks-4%20Investigated-success?style=for-the-badge)" alt="Four tasks investigated" />
&#x20; \<img src="[https://img.shields.io/badge/Focus-Digital%20Forensics-purple?style=for-the-badge](https://img.shields.io/badge/Focus-Digital%20Forensics-purple?style=for-the-badge)" alt="Digital Forensics" />
\</p>

**Investigation result:** The corrupted JPEG was repaired, its metadata was recovered, an embedded encrypted ZIP archive was identified, and the hidden note was successfully extracted.

---

# 🛡️ 9. SOC Analyst L1 — Digital Forensics and Incident Response

This room demonstrates techniques relevant to SOC analysts, digital forensic investigators, and incident response teams.

## 9.1 Why File Signature Analysis Matters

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
```

```bash
xxd suspicious_file | head
```

```bash
binwalk suspicious_file
```

These commands help identify unusual file structures.

## 9.2 Why EXIF Analysis Matters

Image metadata can provide investigative clues.

A forensic analyst may use EXIF data to:

- Establish a possible timeline.
- Identify a location associated with an image.
- Compare timestamps across different evidence.
- Investigate suspicious photographs.
- Correlate image metadata with other incident information.

However, metadata can be modified or removed. It should be correlated with other evidence rather than treated as independently conclusive.

## 9.3 Why Strings Analysis Matters

Binary files do not always contain only unreadable information.

Readable strings may reveal:

- Filenames.
- Embedded passwords.
- Internal messages.
- URLs.
- IP addresses.
- Configuration information.
- Other investigative clues.

Command:

```bash
strings suspicious_file
```

## 9.4 Why Binwalk Matters

`binwalk` is useful when a file may contain embedded data.

It searches for recognised file signatures and can identify structures such as ZIP archives and image formats.

Command:

```bash
binwalk suspicious_file
```

It is useful in firmware analysis, malware analysis, and digital forensics.

## 9.5 Recommended SOC Investigation Workflow

When an analyst receives a suspicious image or file, a reasonable workflow is:

1. Preserve the original evidence.
2. Record its source, acquisition details, and relevant timestamps.
3. Calculate a cryptographic hash.
4. Work on a verified forensic copy.
5. Identify the file type and inspect its signature.
6. Examine metadata and embedded information.
7. Search for readable strings and embedded file structures.
8. Extract suspicious files into a controlled analysis environment.
9. Inspect recovered content without executing unknown files.
10. Correlate findings with other available evidence.
11. Document the investigation and preserve the results.

## 9.6 Useful Defensive Tools

| Tool        | Purpose                                       |
| ----------- | --------------------------------------------- |
| `file`      | Identify file formats                         |
| `xxd`       | Inspect hexadecimal data                      |
| `hexedit`   | Modify binary bytes when recovery requires it |
| `exiftool`  | Extract metadata                              |
| `strings`   | Find readable text                            |
| `binwalk`   | Identify embedded file structures             |
| `unzip`     | Extract ZIP archives                          |
| `sha256sum` | Calculate file hashes                         |

Forensic integrity is important. In a real investigation, avoid modifying original evidence. Preserve a read-only copy and document every analysis or repair step.

---

## 💻 10. Useful Linux Commands Reference

| Command                                     | Investigation Purpose                  |
| ------------------------------------------- | -------------------------------------- |
| `cd ~/Desktop`                              | Move to the evidence directory         |
| `ls -lah`                                   | List files and details                 |
| `file grid_dump`                            | Identify the file format               |
| `xxd grid_dump \| head -10`                 | Inspect the first bytes                |
| `hexedit grid_dump`                         | Edit the file's hexadecimal bytes      |
| `exiftool grid_dump`                        | Display image metadata                 |
| `exiftool -DateTimeOriginal grid_dump`      | Extract the original timestamp         |
| `exiftool -GPSPosition grid_dump`           | Extract GPS position                   |
| `exiftool -c "%.6f" -GPSPosition grid_dump` | Format GPS coordinates in decimal form |
| `strings grid_dump`                         | Search for readable text               |
| `binwalk grid_dump`                         | Identify embedded files                |
| `unzip grid_dump`                           | Attempt to extract the archive         |
| `unzip -P 'bl4ck0ut' grid_dump`             | Extract the encrypted ZIP archive      |
| `cat orders.txt`                            | Read the recovered note                |
| `sha256sum grid_dump`                       | Calculate the SHA-256 hash             |

### Useful Investigation Examples

**Check the file format**

```bash
file grid_dump
```

**Inspect the file signature**

```bash
xxd grid_dump | head -10
```

**Extract important metadata**

```bash
exiftool -DateTimeOriginal -GPSPosition grid_dump
```

**Find readable text**

```bash
strings grid_dump
```

**Detect embedded files**

```bash
binwalk grid_dump
```

**Read the recovered note**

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
7. GPS coordinates must be interpreted using the correct North, South, East, and West references.
8. The `strings` command can reveal useful text hidden inside binary files.
9. `binwalk` can discover files embedded inside other files.
10. Password-protected archives may be concealed inside ordinary-looking images.
11. A recovered note may provide valuable investigative clues.
12. Preserving original evidence and documenting modifications are essential parts of forensic work.

---

## 📚 12. Skills Practised

| Skill                   | Practical Experience                                      |
| ----------------------- | --------------------------------------------------------- |
| File Signature Analysis | Identified and repaired a corrupted JPEG signature        |
| Hexadecimal Analysis    | Inspected file bytes with `xxd`                           |
| Binary File Editing     | Used `hexedit` to restore magic bytes                     |
| EXIF Analysis           | Recovered the original timestamp and GPS position         |
| Geolocation             | Converted GPS coordinates and identified London           |
| String Analysis         | Found a hidden password clue and filename                 |
| Embedded File Detection | Used `binwalk` to identify an encrypted ZIP archive       |
| Archive Extraction      | Recovered `orders.txt` using a password                   |
| Evidence Analysis       | Identified an IP address and incident instruction         |
| Digital Forensics       | Correlated multiple evidence sources in one investigation |

---

## 🏆 13. Day 17 Completion Summary

\<p align="center">   \<img src="[https://img.shields.io/badge/TryHackMe-Advent%20of%20Cyber%202026-red?style=for-the-badge&logo=tryhackme](https://img.shields.io/badge/TryHackMe-Advent%20of%20Cyber%202026-red?style=for-the-badge\&logo=tryhackme)" alt="TryHackMe Advent of Cyber 2026" />   \<img src="[https://img.shields.io/badge/Day-17-blue?style=for-the-badge](https://img.shields.io/badge/Day-17-blue?style=for-the-badge)" alt="Day 17" />   \<img src="[https://img.shields.io/badge/Investigation-Evidence%20Recovered-success?style=for-the-badge](https://img.shields.io/badge/Investigation-Evidence%20Recovered-success?style=for-the-badge)" alt="Evidence recovered" /> \</p>

| Achievement                   | Result                |
| ----------------------------- | --------------------- |
| Room                          | Unwrap the Evidence   |
| Evidence File                 | `grid_dump`           |
| Recovered File Format         | JPEG                  |
| Original Timestamp            | `2026:12:15 03:47:22` |
| Identified City               | London                |
| Hidden Archive                | ZIP                   |
| Recovered File                | `orders.txt`          |
| Hidden Password               | `bl4ck0ut`            |
| C2 Address in Recovered Note  | `10.10.13.37`         |
| Power Restoration Instruction | `grid lockout`        |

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

\<p align="center">
&#x20; \<b>🎄 TryHackMe Advent of Cyber 2026 — Day 17: Unwrap the Evidence\</b>
&#x20; \<br />
&#x20; Digital Forensics · File Signatures · EXIF Metadata · Hidden Archives
&#x20; \<br />
&#x20; Keep Learning. Keep Investigating. Keep Securing. 🔐
\</p>

\<p align="center">
&#x20; \#TryHackMe #AdventOfCyber2026 #DigitalForensics #CyberSecurity #DFIR #SOCAnalyst #BlueTeam #Linux #ExifTool #Binwalk #InfoSec
\</p>

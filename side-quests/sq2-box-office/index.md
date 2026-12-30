---
title: "TryHackMe SQ2 Box Office: MP4 Forensics & ELF Recovery"
description: "TryHackMe SQ2 Box Office walkthrough: inspect an MP4 free box, recover a hidden 64-byte ELF header, validate the Linux x86-64 binary, and solve its puzzle."
permalink: /side-quests/sq2-box-office/
last_modified_at: 2026-12-30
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

# TryHackMe SQ2: Box Office — MP4 Forensics and ELF Recovery

This TryHackMe SQ2: Box Office walkthrough investigates a video file containing more than ordinary media data. The investigation covers MP4 container analysis, discovery of a hidden ELF header, binary reconstruction, executable validation, and analysis of an embedded Linux puzzle.

The challenge demonstrates how file-format analysis can reveal hidden data that cannot be identified by simply playing a video.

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
| Evidence File | MP4 video |
| Primary Techniques | MP4 Analysis, ELF Recovery, Binary Forensics |

---

## 1. Challenge Objective

The objective is to recover the hidden code from the Bandit Yeti's video message.

The required answer format is:

```text
ABC-DEFGH
```

The final code contains three letters, a hyphen, and five letters.

Unlike a conventional machine-based room, this investigation focuses on a supplied video file rather than a live target machine.

The investigation involves:

1. Inspecting the MP4 video container.
2. Identifying unusual embedded data.
3. Locating the hidden ELF header.
4. Reconstructing the executable.
5. Validating the recovered binary.
6. Running the embedded terminal puzzle.
7. Recovering the final answer.

## 2. Tools and Environment

| Tool | Purpose |
|---|---|
| TryHackMe AttackBox | Linux analysis and execution environment |
| Python 3 | Binary inspection and reconstruction |
| `file` | File-type identification |
| `ffprobe` | Video metadata inspection |
| `readelf` | ELF header analysis |
| `sha256sum` | Evidence integrity verification |
| Linux terminal | Recovered executable analysis |

The recovered program is an ELF executable intended for Linux x86-64.

I used a compatible Linux environment for execution rather than attempting to run the binary directly on macOS.

## 3. Preserve the Original Evidence

Before investigating a suspicious file, it is good forensic practice to preserve the original evidence and record its hash.

First, calculate the SHA-256 hash:

```bash
sha256sum message.mp4 | tee message.mp4.sha256
```

Identify the file type:

```bash
file message.mp4
```

The hash provides a reference value that can be used to verify that the original evidence has not changed.

All reconstruction activities should produce a separate output file. The original `message.mp4` must remain untouched.

## 4. Initial MP4 Investigation

After downloading the challenge video, I started by identifying its file type.

```bash
file message.mp4
```

Next, I inspected the media metadata using `ffprobe`.

```bash
ffprobe -hide_banner message.mp4
```

The video used for this investigation reported the following properties:

| Property | Observed Value |
|---|---|
| Container | MP4 |
| Resolution | 1920 × 1080 |
| Frame Rate | 25 FPS |
| Duration | 46.12 seconds |
| Video Codec | H.264 |
| Audio Codec | AAC |

An MP4 file is organised into structures called **boxes**, sometimes referred to as atoms.

A standard MP4 box contains:

- A size field.
- A four-character box type.
- A payload containing the relevant data.

These structures hold video information, audio information, metadata, and potentially other data.

The important finding was that the video contained more than ordinary audio and video content.

## 5. Finding the Hidden Data

The Bandit Yeti's message contained several clues:

- **"Look deep within"** — inspect the internal structure of the video.
- **"First bytes you bend"** — investigate the beginning of the file.
- **"Sixty-four runes"** — look for a 64-byte header.
- **"The elf beneath"** — identify the hidden ELF executable.

Further inspection revealed a trailing MP4 box of type `free`.

Its payload contained a textual message followed by hexadecimal data.

The hexadecimal sequence began with:

```text
7f454c46
```

These four bytes represent the ELF magic signature:

| Hexadecimal Byte | Meaning |
|---|---|
| `7f` | ELF marker prefix |
| `45` | ASCII E |
| `4c` | ASCII L |
| `46` | ASCII F |

**ELF** stands for Executable and Linkable Format.

It is commonly used for Linux executables, shared libraries, object files, and other binary formats.

The hidden hexadecimal data represented a complete 64-byte ELF header.

## 6. Understanding the Recovery Technique

The challenge's message provides the essential recovery instruction.

The hidden ELF header must replace the first 64 bytes of the original video.

An important distinction is that the hexadecimal payload is not the complete executable.

The remaining bytes of the original MP4 file must be preserved.

The reconstruction process is:

1. Inspect the MP4 container structure.
2. Find the trailing `free` box.
3. Locate the embedded hexadecimal ELF header.
4. Decode the hexadecimal data into bytes.
5. Validate the 64-byte ELF header.
6. Replace the first 64 bytes of the original video.
7. Save the reconstructed executable separately.
8. Validate the recovered binary.

This method preserves the original evidence and allows the reconstructed file to be investigated independently.

## 7. Recovering the Executable

For a reproducible investigation, I used Python to inspect the MP4 structure and reconstruct the file.

Create a Python file named:

```text
solve_box_office.py
```

Add the following code:

```python
#!/usr/bin/env python3

from pathlib import Path
import sys


def iter_mp4_boxes(data):
    """Yield top-level MP4 boxes as type, offset, size and payload."""

    offset = 0

    while offset < len(data):

        if offset + 8 > len(data):
            raise ValueError(
                f"Incomplete MP4 box header at offset {offset}"
            )

        size32 = int.from_bytes(
            data[offset:offset + 4], "big"
        )

        box_type = data[offset + 4:offset + 8]
        header_size = 8

        if size32 == 1:

            if offset + 16 > len(data):
                raise ValueError(
                    "Incomplete extended MP4 box header"
                )

            box_size = int.from_bytes(
                data[offset + 8:offset + 16], "big"
            )

            header_size = 16

        elif size32 == 0:

            box_size = len(data) - offset

        else:

            box_size = size32

        if box_size < header_size:
            raise ValueError(
                f"Invalid box size at offset {offset}"
            )

        end = offset + box_size

        if end > len(data):
            raise ValueError(
                f"MP4 box extends beyond EOF at offset {offset}"
            )

        payload = data[
            offset + header_size:end
        ]

        yield box_type, offset, box_size, payload

        offset = end


def main():

    if len(sys.argv) != 2:
        raise SystemExit(
            "Usage: python3 solve_box_office.py message.mp4"
        )

    source_path = Path(sys.argv[1])

    if not source_path.is_file():
        raise SystemExit(
            f"Input file not found: {source_path}"
        )

    original = source_path.read_bytes()

    if len(original) < 64:
        raise SystemExit(
            "Input file is too small for ELF header reconstruction."
        )

    free_box_found = False

    print("[+] Top-level MP4 boxes:")

    for box_type, offset, box_size, payload in iter_mp4_boxes(original):

        box_name = box_type.decode(
            "ascii", errors="replace"
        )

        print(
            f"    type={box_name!r} "
            f"offset={offset} size={box_size}"
        )

        if box_type == b"free":

            free_box_found = True

            print("[+] free-box payload (text):")

            print(
                payload.decode(
                    "ascii", errors="replace"
                )
            )

            print("[+] free-box payload (hex):")

            print(payload.hex(" "))

    if not free_box_found:
        raise SystemExit(
            "No top-level free box was found."
        )

    print()

    print(
        "Copy the 64-byte ELF header from the free-box data."
    )

    print(
        "Enter its 128 hexadecimal characters below."
    )

    header_hex = input(
        "ELF header hex: "
    ).strip()

    try:

        header = bytes.fromhex(header_hex)

    except ValueError as error:

        raise SystemExit(
            f"Invalid hexadecimal input: {error}"
        )

    if len(header) != 64:

        raise SystemExit(
            f"Expected 64 header bytes; received {len(header)}."
        )

    if header[:4] != b"\x7fELF":

        raise SystemExit(
            "The supplied data does not start with ELF magic."
        )

    if header[4] != 2:

        raise SystemExit(
            "The supplied header is not ELF64."
        )

    if header[5] != 1:

        raise SystemExit(
            "The supplied ELF header is not little-endian."
        )

    if header[18:20] != b"\x3e\x00":

        raise SystemExit(
            "The supplied ELF header is not for x86-64."
        )

    output_path = source_path.with_name(
        source_path.stem + "_recovered"
    )

    if output_path.exists():

        raise SystemExit(
            f"Output already exists: {output_path}. "
            "Rename or remove it before running again."
        )

    # Restore the ELF header while preserving
    # every original byte after the first 64 bytes.

    output_path.write_bytes(
        header + original[64:]
    )

    print(
        f"[+] Recovered file written to: {output_path}"
    )


if __name__ == "__main__":
    main()
```

### Running the Recovery Script

Execute the script against the downloaded video:

```bash
python3 solve_box_office.py message.mp4
```

The script performs the following operations:

1. Reads the original MP4 file.
2. Identifies the top-level MP4 boxes.
3. Locates the `free` box.
4. Displays its textual and hexadecimal contents.
5. Requests the 128 hexadecimal characters representing the 64-byte ELF header.
6. Validates the header.
7. Restores the header at the beginning of a separate file.

Copy the correct 128 hexadecimal characters from the extracted challenge data and provide them when prompted.

The recovered output should be:

```text
message_recovered
```

**Important:** The hexadecimal header is challenge-specific. Use the header extracted from your own challenge file rather than copying an unrelated ELF header.

The original video remains unchanged.

## 8. Validating the Recovered ELF

After reconstruction, the next step is to identify the actual file format.

```bash
file message_recovered
```

The recovered file was identified as:

```text
ELF 64-bit LSB executable, x86-64,
version 1 (SYSV), statically linked, no section header
```

Next, inspect the ELF header:

```bash
readelf -h message_recovered
```

The recovered ELF header confirmed the following:

| ELF Property | Observed Value |
|---|---|
| ELF Class | ELF64 |
| Data Encoding | Little Endian |
| Type | EXEC (Executable file) |
| Machine | Advanced Micro Devices X86-64 |
| Entry Point | `0xd63e16` |
| ELF Header Size | 64 bytes |

These results confirmed that the reconstructed file was an ELF64 executable for the Linux x86-64 architecture.

For additional inspection, the program headers can be examined with:

```bash
readelf -l message_recovered
```

**Environment note:** The recovered executable is intended for Linux x86-64. Use the TryHackMe AttackBox or another compatible isolated Linux environment.

It will not run natively as a Linux ELF executable on an Apple Silicon Mac.

## 9. Running the Hidden Game

After recovering and validating the executable, the next step is to run the program.

First, make it executable:

```bash
chmod +x message_recovered
```

Then execute it:

```bash
./message_recovered
```

The program launches a terminal-based Sokoban-style puzzle.

The instructions explain that crates labelled A, B, C, and D must be pushed onto the corresponding letter tiles.

The final positions must ascend from left to right.

The resulting letters form the required answer.

This stage reinforces an important forensic principle: recovering a hidden executable is only one part of an investigation. Understanding and interacting with the recovered program is also necessary to complete the challenge.

## 10. Final Answer

<details>
<summary><strong>Click to reveal the accepted answer</strong></summary>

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
- Identifying executable formats using `file`.
- Inspecting ELF metadata using `readelf`.
- Preserving original evidence during forensic analysis.
- Validating an executable before running it.
- Analysing and solving an embedded terminal puzzle.

## 12. SOC Analyst / Blue Team Relevance

This challenge connects with practical file-forensics tasks that are useful in a SOC environment.

An analyst should not blindly trust a file extension when examining suspicious attachments.

For example, a file presented as an ordinary media document may contain unexpected structures or embedded executable-related data.

The techniques practised in this challenge relate to:

### File Triage

- Identifying actual file types.
- Comparing file extensions with file signatures.
- Inspecting container structures.
- Identifying unexpected payloads.

### Digital Forensics

- Preserving original evidence.
- Recording file hashes.
- Identifying unexpected embedded data.
- Working with reconstructed copies.
- Documenting reproducible analysis steps.

### Malware Analysis

- Recognising suspicious file characteristics.
- Validating recovered executable formats.
- Inspecting executable metadata.
- Using isolated environments for unknown binaries.

### Incident Response

- Collecting evidence for further investigation.
- Recording the discovery of unexpected executable data.
- Preserving evidence integrity.
- Documenting investigation findings.

Finding an embedded executable is a reason to investigate further. It does not independently prove that the file is malicious.

Context, provenance, and further analysis are necessary before making that conclusion.

## 13. Evidence and Screenshots

The following evidence can strengthen this write-up:

- [ ] Initial MP4 file identification using `file`.
- [ ] MP4 metadata inspection using `ffprobe`.
- [ ] Hidden `free` box and hexadecimal ELF header.
- [ ] Python recovery process.
- [ ] Recovered ELF identification using `file`.
- [ ] ELF header inspection using `readelf`.
- [ ] Screenshot of the terminal puzzle.
- [ ] Screenshot showing the completed TryHackMe room at 100%.

Use screenshots captured from your own lab session.

Give screenshots descriptive filenames and meaningful alt text when adding them to the repository.

Do not upload the original challenge video or recovered executable into the public repository.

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

## Related Write-ups

[All Advent of Cyber 2026 Write-ups](../../index.md) · [Previous SideQuest: SQ1 — The Unwinnable Game](../sq1-the-unwinnable-game/index.md) · [Day 24 — Final Showdown](../../day-24/index.md) · [Next SideQuest: SQ3 — Doctors Orders](../sq3-doctors-orders/index.md)

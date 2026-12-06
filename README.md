<div align="center">

# 🎞️ MP4 FORENSICS: THE HIDDEN ELF

**`> A TAUNTING VIDEO. NO TARGET MACHINE. THE MESSAGE IS HIDING A PART.`**

![type](https://img.shields.io/badge/type-file%20forensics-e5383b?style=for-the-badge&labelColor=000000)
![level](https://img.shields.io/badge/level-medium-e5383b?style=for-the-badge&labelColor=000000)
![tools](https://img.shields.io/badge/tools-ffprobe%20%7C%20Python%20%7C%20BFS-e5383b?style=for-the-badge&labelColor=000000)
![flag](https://img.shields.io/badge/flag-solved-e5383b?style=for-the-badge&labelColor=000000)

</div>

---

## `$ whoami`

Write-up of a medium file forensics lab. After the previous challenge was beaten, the adversary sends a video message taunting the team. The lab gives only the video file itself (no target machine) and says the message "is hiding a part". Everything had to be found inside the file.

Flag format: three letters, a hyphen, five letters (`ABC-DEFGH`). The flag is `[REDACTED]` in this write-up.

## `$ cat findings.txt`

| Item | Detail |
|------|--------|
| File | `challenge.mp4`, 1920x1080 H.264 + AAC, 46.12 s |
| Hiding place | **7.4 KB `free` atom appended after `mdat`**, at the very end of the file |
| Payload | A riddle plus 64 bytes of hex: a complete **ELF header** |
| Trick | Overwrite the first 64 bytes of the MP4 with the ELF header, so the file becomes a Linux executable |
| Final stage | A terminal sokoban puzzle, solved with a BFS solver in Python (127 moves) |
| Result | Banner revealed `RANSOMMIT` and the board spelled the code |

## 📑 Table of contents

- [🔎 1. Identify the file](#-1-identify-the-file)
- [🚫 2. Dead ends checked first](#-2-dead-ends-checked-first)
- [🧱 3. Parse the MP4 container](#-3-parse-the-mp4-container)
- [📜 4. Read the hidden payload](#-4-read-the-hidden-payload)
- [🛠️ 5. Patch the file into an executable](#️-5-patch-the-file-into-an-executable)
- [🧩 6. The sokoban puzzle](#-6-the-sokoban-puzzle)
- [🏁 7. The revealed code](#-7-the-revealed-code)
- [🧾 Indicators](#-indicators)
- [🧭 MITRE ATT&CK mapping](#-mitre-attck-mapping)
- [💡 Lessons learned](#-lessons-learned)
- [🧰 Tools used](#-tools-used)

---

## 🔎 1. Identify the file

```bash
file challenge.mp4
challenge.mp4: ISO Media, MP4 Base Media v1 [ISO 14496-12:2003]
```

`ffprobe` confirmed a normal-looking video: a 1920x1080 H.264 video stream plus an AAC audio stream, 46.12 seconds long. Nothing unusual on the surface.

## 🚫 2. Dead ends checked first

Before finding the real hiding spot, a few standard steganography angles were ruled out:

```bash
strings challenge.mp4 | grep -i flag
ffmpeg -i challenge.mp4 -lavfi showspectrumpic spectrogram.png
unzip -l challenge.mp4
```

- `strings`: nothing beyond the normal x264 encoder banner.
- Audio spectrogram: an ordinary speech waveform, no image drawn into the frequency range.
- `unzip -l`: not a polyglot zip/mp4.

## 🧱 3. Parse the MP4 container

An MP4 file is a sequence of **atoms** (boxes), each with a 4-byte size, a 4-byte name and a payload. A small Python script walked the file reading these atoms:

![MP4 atom scan showing a suspicious trailing free atom](images/01-mp4-atom-scan.png)

```
(0, 32, 'ftyp')
(32, 36417, 'moov')
(36449, 8, 'free')
(36457, 9809438, 'mdat')
(9845895, 7487, 'free')   <- this one
```

A `free` atom is meant to be unused filler, normally empty or zero-padded. This file had a **7.4 KB `free` atom after the real video and audio data (`mdat`)**. Most tools and players never look past the last meaningful atom, which makes it a classic place to hide a payload.

## 📜 4. Read the hidden payload

Extracting the bytes of that trailing atom revealed plain text, a taunting riddle, followed by a long hex string.

![Hidden riddle text and ELF header hex dump](images/02-hidden-riddle-and-elf-header.png)

```
A video I leave for the fools who ascend,
but films become fangs when the first bytes you bend.
Strike the head from the reel, sixty-four runes overwrite,
and the elf beneath wakes to greet you tonight.

7f454c4602010100000000000000000002003e0001000000163ed6...
```

The hex string is 128 characters, exactly **64 bytes**, and it starts with `7f 45 4c 46`, the magic number of an **ELF** file. The riddle is an instruction in disguise: "strike the head from the reel" means overwrite the start of the video file, "sixty-four runes" means 64 bytes, and "the elf beneath" means turn it into an ELF executable.

## 🛠️ 5. Patch the file into an executable

```python
data = bytearray(open('challenge.mp4','rb').read())
data[0:64] = bytes.fromhex(hex_from_riddle)
open('patched.elf','wb').write(data)
```

```bash
chmod +x patched.elf
file patched.elf
patched.elf: ELF 64-bit LSB executable, x86-64, version 1 (SYSV), statically linked
```

![Patching the header and confirming the new file type](images/03-patch-and-run-elf.png)

Running it launched an interactive terminal program: an ASCII-art animation above a small sokoban-style puzzle.

## 🧩 6. The sokoban puzzle

![Initial puzzle state](images/04-game-initial-state.png)

The board is a row of letter tiles (a gap in the row matches the flag's hyphen position) with four movable crates labelled A, B, C and D below it. The instruction:

> To get the flag, push crates A B C D onto letter tiles. Their final positions must ascend from left to right.

This is a classic sokoban mechanic (`wasd` or arrow keys to move, pushing crates by walking into them). The map was reconstructed as a small grid of walls and floor cells from the rendered characters, and a **breadth-first search solver** in Python looked for a valid sequence of pushes.

The first search (crates allowed to rest in any row as long as the columns ascend) did not match the real win condition. Tightening the goal to "all four crates must end up on the label row itself" and re-running produced a working **127-move solution**.

Because the program has no scripted interface, it was driven through a pseudo-terminal (Python `pty` and `select`) with a small ANSI-sequence parser to read the board state and feed in the solution as key presses.

## 🏁 7. The revealed code

Replaying that exact move sequence against the real program produced the final board:

![Solved board with the code redacted](images/05-game-solved-ransommit-reveal.png)

Two things happened at once:

- The ASCII-art banner above the puzzle resolved into the word **RANSOMMIT**, consistent with the uplink host seen in the previous boot-to-root lab.
- The label row, with the crates covering four of the eight tiles, spelled out the code directly. The flag is `[REDACTED]` (redacted in the screenshot as well).

---

## 🧾 Indicators

| Type | Value |
|------|-------|
| File | `challenge.mp4`, 9.8 MB `mdat`, trailing `free` atom at offset 9845895, size 7487 |
| Atom layout | `ftyp`, `moov`, `free`, `mdat`, `free` (trailing) |
| Payload | 64-byte ELF header (`7f454c46...`) in the trailing atom |
| Patch | Bytes `0..63` of the file replaced by the ELF header |
| Resulting file | ELF 64-bit LSB executable, x86-64, statically linked |

## 🧭 MITRE ATT&CK mapping

| Technique | ID | Where |
|-----------|----|-------|
| Obfuscated Files or Information: Steganography | T1027.003 | Payload hidden in a `free` atom |
| Obfuscated Files or Information: Embedded Payloads | T1027.009 | ELF header stored inside the MP4 |
| Masquerading: Match Legitimate Name or Location | T1036 | An executable disguised as a video |
| Deobfuscate/Decode Files or Information | T1140 | Extracting and patching the payload |

## 💡 Lessons learned

- MP4 and most container formats allow "filler" atoms that are never validated to be empty. Appending data after the last real atom, or inside a padding box, is a simple way to smuggle a payload past casual inspection.
- `file` and `ffprobe` only describe the parts of a container that playback software actually reads. Walking the full atom structure by hand is necessary to catch anything stored outside it.
- A valid ELF header is only 64 bytes. Overwriting just the start of an unrelated file is enough to make a Linux loader treat the rest of its bytes as executable code, a neat (and dangerous, in a hostile context) polyglot trick.
- For interactive terminal programs with no scripted interface, a pseudo-terminal plus a small ANSI parser makes it possible to read the board, test the rules and feed in a programmatically solved sequence of key presses.

## 🧰 Tools used

- `ffprobe` and `ffmpeg` (container and audio inspection)
- Python (`struct`, custom MP4 atom parser, `pty`/`select` terminal driver, BFS sokoban solver)
- `file`, `strings`, `unzip` (quick dead-end checks)

---

<div align="center">

**exploitcartel ⚡ look past the last atom**

</div>

# Shaastra CTF 2027 — Write-ups

My write-ups and solver scripts for **Shaastra CTF 2027** (organized by IIT Madras), a Jeopardy-style Capture The Flag competition covering Web Exploitation, OSINT, Reverse Engineering, Binary Exploitation, Forensics, and Cryptography.

## Solved Challenges

| Challenge | Category | Points | Key Techniques | Flag | Write-up |
| :--- | :--- | :---: | :--- | :--- | :--- |
| **Time Capsule** | Crypto | — | Weak key derivation (ms timestamp), AES-CBC brute force | `Shaastra{time.is.not.a.secret.key.2b9f}` | [Read Write-up](Time_Capsule_Writeup.md) |
| **Quorum** | Crypto | — | Shamir Secret Sharing (3-of-5) over `GF(2^8)`, biased coefficients | `Shaastra{never.zero.is.never.random.c58e}` | [Read Write-up](Shaastra_Quorum_Writeup.md) |
| **Constant Time** | Crypto | — | Modified affine AES S-box, known-plaintext attack, Gaussian elimination over `GF(2)` | `Shaastra{no.inverse.no.nonlinearity.no.secret.a6d3}` | [Read Write-up](Constant_Time_Writeup.md) |
| **Scan Mania** | OSINT / Forensics | 154 | Disk image mounting (`ext4`), HEIC/EXIF metadata, nested Base64 | `Shaastra{Th!s_1s_the_fl@g}` | [Read Write-up](Shaastra_Scan_Mania_Writeup.md) |
| **Git World** | OSINT | 51 | Git history inspection, author metadata, non-default branches | `Shaastra{m@ster_!n_g1t_commit}` | [Read Write-up](Shaastra_Git_World_Writeup.md) |
| **Judgment Day** | OSINT | — | GitHub PR refs, deleted `.env` recovery, date-based unsealing | `Shaastra{end.of.the.world.secret}` | [Read Write-up](Shaastra_Judgment_Day_Writeup.md) |
| **Maze Puzzle** | Misc | 53 | Remote TCP socket automation, DFS with backtracking & path replay | `Shaastra{y0u_3sc4p3d_th3_gl4d3_n0w_run_m4z3_runn3r}` | [Read Write-up](Shaastra_Maze_Puzzle_Writeup.md) |
| **Bananino** | Misc / Rev | — | 64-bit ELF static analysis, adjacent-byte modular constraints, XOR check | `Shaastra{k3y_g3n_m4k3s_m3_d1zzy}` | [Read Write-up](Bananino_Writeup.md) |
| **Torsion** | Misc / Rev | 261 | Befunge-93, self-modifying 2D grid code, modular inverse (`mod 251`) | `Shaastra{s3lf_r3wr1t1ng_0pc0d3s}` | [Read Write-up](Shaastra_Torsion_Writeup.md) |

## Repository Structure

```text
.
├── README.md
├── Bananino_Writeup.md
├── Constant_Time_Writeup.md
├── Shaastra_Git_World_Writeup.md
├── Shaastra_Judgment_Day_Writeup.md
├── Shaastra_Maze_Puzzle_Writeup.md
├── Shaastra_Quorum_Writeup.md
├── Shaastra_Scan_Mania_Writeup.md
├── Shaastra_Torsion_Writeup.md
└── Time_Capsule_Writeup.md
```

## Write-up Summaries

### Cryptography
* [**Time Capsule**](Time_Capsule_Writeup.md) — Exploits a predictable millisecond timestamp used as an AES-CBC key by brute-forcing the 60,000-millisecond window noted in the challenge memo.
* [**Quorum**](Shaastra_Quorum_Writeup.md) — Breaks a 3-of-5 Shamir Secret Sharing scheme using only two shares per hour by exploiting the fact that random polynomial coefficients were restricted to non-zero values.
* [**Constant Time**](Constant_Time_Writeup.md) — Recovers the 128-bit key from a modified AES implementation missing its S-box multiplicative inverse by solving an affine system over `GF(2)` with Gaussian elimination.

### OSINT & Forensics
* [**Scan Mania**](Shaastra_Scan_Mania_Writeup.md) — Mounts an `ext4` partition from a raw disk image, uncovers hidden HEIC files disguised with wrong/missing extensions, and decodes 4-layer Base64 EXIF metadata.
* [**Git World**](Shaastra_Git_World_Writeup.md) — Reconstructs a split flag across historical commits of `msg.txt`, commit author metadata, and a secondary `side` branch.
* [**Judgment Day**](Shaastra_Judgment_Day_Writeup.md) — Recovers a deleted `.env` file from GitHub pull request refs and decrypts the sealed key using a birth date extracted from the target's resume.

### Misc & Reverse Engineering
* [**Maze Puzzle**](Shaastra_Maze_Puzzle_Writeup.md) — Automates navigation through a blind remote labyrinth using Python sockets, depth-first search (DFS), backtracking, and safe-path replay on reset.
* [**Bananino**](Bananino_Writeup.md) — Reverses a stripped 64-bit ELF license checker by solving adjacent-character modular equations and an XOR checksum to yield `R3V3RS3M4NGO`.
* [**Torsion**](Shaastra_Torsion_Writeup.md) — Inverts a self-modifying Befunge-93 flag checker on an 80×25 toroidal grid by precomputing its rolling key schedule and stepping backward with modular inverses mod 251.

## Tools & Dependencies

If you want to run the solver scripts from the write-ups:

```bash
# Python packages
pip install pycryptodome cryptography

# CLI tools (Linux / WSL)
# exiftool, fdisk, unzip, git, ImageMagick (magick)
```

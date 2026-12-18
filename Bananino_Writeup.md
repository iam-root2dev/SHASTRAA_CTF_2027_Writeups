# Bananino — Shaastra Writeup

**Category:** Misc  
**Challenge:** Bananino  
**Flag:** `Shaastra{k3y_g3n_m4k3s_m3_d1zzy}`

## Challenge Summary

The challenge provides a local Linux executable that asks for a license key. The program contains all validation logic and prints the flag after accepting a valid key. No network interaction is required.

## Binary Analysis

The executable is a stripped 64-bit ELF. Inspecting its strings and disassembly reveals that it:

1. Reads a key and requires exactly 12 characters.
2. Allows only uppercase letters (`A`–`Z`) and digits (`0`–`9`).
3. Checks 11 adjacent-character relations against constants embedded in `.rodata`.
4. Requires the XOR of all 12 key bytes to equal `0x09`.
5. On success, decodes and prints a 32-byte reward string.

The adjacent-character check is:

\[
(3K_i + K_{i+1}) \bmod 256 = C_i, \quad 0 \le i < 11
\]

The embedded target bytes are:

```text
29 ef 35 eb 49 2c e6 1b ea 31 24
```

For any chosen first character, each following byte is determined by:

\[
K_{i+1} = (C_i - 3K_i) \bmod 256
\]

Trying the allowed first characters is a tiny, constrained search (36 candidates), not a brute force of the full 12-character key space. Applying the alphabet and XOR checks yields:

```text
R3V3RS3M4NGO
```

## Verification

Run the supplied executable on Linux or WSL:

```bash
chmod +x bananino
printf 'R3V3RS3M4NGO\n' | ./bananino
```

The program accepts the key and prints:

```text
License accepted. Your reward: Shaastra{k3y_g3n_m4k3s_m3_d1zzy}
```

## Flag

```text
Shaastra{k3y_g3n_m4k3s_m3_d1zzy}
```

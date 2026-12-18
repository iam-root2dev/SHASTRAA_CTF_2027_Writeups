# Torsion — Shaastra CTF

| Challenge | Category | Points |
| --- | --- | ---: |
| Torsion | Misc / Reverse Engineering | 261 |

## Challenge overview

The challenge provides a flag checker written in Befunge-93, along with its reference Python interpreter. The program runs on an 80×25 toroidal grid and prints either `Correct!` or `Nope`.

The objective is to recover the original 32-byte input.

### Provided files

- `torsion.bf` — the Befunge flag checker.
- `befunge.py` — the reference interpreter.
- `README.md` — execution instructions and interpreter behavior.

## Analysis

### 1. Understanding the checker

Unlike a conventional programming language, Befunge executes instructions on a two-dimensional grid. The instructions `g` and `p` are especially important in this challenge: they read and write arbitrary cells of the program grid.

By tracing these instructions in the reference interpreter, I identified three main stages:

1. Read 32 input bytes into row 1 of the grid.
2. Apply 128 transformations to those bytes, updating one byte at a time.
3. Compare the transformed bytes with values encoded in rows 2 and 3.

The program also rewrites two of its own instructions during the transformation loop, so the arithmetic changes between iterations.

### 2. Extracting the target bytes

Rows 2 and 3 of the program contain the expected output:

```text
AJMFMOAMLMAEDGNHBACOFPPBKMJCENFJ
MMENLGNMMBAAHMIIIGBPBDBMNLHLKDMN
```

Each pair of characters represents one byte. The first row stores the high nibble and the second row stores the low nibble, using letters A–P to represent values 0–15.

```python
target = [
    16 * (grid[2][j] - 65) + grid[3][j] - 65
    for j in range(1, 33)
]
```

This gives the target state of the flag after all 128 transformations.

### 3. Reversing the transformation

The checker starts with a rolling key of 137. At iteration `i`, it computes the next key by reading a cell from its own program:

```python
r = k % 3
k = (7 * k + grid[6 + r + r // 2][(k + i // 32 + 3 * (i % 32)) % 79]) % 251
```

These grid reads come from unchanged rows (6, 7 and 9), so all 128 key values can be calculated in advance.

The byte transformation at index `j = i % 32` is equivalent to:

```text
new = (m * old + sign * left * right + k) mod 251
```

Here, `left` and `right` are the current neighboring bytes with wraparound. The initial multiplier is 3 and the initial sign is positive.

After each iteration, the new byte controls the opcodes used in the next iteration:

- The multiplier becomes `1 + new % 9`.
- The arithmetic operator becomes addition for even values and subtraction for odd values.

This explains the self-modifying behavior: those instructions are written back into the Befunge grid instead of being stored as ordinary variables.

Since 251 is prime and the multiplier is always between 1 and 9, its modular inverse always exists. Therefore, the original byte can be recovered with:

```text
old = (new - sign * left * right - k) * inverse(m, 251) mod 251
```

Starting from the target state, I undo the iterations in reverse order. The previous iteration's output is still present in the left neighbor at that point, allowing both the multiplier and sign to be reconstructed without guessing.

## Solver

Save the following as `solve.py` in the same directory as the challenge files:

```python
from befunge import load, run

src = open("torsion.bf").read()
grid = load(src)

# Decode the expected final state.
a = [
    16 * (grid[2][j] - 65) + grid[3][j] - 65
    for j in range(1, 33)
]

# Reproduce the rolling key schedule.
k = 137
keys = []

for i in range(128):
    r = k % 3
    x = (k + i // 32 + 3 * (i % 32)) % 79
    y = 6 + r + r // 2
    k = (7 * k + grid[y][x]) % 251
    keys.append(k)

# Undo each transformation in reverse order.
for i in reversed(range(128)):
    j = i % 32

    prev = a[(j - 1) % 32]
    nxt = a[(j + 1) % 32]

    m = 1 + prev % 9 if i else 3
    sign = 1 if not i or prev % 2 == 0 else -1

    a[j] = (
        (a[j] - sign * prev * nxt - keys[i])
        * pow(m, -1, 251)
    ) % 251

flag = bytes(a).decode()

print(flag)
print(run(src, flag))
```

### Execution

```bash
python3 solve.py
```

```text
Shaastra{s3lf_r3wr1t1ng_0pc0d3s}
Correct!
```

## Flag

```text
Shaastra{s3lf_r3wr1t1ng_0pc0d3s}
```

## Conclusion

The difficulty of Torsion comes from its two-dimensional control flow and self-rewriting instructions. Once the key schedule and byte transformations are understood, the checker can be inverted systematically using modular arithmetic.

No brute force or modifications to the original checker were required. The recovered flag was verified using the supplied reference interpreter.

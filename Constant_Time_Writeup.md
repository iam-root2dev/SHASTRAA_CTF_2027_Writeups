# Constant Time — Shaastra CTF

**Category:** Crypto  
**Challenge:** Constant Time

## Challenge

The challenge provides a modified AES implementation and three relevant files:

- `ctaes.py` — the modified cipher implementation
- `memo.txt` — a public plaintext memo
- `memo.txt.enc` — the encrypted memo
- `vault.txt.enc` — the encrypted prize-vault message

The memo and vault were encrypted with the same key.

## Analysis

I inspected the S-box implementation in `ctaes.py`. Standard AES computes its S-box by taking a multiplicative inverse in GF(2⁸), then applying an affine transformation. This implementation skips the inversion step and applies only the affine transformation.

That omission makes the S-box affine. The rest of the cipher uses XORs and fixed permutations or linear transforms, and the key schedule uses this same affine S-box. Consequently, for a fixed plaintext, every ciphertext bit is an affine function of the 128 key bits.

Because the plaintext memo is known, `memo.txt` and `memo.txt.enc` provide enough known-plaintext data to recover the key.

## Key Recovery

I first encrypted the padded memo with an all-zero key to get a baseline ciphertext. Then, for each of the 128 key bits, I encrypted the memo with only that bit set. XORing each result with the baseline reveals the effect of that key bit on every ciphertext bit.

Those effects produce a system of equations over GF(2). I solved it with Gaussian elimination. The system had full rank, giving the following key:

```text
76bba2c68c5ad5edb0aa0eef76413e46
```

## Solver

Save this script next to `ctaes.py`, `memo.txt`, `memo.txt.enc`, and `vault.txt.enc`, then run it with Python 3.

```python
import ctaes

memo = open("memo.txt", "rb").read()
memo_ct = open("memo.txt.enc", "rb").read()
vault_ct = open("vault.txt.enc", "rb").read()

# Apply the same PKCS#7 padding used by ctaes.py.
padding = 16 - len(memo) % 16
padded_memo = memo + bytes([padding]) * padding
plaintext_blocks = [
    padded_memo[i:i + 16]
    for i in range(0, len(padded_memo), 16)
]

def encrypt_memo(key):
    round_keys = ctaes.expand_key(key)
    return b"".join(
        ctaes.encrypt_block(block, round_keys)
        for block in plaintext_blocks
    )

# Encryption is affine in the key. Compare each one-bit key against
# the all-zero key to get that bit's effect on the ciphertext.
baseline = encrypt_memo(bytes(16))
effects = []

for bit_index in range(128):
    basis_key = bytearray(16)
    basis_key[bit_index // 8] = 1 << (bit_index % 8)

    result = encrypt_memo(bytes(basis_key))
    effects.append(bytes(a ^ b for a, b in zip(result, baseline)))

# Each row stores 128 coefficient bits and one augmented RHS bit.
rows = []
for byte_index, (base_byte, target_byte) in enumerate(zip(baseline, memo_ct)):
    difference = base_byte ^ target_byte

    for bit in range(8):
        coefficients = 0
        for key_bit, effect in enumerate(effects):
            if (effect[byte_index] >> bit) & 1:
                coefficients |= 1 << key_bit

        rhs = (difference >> bit) & 1
        rows.append(coefficients | (rhs << 128))

# Gaussian elimination over GF(2).
pivots = {}
for row in rows:
    value = row

    while value & ((1 << 128) - 1):
        pivot = (value & ((1 << 128) - 1)).bit_length() - 1

        if pivot in pivots:
            value ^= pivots[pivot]
        else:
            pivots[pivot] = value
            break

    if not (value & ((1 << 128) - 1)) and ((value >> 128) & 1):
        raise ValueError("Inconsistent equations")

if len(pivots) != 128:
    raise ValueError(f"Expected rank 128, got {len(pivots)}")

# Reduce to read each key bit from its pivot row.
for pivot, row in sorted(pivots.items()):
    for other in pivots:
        if other != pivot and ((pivots[other] >> pivot) & 1):
            pivots[other] ^= row

key_bits = 0
for pivot, row in pivots.items():
    if (row >> 128) & 1:
        key_bits |= 1 << pivot

key = bytes((key_bits >> (8 * i)) & 0xff for i in range(16))
print("Recovered key:", key.hex())

# decrypt_ecb takes the original key bytes.
print("Vault plaintext:", ctaes.decrypt_ecb(vault_ct, key))
```

## Flag

Decrypting `vault.txt.enc` with the recovered key reveals:

```text
Shaastra{no.inverse.no.nonlinearity.no.secret.a6d3}
```

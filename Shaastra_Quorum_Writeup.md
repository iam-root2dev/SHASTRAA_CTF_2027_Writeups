# Shaastra — Quorum

**Category:** Crypto  
**Difficulty:** —  
**Flag:** `Shaastra{never.zero.is.never.random.c58e}`

## Challenge

The vault uses 3-of-5 Shamir secret sharing over `GF(2^8)`. Shares are refreshed every hour while the 32-byte vault key remains unchanged. We are given every share held by Meera and Kabir, plus the encrypted vault data. Meera's share uses `x = 2`; Kabir's uses `x = 5`.

At first glance, each hour provides only two shares, below the 3-share threshold. The weakness is in how the polynomial coefficients are sampled.

## Vulnerability

For each key byte `k`, the implementation creates a degree-two polynomial:

\[
f(x) = k + ax + bx^2
\]

where `k = f(0)` and both `a` and `b` are selected from `1..255`. Thus the coefficients are guaranteed to be nonzero. The polynomial is freshly sampled every hour, but the same secret byte is reused.

For one deal, Meera and Kabir give:

\[
y_2 = k + 2a + 4b, \qquad y_5 = k + 5a + 17b
\]

All operations are in the AES field `GF(2^8)`, using the irreducible polynomial `0x11b`. For any candidate `k`, these two equations can be inverted to recover the coefficients `a` and `b` for that deal. The correct key byte is the candidate for which **both reconstructed coefficients are nonzero in every hourly deal**.

A wrong candidate shifts the reconstructed coefficients. Across 1,080 independent deals, it is overwhelmingly likely that at least one reconstructed coefficient will be zero. Repeating this test independently for all 32 byte positions reveals the key.

This defeats the intended protection because the implementation leaks information through its non-uniform coefficient distribution: zero is impossible for the random coefficients.

## Recovering the key

The matrix for the two known share coordinates is

\[
\begin{bmatrix}2 & 4\\5 & 17\end{bmatrix}
\begin{bmatrix}a\\b\end{bmatrix}
=
\begin{bmatrix}y_2 + k\\y_5 + k\end{bmatrix}
\]

and has a nonzero determinant in `GF(2^8)`, so each candidate `k` determines exactly one coefficient pair per deal. Enumerating all 256 possible byte values and applying the nonzero check identifies the secret.

The recovered 32-byte AES key was:

```text
26974403911edd1dd5a2bbbe529716838a31412a8ecc058df622e15d4d327a23
```

## Solver

Save the following script next to the extracted challenge files. It uses Python's `cryptography` package for AES-GCM decryption.

```python
import csv
from cryptography.hazmat.primitives.ciphers.aead import AESGCM


def gf_mul(a, b):
    """Multiply bytes in GF(2^8), modulo x^8+x^4+x^3+x+1 (0x11b)."""
    result = 0
    while b:
        if b & 1:
            result ^= a
        a <<= 1
        if a & 0x100:
            a ^= 0x11B
        b >>= 1
    return result


def gf_pow(a, exponent):
    result = 1
    while exponent:
        if exponent & 1:
            result = gf_mul(result, a)
        a = gf_mul(a, a)
        exponent >>= 1
    return result


def gf_inv(a):
    if a == 0:
        raise ZeroDivisionError("zero has no inverse in GF(2^8)")
    return gf_pow(a, 254)


def read_shares(path):
    with open(path, newline="") as f:
        return {
            int(row["hour"]): bytes.fromhex(row["share"])
            for row in csv.DictReader(f)
        }


meera = read_shares("shares_meera.csv")  # x = 2
kabir = read_shares("shares_kabir.csv")  # x = 5
assert meera.keys() == kabir.keys()

# Matrix rows are [x, x^2] for x=2 and x=5.
x1, x2 = 2, 5
x1_sq = gf_mul(x1, x1)  # 4
x2_sq = gf_mul(x2, x2)  # 17

det = gf_mul(x1, x2_sq) ^ gf_mul(x2, x1_sq)
det_inv = gf_inv(det)

key_bytes = bytearray()
for byte_index in range(32):
    matches = []
    for candidate in range(256):
        works_for_all_deals = True
        for hour in meera:
            z1 = meera[hour][byte_index] ^ candidate  # y2 + k
            z2 = kabir[hour][byte_index] ^ candidate  # y5 + k

            # Inverse of [[x1, x1^2], [x2, x2^2]] times [z1, z2].
            a = gf_mul(
                gf_mul(x2_sq, z1) ^ gf_mul(x1_sq, z2), det_inv
            )
            b = gf_mul(
                gf_mul(x2, z1) ^ gf_mul(x1, z2), det_inv
            )

            if a == 0 or b == 0:
                works_for_all_deals = False
                break

        if works_for_all_deals:
            matches.append(candidate)

    if len(matches) != 1:
        raise RuntimeError(
            f"Expected one candidate at byte {byte_index}, got {matches}"
        )
    key_bytes.append(matches[0])

key = bytes(key_bytes)
print("AES key:", key.hex())

# vault.enc layout: 12-byte nonce || 16-byte GCM tag || ciphertext.
blob = open("vault.enc", "rb").read()
plaintext = AESGCM(key).decrypt(blob[:12], blob[28:] + blob[12:28], None)
print(plaintext.decode())
```

Run it with:

```bash
python3 -m pip install cryptography
python3 solve.py
```

The output includes the release code and flag:

```text
Shaastra{never.zero.is.never.random.c58e}
```

## Takeaway

Refreshing shares does not help if the same secret is reused and the randomness leaks a detectable constraint. Shamir coefficients should be sampled uniformly from the entire field, including zero. The implementation's exclusion of zero made enough repeated two-share observations sufficient to recover the secret.

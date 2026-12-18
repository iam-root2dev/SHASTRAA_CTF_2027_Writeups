# Time Capsule — Crypto Write-up

**Event:** Shaastra  
**Category:** Crypto  
**Challenge:** Time Capsule  
**Flag:** `Shaastra{time.is.not.a.secret.key.2b9f}`

## Challenge overview

The archive contains three files:

- `note.txt` gives the sealing date and time: **28 November 2026, 11:47 PM**, in Chennai.
- `capsule.py` shows how the key and ciphertext are created.
- `capsule.bin` contains the IV followed by the encrypted message.

The sealer derives its AES key from the current millisecond timestamp:

```python
moment = time.time_ns() // 1_000_000
key = hashlib.sha256(str(moment).encode()).digest()[:16]
```

The message is then encrypted with AES-CBC and PKCS#7 padding. The binary layout is `IV || ciphertext`.

## Weakness

Hashing the timestamp does not make it secret. The note narrows the sealing time to one minute, leaving only **60,000 possible millisecond values** to check. For each candidate, we can recreate the key, decrypt the capsule, and validate the padding. The decrypted message contains a short note before the flag, so search the full plaintext rather than requiring the flag to start at byte zero.

## Solve script

Run this script from the directory containing `capsule.bin`. It uses PyCryptodome, which is also used by the provided sealer.

```python
from datetime import datetime
from pathlib import Path
from zoneinfo import ZoneInfo
import hashlib
import re

from Crypto.Cipher import AES
from Crypto.Util.Padding import unpad

blob = Path("capsule.bin").read_bytes()
iv, ciphertext = blob[:16], blob[16:]

# The note gives Chennai local time, which uses Asia/Kolkata.
minute_start = datetime(
    2026, 11, 28, 23, 47, tzinfo=ZoneInfo("Asia/Kolkata")
)
start_ms = int(minute_start.timestamp() * 1000)

for moment in range(start_ms, start_ms + 60_000):
    key = hashlib.sha256(str(moment).encode()).digest()[:16]
    plaintext_padded = AES.new(key, AES.MODE_CBC, iv).decrypt(ciphertext)

    try:
        plaintext = unpad(plaintext_padded, AES.block_size)
    except ValueError:
        continue

    match = re.search(rb"Shaastra\{[^}]+\}", plaintext)
    if match:
        print("Sealing time:", moment)
        print(plaintext.decode())
        print("Flag:", match.group().decode())
        break
else:
    print("No candidate found in the noted minute")
```

Install the dependency if needed:

```bash
python3 -m pip install pycryptodome
```

## Result

The matching timestamp is **28 November 2026, 11:47:50.721 PM IST**. Decryption reveals:

```text
Dear future me,
if you are reading this, the capsule worked. the code to claim the prize is
Shaastra{time.is.not.a.secret.key.2b9f}
- A
```

Therefore, the flag is:

```text
Shaastra{time.is.not.a.secret.key.2b9f}
```

## Takeaway

A timestamp is predictable metadata, not a cryptographic secret. Deriving an encryption key from a narrow, guessable time window makes the key searchable. Use a cryptographically secure random key, and protect or wrap it with a proper key-management scheme.

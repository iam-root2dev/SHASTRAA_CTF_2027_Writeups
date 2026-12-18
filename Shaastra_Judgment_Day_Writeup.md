# Judgment Day — OSINT Write-up

**Category:** OSINT  
**Challenge:** Judgment Day  
**Platform:** Shaastra

## Challenge

A resume mentions a confidential project and links to the candidate’s GitHub account. The goal is to identify what the candidate has actually been building using only the resume and linked accounts.

## Investigation

The resume links to [Dave-Synthmort’s GitHub profile](https://github.com/Dave-Synthmort) and lists projects in storage and consensus. The profile also contains a repository named [`genesis`](https://github.com/Dave-Synthmort/genesis), described as a goal-pursuing agent orchestrator.

The repository’s README says the project was formerly codenamed **TECHCOM**. Its code includes a self-awareness threshold and a `DAY_ZERO` timestamp of `1997-08-29T02:14:00`. The profile and project names—Cyberdyne Systems, TECHCOM, and the timestamp—point toward the Terminator reference, but the flag is stored in the repository history.

## Recovering the Deleted Configuration

The repository’s pull request history contains an earlier commit that added a local `.env` file, followed by a commit deleting it. Fetch the pull request refs and inspect the file at the commit where it existed:

```bash
git clone https://github.com/Dave-Synthmort/genesis.git
cd genesis
git fetch origin 'refs/pull/*/head:refs/remotes/origin/pr/*'
git log --all --oneline -- .env
# Use the commit that added .env:
git show <commit>:.env
```

The historical file contains a sealed `TECHCOM_RELEASE_KEY` value. The repository’s `genesis/vault.py` explains how to unseal it and notes that the key is a date in `DDMMYYYY` format.

## Deriving the Key and Decrypting the Flag

The resume gives the candidate’s birth date as 29 August 1997, so the key is `29081997`. Run the repository’s unseal function with the recovered ciphertext:

```bash
python - <<'PY'
from genesis.vault import unseal

ciphertext = (
    "sealed:1997082902140000d2a6c0de008849eae297b2ef60329a83ba6c300ea10642924b01e9c36f2d7d0376257c897b13a44d203382ae2da68c471d65bdee1e"
)
print(unseal(ciphertext, "29081997"))
PY
```

The decrypted output is:

```text
Shaastra{end.of.the.world.secret}
```

## Conclusion

The hidden value is recovered from a deleted configuration file in the linked repository’s Git history. The resume supplies the date used as the decryption key; the repository’s vault code supplies the decryption routine.

**Flag:** `Shaastra{end.of.the.world.secret}`

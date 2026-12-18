# Shaastra CTF 2027 — Git World

**Category:** OSINT  
**Challenge:** Git World  
**Points:** 51

## Challenge Description

The repository's latest file does not show the complete flag. The challenge hints that the commit history contains additional information and that the repository has multiple branches.

## Investigation

After extracting the supplied archive, I entered the repository and inspected its branches and commit graph:

```bash
cd gitquestion
git branch -a
git log --all --oneline --graph
```

The repository has two branches, `master` and `side`. The default branch's latest `msg.txt` does not contain the full flag, so I examined the file's previous revisions:

```bash
git log --all -p -- msg.txt
```

An earlier revision of `msg.txt` contains the first flag segment:

```text
Shaastra{m@
```

The fourth commit's message says it helps reveal the second part. I inspected that commit's metadata with `git show` and found the author name `ster_!n`. The unusual `!` is part of the recovered text and must be preserved in the flag.

The remaining segment is on the other branch. I read the file directly from `side` without changing branches:

```bash
git show side:flag.txt
```

It contains:

```text
_g1t_commit}
```

## Flag Assembly

Combining the historical message, the fourth commit's author name, and the contents of `side/flag.txt` gives:

```text
Shaastra{m@ster_!n_g1t_commit}
```

## Takeaway

When a repository's current files appear incomplete, inspect the full commit history and every branch. Removed text can remain in earlier commits, while other flag fragments may exist only on a non-default branch.

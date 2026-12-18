# Shaastra CTF — Maze Puzzle

## Challenge Information

| Field | Details |
| :--- | :--- |
| Challenge | Maze_puzzle |
| Category | Miscellaneous |
| Points | 53 |
| Techniques | DFS, backtracking, socket programming |

## Challenge Description

The challenge provides a remote maze with no map or binary. Players can move using `w`, `s`, `a`, and `d`. Some moves are blocked by walls, while others may terminate the session. The objective is to navigate safely to the exit and recover the flag.

```bash
nc 34.100.195.217 5002
```

## 1. Initial Reconnaissance

After connecting to the service, the server returned:

```text
You wake up inside a dark labyrinth. Navigate using w/s/a/d.
Start. (exits: 1)
Move>
```

I tested each direction from a fresh connection to determine the valid starting move.

| Direction | Server response |
| :--- | :--- |
| `w` | Blocked by a wall. |
| `s` | Blocked by a wall. |
| `a` | Blocked by a wall. |
| `d` | Moved. (exits: 2) |

This established that the only valid initial move was east (`d`). It also revealed how the service distinguishes successful moves from blocked ones.

## 2. Solution Approach

The maze can be modelled as a graph in which each reachable cell is a vertex and each legal movement is an edge. Instead of navigating manually, I used depth-first search (DFS) to explore the maze automatically.

Each position was represented by a pair of coordinates, with the starting point at `(0, 0)`.

- Attempt unexplored directions and record successfully reached positions.
- Ignore blocked moves and avoid revisiting already explored cells.
- Backtrack using the opposite direction when a branch is exhausted.
- If a move produces an unexpected response or terminates the session, reconnect and replay the previously known safe path.
- Stop as soon as a response contains a flag matching `Shaastra{...}`.

The solver assumes that movements follow a fixed two-dimensional grid and that reconnecting resets the player to the same starting position.

## 3. Python Solver

The following DFS solver was prepared to navigate the challenge. It uses only Python's standard library and can run on Windows or Linux.

```python
import socket
import re
import sys
import time

HOST = "34.100.195.217"
PORT = 5002

DIRS = {
    "w": (0, 1),
    "s": (0, -1),
    "a": (-1, 0),
    "d": (1, 0),
}

BACK = {"w": "s", "s": "w", "a": "d", "d": "a"}
visited = set()
sock = None
sys.setrecursionlimit(10000)


def receive():
    data = b""
    try:
        while b"Move>" not in data:
            chunk = sock.recv(4096)
            if not chunk:
                break
            data += chunk
            if re.search(rb"Shaastra\{[^}]+\}", data):
                break
    except socket.timeout:
        pass

    return data.decode(errors="replace")


def move(direction, path):
    time.sleep(0.15)
    sock.sendall((direction + "\n").encode())
    response = receive()

    flag = re.search(r"Shaastra\{[^}]+\}", response)
    if flag:
        print("\n[+] FLAG:", flag.group())
        print("[+] ROUTE:", path)
        sys.exit(0)

    if "Blocked by a wall" in response:
        return "wall"

    if "Moved." in response and "Move>" in response:
        return "moved"

    print("[!] Unexpected or fatal response:", response.strip())
    return "reset"


def reconnect(path=""):
    global sock

    if sock:
        sock.close()

    sock = socket.create_connection((HOST, PORT), timeout=5)
    receive()

    for direction in path:
        if move(direction, path) != "moved":
            raise RuntimeError("Could not replay safe route")


def dfs(x, y, path):
    visited.add((x, y))

    print(f"[*] Position: ({x},{y}) | Explored: {len(visited)} | Path: {path}")

    for direction, (dx, dy) in DIRS.items():
        nx, ny = x + dx, y + dy

        if (nx, ny) in visited:
            continue

        result = move(direction, path + direction)

        if result == "wall":
            continue

        if result == "reset":
            reconnect(path)
            continue

        dfs(nx, ny, path + direction)

        if move(BACK[direction], path) != "moved":
            reconnect(path)


reconnect()
dfs(0, 0, "")
print("Search finished. No flag found.")
```

Save the script as `solve.py` and execute:

```bash
python solve.py
```

## 4. Recovered Flag

The recovered flag was:

```text
Shaastra{y0u_3sc4p3d_th3_gl4d3_n0w_run_m4z3_runn3r}
```

## Conclusion

The key observation was that server responses reveal enough information to explore the maze without knowing its layout beforehand. Using DFS with position tracking, backtracking and safe-path replay turned a manual navigation challenge into an automated graph traversal problem.

The final flag was recovered during the run. The exact winning movement sequence was not retained in the available transcript, so it is not reproduced here.

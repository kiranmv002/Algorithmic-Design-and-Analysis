# Hamiltonian Path Problem

## Problem Statement
```

Given a graph G with V vertices.
Find a path that visits EVERY vertex EXACTLY ONCE.

Hamiltonian PATH → visit all vertices once
Hamiltonian CYCLE → visit all vertices once
                    AND return to start
```

## Why It's Hard
No known polynomial time algorithm!
It's an NP-Complete problem.
Best known algorithms are exponential.

## Difference from Euler Path
| Feature | Euler Path | Hamiltonian Path |
|---------|-----------|-----------------|
| Visits | Every EDGE once | Every VERTEX once |
| Complexity | O(V+E) | NP-Complete |
| Detection | Easy (degree check) | Hard |

## Example
```
Graph:
0 — 1 — 2
|       |
3 — — — 4

Hamiltonian path: 0 → 1 → 2 → 4 → 3 ✅
All vertices visited exactly once!

Hamiltonian cycle: 0→1→2→4→3→0 ✅
Returns to start!
```
## Backtracking Approach
```
Start from vertex 0.
Track visited vertices.
At each step try all unvisited adjacent vertices.
If all V vertices visited → PATH FOUND!
If stuck → BACKTRACK.
```
## Step by Step (above graph)
```
path = [0], visited = {0}

From 0: try 1
path = [0,1], visited = {0,1}
  From 1: try 2
  path = [0,1,2], visited = {0,1,2}
    From 2: try 4
    path = [0,1,2,4], visited = {0,1,2,4}
      From 4: try 3
      path = [0,1,2,4,3], visited = {0,1,2,3,4}
      All V=5 vertices visited! ✅
      PATH FOUND: 0→1→2→4→3
```
## Real World Applications
→ Travelling Salesman Problem (TSP)
→ Circuit board drilling
→ DNA fragment assembly
→ Route planning

## Complexity
```
Time:  O(V!) — factorial
Space: O(V)  — path array + visited array
```

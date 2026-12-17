# Sudoku Solver

## Problem Statement
```
Fill a 9×9 grid with digits 1-9 such that:
→ Each ROW contains digits 1-9 (no repeat)
→ Each COLUMN contains digits 1-9 (no repeat)
→ Each of the nine 3×3 SUBGRIDS contains 1-9

Empty cells are represented as 0.
```
## Example
Input:
```
5 3 0 | 0 7 0 | 0 0 0
6 0 0 | 1 9 5 | 0 0 0
0 9 8 | 0 0 0 | 0 6 0
------+-------+------
8 0 0 | 0 6 0 | 0 0 3
4 0 0 | 8 0 3 | 0 0 1
7 0 0 | 0 2 0 | 0 0 6
------+-------+------
0 6 0 | 0 0 0 | 2 8 0
0 0 0 | 4 1 9 | 0 0 5
0 0 0 | 0 8 0 | 0 7 9
```


## Backtracking Approach
1. Find next empty cell (value = 0)
2. Try digits 1 to 9

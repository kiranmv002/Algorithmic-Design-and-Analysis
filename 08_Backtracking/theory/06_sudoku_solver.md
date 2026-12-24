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
3. Check if digit is SAFE:
   → Not in same row
   → Not in same column
   → Not in same 3×3 box
4. If safe → place digit → recurse
5. If no digit works → BACKTRACK
   (reset cell to 0)
6. If no empty cell found → SOLVED! ✅


## Safety Check for digit d at (row, col)
```

Row check:    d not in grid[row][0..8]
Column check: d not in grid[0..8][col]
Box check:    Find box start:
              boxRow = (row/3) * 3
              boxCol = (col/3) * 3
              d not in 3×3 box starting at (boxRow, boxCol)
```

## Why Backtracking Works
Sudoku has constraints.
Invalid placements are detected EARLY.
Backtracking prunes massive portions of search space.
Most puzzles solved in milliseconds!

## Complexity
```
Time:  O(9^(empty cells)) worst case
       (9 choices for each empty cell)
Space: O(1) — grid is fixed size 9×9
       O(81) recursion depth at most
```

# String Algorithms — Introduction

## What is Pattern Matching?
Given:
TEXT    = "AABAACAADAABAABA"
PATTERN = "AABA"

Find all positions where PATTERN occurs in TEXT.

## Why It Matters
→ Search engines (find words in documents)
→ Text editors (Ctrl+F find)
→ DNA sequence matching
→ Intrusion detection systems
→ Plagiarism detection
→ Spell checkers

## Three Main Algorithms

| Algorithm | Time | Space | Key Idea |
|-----------|------|-------|----------|
| Naive | O(N×M) | O(1) | Try every position |
| KMP | O(N+M) | O(M) | Use prefix function |
| Rabin-Karp | O(N+M) avg | O(1) | Rolling hash |

Where N = length of text, M = length of pattern

## Key Terms
Text:    The string we search IN
Pattern: The string we search FOR
Match:   Position where pattern found in text
Shift:   How many positions to move pattern

## Why Naive is Slow?
Text    = AAAAAAAAAB (10 A's then B)
Pattern = AAAAB

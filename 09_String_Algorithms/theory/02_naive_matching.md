# Naive Pattern Matching

## Algorithm
For each position i in text (0 to N-M):
  Compare pattern with text[i..i+M-1]
  If all characters match → found at position i

## Example
Text    = "AABAACAADAABA"
Pattern = "AABA"

i=0: text[0..3] = AABA = AABA ✅ MATCH at 0
i=1: text[1..4] = ABAA ≠ AABA ❌
i=2: text[2..5] = BAAC ≠ AABA ❌
i=3: text[3..6] = AACA ≠ AABA ❌
i=4: text[4..7] = ACAA ≠ AABA ❌
i=5: text[5..8] = CAAD ≠ AABA ❌
i=6: text[6..9] = AADA ≠ AABA ❌
i=7: text[7..10]= ADAA ≠ AABA ❌
i=8: text[8..11]= DAAB ≠ AABA ❌
i=9: text[9..12]= AABA = AABA ✅ MATCH at 9

Matches found at positions: 0, 9


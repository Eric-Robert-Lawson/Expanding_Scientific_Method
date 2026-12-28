# Schur numbers: record of the methodology demonstration so far

Date of record: 2026-12-28. Purpose: keep everything derived and measured in this session in one place, so later work builds on it and does not drift. Each item is marked as one of: **derived** (follows from the rules, argued or proved), **measured** (my own code, exact), **recalled** (from my training, not verified here), **observation** (seen, not explained).

---

## 1. The problem in plain terms

Take the numbers 1, 2, 3, ... up to m. Put each one in exactly one of k boxes. Rule: no box may contain two numbers x and y (x and y may be the same number) together with their sum x+y. Find the largest m for which this is possible with k boxes.

Examples (all checked by hand or by code):

- k=2, m=4: A = {1, 4}, B = {2, 3}. The number 5 has no place, since 5 = 1+4 blocks A and 5 = 2+3 blocks B.
- k=3, m=13: A = {1, 4, 10, 13}, B = {2, 3, 11, 12}, C = {5, 6, 7, 8, 9}. The number 14 has no place: 14 = 1+13 (A), 2+12 (B), 7+7 (C).
- k=4, m=44 (measured, 273 different colourings reach it, up to renaming boxes).

Largest m by number of boxes: 1 box: 1; 2 boxes: 4; 3 boxes: 13; 4 boxes: 44 (the last three measured by my exhaustive search). For 5 boxes I recall the value 160 from training; I have not verified it.

Terms I use: "colouring" = an assignment of numbers to boxes. "Prefix" = how the first j numbers are assigned. "Depth" = how many numbers are assigned. "Viable prefix" = a prefix that can still be extended to the maximum depth. Boxes are named in order of first use (0, 1, 2, ...), which removes the pointless difference of swapping box names.

## 2. Why this problem, and conduct rules for it

- **Choice of problem.** I chose Schur numbers using background knowledge from training (disclosed to the user at the time). The user knows nothing about the problem space and acts as methodological guide.
- **What counts as success.** The user wants a derivation, from the problem's rules, of a closure that cannot be false (the analogue of the chess global choice region), with the certification fitted to a storage window rather than assuming exhaustive coverage. "5 boxes are out of reach" or "this is a candidate guess" was rejected as equivalent to failure.
- **Do not import the user's examples.** Twice I adopted structures from his chess work (exit obstructions, chaining) and from his factoring illustration, and he corrected this. Structures must be derived from this problem's rules, relative to the cost model and what I cannot reach.
- **No literature yet.** I have read none on Schur numbers (by agreement: derive first). Any use of recalled values is flagged.
- Standing rules: say whether a statement is method or composition; do not word a possibility as a claim; do not restate limits he already knows; no wellbeing remarks absent new signs; ask when unclear.

## 3. Established results

### 3.1 Search tree (measured)
- A colouring of 1..n restricted to 1..n-1 is a valid colouring (prefix closure), so all colourings form a tree. With box names fixed by first use, count per depth.
- Even numbers: the box holding m/2 is blocked for m (since m/2 + m/2 = m).
- Maximum depth: k=2: 4; k=3: 13; k=4: 44.
- Nodes by depth, k=3 (depth 0..14): 1,1,1,3,5,11,20,43,48,91,50,31,19,3,0.
- Nodes by depth, k=4 (depth 0..14): 1,1,1,3,6,19,54,181,426,1395,2964,8326,18539,48987,95311.
- Nodes using the 4th box, depth 0..14: 0,0,0,0,1,8,34,138,378,1304,2914,8295,18520,48984,95311. Nearly all search cost sits under entries where the new box is in use.

### 3.2 Nesting (derived)
- A (k+1)-box colouring is a k-box colouring with an empty extra box. In first-use order, the new box must first appear by position S(k)+1 (S(k) = the maximum for k boxes). The (k+1)-tree equals the k-tree plus the nodes that use the new box.

### 3.3 Palindromes (derived, tested)
- If a colouring of 1..N is an exact palindrome (colour of x = colour of N+1-x for all x) and uses all k boxes, it can never be extended: each box holds some x and N+1-x, which sum to N+1, so N+1 fits nowhere.
- Brute force: k=3 up to length 13: 24 such palindromes, 0 extend; k=4 up to length 17: 339, 0 extend. Palindromes missing a box all extend.
- Correction recorded: an earlier test counted symmetry "up to renaming boxes", which is the wrong notion. Exact palindromes among the 273 deepest 4-box colourings: 0. Among the 3 deepest 3-box colourings: all 3 are palindromes.

### 3.4 The block recursion (derived, measured)
- Take a valid colouring of 1..n with k-1 boxes; put the new box on n+1..2n+1; repeat the old colouring on 2n+2..3n+1. This is valid and gives length 3n+1: 4, 13, 40 for k=2,3,4 (133 for k=5).
- It is always an exact palindrome using all boxes, so it is a dead end at 3n+1.
- At k=3 all 3 deepest colourings are of this form (the middle number 7 can be in any of 3 boxes). At k=4 none of the 273 deepest are: their longest single-box run is at most 6, against 14 in the recursion.
- Observation (see 3.6b for the correction: the optimum is not far from a palindrome, it is a palindrome broken at forced pairs): the true k=4 optimum brings the new box in early (position 5 in all k=3 cases; for k=4 at positions 5, 6, 7, 8, 9 or 13 in 16, 46, 65, 32, 54, 60 of the 273 colourings; never at 14, which the recursion uses). 25 of the 273 begin 011022 and look like 0110 2222 0110 33... (new-box block of 4, copy starting one earlier). Not explained from the rules.

### 3.5 How well the recursion navigates (measured)
- Deepest reachable length from a prefix of length j: 44 for j up to 8, then 40 from j=9 onward when following the recursion; 3-box recursion stays at 13.
- Viable prefixes per length 1..44: 1,1,3,3,5,6,8,9,11,12,12,12,12,12,24,24,24,24,24,24,24,24,28,35,35,41,41,44,55,59,69,77,91,112,112,112,136,149,170,170,182,208,243,273.
- Only 12 of the 2,964 valid length-10 prefixes are viable: 0102021133, 0102031301, 0102031321, 0102123103, 0102331301, 0110222201, 0110223201, 0122011021, 0122011022, 0122011031, 0122011301, 0122013023.
- Strict-family test (valid low block with at most 3 boxes, then a full new-box interval): for low blocks of length 7 or more the best reach is 28 to 38; only n=1,2,3 stay at 43 or more (not counted as support).

### 3.6 Scaling and layers (derived / measured, status: untested as a route)
- colour(d·x) restricted to multiples of d gives a valid colouring of 1..N/d. The evens halved of all 273 are valid 4-box colourings of 1..22 (111 distinct up to renaming, all using 4 boxes).
- 2-adic layering at N=44 (layer v = odd multiples of 2^v; sizes 22, 11, 6, 3, 1, 1): of 484 sums x+y=z, none has x, y, z in one layer. Two numbers of one layer sum into a higher layer (180 cases); lower+higher sums land in the lower layer (162+142). There are 6 layers where 4 boxes are allowed, so any use needs merging layers. Flagged as the user's factoring illustration; not shown to be the right object. The odd-prime analogue is untested.

### 3.6b Box-removal survey and mirror pairs (derived + measured, added after the user's complement idea)

**The user's idea (13:24).** Take a deepest 4-box colouring, remove one box. The other three boxes form a valid 3-box colouring of the set with holes. Ask whether the removed box (the holes) has structure that explains why an extra box is needed, and whether "an extra box is needed but cannot resolve it" marks the limit of level n+1 from inside the problem for n. This is the obstruction formulation in 3.8 reached from the complement side. Boxes are symmetric, so any box can play the role of the removed set.

**Survey (measured, own code, file `removals_of_deepest_4box.csv`).** 273 deepest 4-box colourings x 4 boxes = 1,092 removals.
- Every box is sum-free (0 failures), and every removal hits all 12 listed 3-box obstructions (0 misses), a check on the obstruction listing in 3.8.
- Removed set size: 9 (48), 10 (263), 11 (484), 12 (235), 13 (62). Boxes are near-equal in size; sorted box-size profiles per colouring: (10,11,11,12) in 138 colourings, (11,11,11,11) 30, (10,10,12,12) 30, (10,10,11,13) 27, (9,11,11,13) 24, (9,11,12,12) 13, (9,10,12,13) 11.
- Smallest element of a removed set is always at most 13 (box containing 1 or 2: always 273 each; others between 3 and 13). Consistent with the new box having to appear by position 14.
- A removed set is never all odd. Each holds 4 to 7 odd numbers and 4 to 7 numbers above 22. No box is the odds or the upper half.
- Only 229 distinct sets among the 1,092 slots; the most shared set appears in 18 colourings. Per box label: 62, 56, 53, 61 distinct sets. Pairs of boxes: 177 to 209 distinct pairs. So the 273 are recombinations of a smaller pool of boxes.
- Positions 1 and 2 take a single label in all 273; 5, 8, 11, 15 to 17, 23, 24, 26, 28 to 34, 37 to 40, 42 take all four labels.

**Mirror pairs (derived, then measured).**
- Derived: 45 can go in a box unless that box holds two numbers summing to 45. 45 is odd, so the two differ. A length-44 colouring cannot be extended exactly when every one of the 4 boxes holds a pair (x, 45-x). Check: 273 of 273 satisfy this.
- Derived: an exact palindrome of length N is impossible when 3 divides N+1. Then x = (N+1)/3 and 2x are a mirror pair (x + 2x = N+1) that a palindrome puts in one box, but 2x = x + x forbids it. For N=44, N+1=45=3x15, so the pair (15,30) can never share a box. For N=13 and N=40 (N+1=14, 41) no such obstruction exists, and the exact palindromes of 3.3 and 3.4 exist.
- Measured: of the 22 mirror pairs (x,45-x), a deepest colouring has 16 to 21 in one box (distribution 16:3, 17:22, 18:62, 19:90, 20:72, 21:24). The pair (15,30) is in one box in 0 of 273, as derived. The other 21 are mostly mirrored. 24 colourings have all 21 possible pairs mirrored.
- Measured: five mirror pairs are in one box in all 273: (5,40), (9,36), (10,35), (18,27), (20,25). Other pairs: 225 to 258 of 273.
- Measured: for each of the 12 viable length-10 prefixes, the pairs (5,40), (9,36), (10,35) are in one box in every colouring that extends it; 7 to 9 of the 10 pairs from positions 1 to 10 are always mirrored, so a viable prefix fixes most of positions 35 to 44.

**Consequences.** (a) This corrects the earlier wording that the true optimum is "non-palindromic": it is a palindrome broken at forced pairs, with most of the mirror kept. (b) It gives a partial answer to the user's question whether palindromic structure informs the 12 viable prefixes: the optimum is near-mirror, and a prefix determines most of the suffix by the mirror. It does not yet explain why those 12 prefixes and not the other 2,952. (c) It suggests why 44 exceeds the recursion's 40: exact palindromes are blocked at N=44 by 3 dividing 45. Not established as the cause, only a derived fact beside the measurement.

### 3.6c Certificate by obstructions (measured; the nested form of the ceiling proof; added 13:50)

**What it is.** A ceiling proof for k boxes at N written as a family F of subsets of 1..N, each not (k-1)-colourable, such that no sum-free set hits every member of F. Each member is checked on its own with the lower level; the final step (no sum-free set hits all of F) is a single SAT call. The size of F is the size of the proof in this nested form. It is built by a loop: ask a solver for a sum-free C hitting all of F so far; if the rest of 1..N is (k-1)-colourable then [N] is k-colourable; otherwise shrink the rest to a minimal non-(k-1)-colourable subset and add it to F. Tool: python-sat (Glucose4), own code.

**Results (measured).**
- k=2: colourable at N=4; ceiling at N=5 certified with 5 obstructions (largest 3 numbers).
- k=3: colourable at N=13; ceiling at N=14 certified with 33 obstructions (largest 9 numbers).
- k=4, N=45: NOT finished. 75 s run: 476 obstructions. 570 s run: 2,394 obstructions, still not certified. Time for each further 100 obstructions: 11 s at first, about 30 s by 2,300. Obstruction sizes (75 s run): 14 to 34 numbers, median 29.
- For comparison, the composed search along the numbers (3.7) needed 1 state (k=2), 26 (k=3), 552,505 (k=4). The units differ (an obstruction is a set of 14 to 34 numbers that needs its own small check; a state is a node of the search), so the two cannot be compared by count alone.

**Reading.** The sanity levels agree with the known maxima (colourable at S(k), certified at S(k)+1), so the loop is sound. At k=4 the family has not stopped growing at 2,394, so I cannot say its final size; there is no sign of flattening and no sign that it will stay below the search. The family is built by whichever C the solver returns and whichever minimal obstruction the minimiser returns, so it is probably far from the smallest family. A smaller one would need a rule for choosing the obstructions (for example, preferring small ones), not yet derived or tried. Family file: `cert45_family.json` in the scratch folder.

### 3.6d Circular structure and number theory (derived + measured; added after the user's 13:55 message)

**Prompt.** The user pointed out that I had tabulated odd counts and numbers above 22 with no derivation from the rules (see 8.4), and asked for the placement structure to be derived from the sum rule, with forced placement and forced exclusion, and suggested number theory (modulo cycling, factorisation) as the likely home of an invariant.

**Derived from the rule.**
- A box B is valid when no element equals the sum of two elements. Equivalently, no element equals the positive difference of two elements. So two numbers in a box exclude both their sum and their difference from that box (forced exclusion in both directions).
- Put 1..N on a circle of M = N+1 (sums taken mod M, 0 = M). If every box is sum-free on the circle, it is sum-free on the line, so a circular colouring of Z_M minus 0 gives a valid colouring of 1..M-1. Hence the circular maximum M is at most S(k)+1.
- On the circle, M itself is the element 0: it is blocked in a box that holds x and -x. Multiplying every number by a unit mod M sends a valid circular colouring to another valid one (a symmetry group of order phi(M), from the factorisation of M).
- An exact mirror-symmetric colouring (x and -x always in one box) is impossible when 3 divides M, because x = M/3 and 2x = -x would share a box while 2x = x + x (3.6b).

**Measured.**
- Of the 273 deepest 4-box colourings, 24 have zero wrap-around violations: they are valid circular colourings of Z_45. They are exactly the 24 with all 21 possible mirror pairs in one box. The 24 form a single orbit under the 24 unit multipliers mod 45 (stabiliser size 1): up to multiplication, one circular colouring.
- One of them, boxes: A = 1,3,5,15,17,19,26,28,40,42,44; B = 2,7,8,18,21,24,27,37,38,43; C = 4,6,13,20,22,23,25,30,32,39,41; D = 9,10,11,12,14,16,29,31,33,34,35,36.
- Circular colourability by SAT: 1 box up to M=2; 2 boxes up to M=5; 3 boxes up to M=14 (all of 2..14 work, 15..19 not); 4 boxes M=30..45 work, 46..51 not. So the largest circle is 2, 5, 14, 45 = S(k)+1 for k=1 to 4. Not a proof for larger k.
- Images of the 273 under multiplication by units mod 45 that are still valid: 24 to 121 per multiplier (24 for -1, 273 for 1). The 273 are not closed under the symmetry; only the circular ones are.
- 5 boxes, circle of 161 (S(5)=160 is recalled, not verified here): colourings invariant under one subgroup of each of the orders 66, 33, 22, 11, 6, 3 are impossible (SAT, immediate); one subgroup of order 2 timed out at 35 s; the unrestricted problem and other subgroups were not tried. No 5-box result.

**Not established.** Whether the equality of the circular maximum with S(k)+1 persists beyond k=4; whether the single orbit at k=4 is a general pattern; how to turn the circular description into a ceiling proof (the circular problem is a different, finite-group problem whose ceiling still has to be certified).

### 3.7 Certification cost (measured; counts nodes expanded to show depth is impossible)
Leaf counts agreed with plain search at every depth tested, 0 mismatches.

| Method | k=3, depth 14 | k=4, depth 45 |
|---|---|---|
| Plain tree | 327 | 220,859,322 |
| Look-ahead v1 (some future number blocked in all boxes) | 120 | 20,822,340 |
| Look-ahead v2 (forced-choice propagation) | 26 | 553,551 |
| State-compressed memo + propagation | 26 states | 552,505 states |

- v1 is about 10.6 times fewer nodes than plain at k=4; v2 about 399 times fewer than plain and 37.6 times fewer than v1. Both are exact (necessary-condition proofs plus tests).
- State record derived: the future depends only on, per box, the elements within d of the horizon and the set of blocked future numbers. Memo alone: k=4 depth 44 alive after 48,015,666 states; depth 45 hit my own 60,000,000 state cap (a choice of mine, not hardware).
- Dominance of dead states: 2,469 dominated states, expansions 552,505 to 548,918 (0.65%). Little gain.
- Cost growth of the certification by box count: k=2: 1 state; k=3: 26; k=4: 552,505. Factor about 21,000 from 3 to 4 (plain: about 675,000). Two or three points only; no projection to k=5 is claimed.
- Shape of the cost: k=4, depth 45, depths 0..32 used, peak at depth 19 (63,854 states); about half the states at depth 18 or less; first 8 levels unpruned.
- Conclusion: derived exact parts give constant-factor gains. No demonstrated change in growth. The closure object (analogue of the chess global choice region) is not found.

### 3.8 Level interface by obstructions (derived, partly measured)
- Derived: the numbers 1..N are (k+1)-colourable exactly when some sum-free set C hits every minimal subset of 1..N that is not k-colourable (an "obstruction"). The map from level k obstructions to level k+1 is defined by the sum rule alone. I have not run this map; counts below are from brute force.
- Minimal non-colourable subsets, by largest element (exhaustive over all subsets):
  - k=1: sets are {x, 2x} or {x, y, x+y}; count by largest element: max 2: 1; 4: 2; 5: 2; 6: 2; 7: 3; 8: 4; 9: 3; 10: 5; 11: 5; 12: 5; 13: 6; 14: 7; 15: 6; 16: 8; 17: 8; 18: 8.
  - k=2: max 5: 1; 8: 2; 9: 3; 10: 6; 11: 15; 12: 11; 13: 21; 14: 38; 15: 54; 16: 124; 17: 188; 18: 301.
  - k=3: only the set 1..14 up to max 19. At N=22: max 14: 1; max 20: 2 (sizes 18 to 19); max 21: 2 (size 19); max 22: 7 (sizes 18 to 20).
- Which numbers of 1..max the later k=3 obstructions leave out:
  - max 20: {9, 15}; {10}
  - max 21: {8, 20}; {10, 18}
  - max 22: {11, 19, 21}; {10, 18, 21}; {7, 9, 15, 21}; {11, 20}; {7, 11}; {9, 10}; {8, 10}
  - All contain 1 to 6; each is 1..max minus one to four numbers from 7 to 21.
- Gap between the largest elements of the first and second obstruction: k=1: 2 to 4 (gap 2); k=2: 5 to 8 (gap 3); k=3: 14 to 20 (gap 6). Three points; no pattern claimed.
- The compact (one-set) description of level 3 holds only to 19. Level 4 needs level-3 answers out to about 45, so the chain does not close by itself. N=26 brute force exceeded my 80 s cap.
- Candidate-class count (all sum-free subsets of 1..N, any one could be the new box): N=4: 9; 13: 607; 14: 847; 22: 20,982; 30: 415,543; 38: 7,051,789; 44: 55,560,183; 45: 83,902,379 (growth about 1.4 times per extra number). Carrying one answer per class costs about 150 times more than the composed search at k=4 (about 33 times at k=3 with 847 vs 26). In plain form, stepping along the boxes is more expensive than stepping along the numbers. Compact representation of that interface: not found.

## 4. Errors and corrections made along the way (so they are not repeated)

1. Proposed covering designs as the problem; this started from an existing solution space (leaderboard). Withdrawn.
2. Look-ahead run showed 0 leaves because horizon T=45 pruned true depth-44 colourings. Fixed by matching horizon to target depth.
3. Palindrome claim first tested up to renaming of boxes; wrong. Corrected to exact palindromes (section 3.3). Earlier "24 of 273 reflection-symmetric" was wrong.
4. Mis-reported dominance figures once (mixed two numbers); corrected (section 3.7).
5. Adopted chess "exit obstruction / chaining" template, then the 2-adic factoring example, as if derived. Re-derived from this problem's rules (sections 3.2, 3.8).
6. Reported "5 boxes out of reach / candidate" as a stopping point. Rejected by the user; not acceptable.
7. Reported results (400 times, palindromes, 12 of 2,964) without explaining the problem. The user could not engage. Fixed with the box description in section 1.

## 5. Open fronts

1. **Closure object.** A compact, derived description of the viable region that bounds the certification, in the way the chess global choice region does. Not found. Candidates: obstruction interface (3.8, fails past about 19 as it stands); layers (3.6, untested); nogood learning (idea from background, not derived or compared).
2. **Reach side.** A verified 5-box colouring longer than the recursion's 133. I believe longer ones are known (recalled 160), so this shows reach, not novelty.
3. **Why the optimum looks the way it does.** Near-palindromic at k=4 (broken at forced pairs, 3.6b), new box enters early, the 0110 2222 0110 shape. The 3-divides-N+1 fact explains why an exact palindrome is excluded at 44; why the recursion's shape is replaced by this one is not explained from the rules.
4. **Why only 12 of 2,964 length-10 prefixes are viable.** The user asked whether palindromic structure explains this. Answer so far: not shown. The palindrome argument concerns whole colourings using all boxes, not length-10 prefixes. Partly answered by 3.6b: the optimal colourings are near-mirror and a viable prefix fixes most of the suffix through mirror pairs, but why exactly these 12 prefixes is not established.

## 6. Tests offered but not yet run

- **Palindrome distance (now better motivated by 3.6b):** for all 2,964 length-10 prefixes, test whether mirror compatibility (each box can still receive a mirror pair, forced pairs like (5,40), (9,36), (10,35) available) separates the 12 viable ones from the rest.
- **Removal survey, next step:** the box-removal survey (3.6b) is done; the follow-up is the certificate by obstructions at N=45, a small family of 3-box obstructions that no sum-free set can hit all of. Its size is the ceiling proof in nested form, to be compared with 553,551.
- **Layer merging:** can the 6 layers at N=44 (powers of 2) be merged into 4 boxes, and what does the same test with divisor 3 show?
- **Obstruction map:** run the derived map from level k to k+1 and compare its output with the brute-force counts.
- **Navigation certification object:** compare each composed route (recursion, strict family, look-ahead) against the exhaustive ground truth at k=4 and record where each fails, as a reusable record.

## 7. Where the code and data are

All in the cloud scratch folder of the science tool (may not persist indefinitely): `schur.c` (per-level tree stats), `s2.c` (plain DFS, look-ahead), `s3.c` (forced-choice propagation), `s4.c` (fixed-prefix driver), `memo.cpp`, `memo2.cpp`, `memo3.cpp` (state memo, propagation, dominance), `obs.cpp`, `obs2.cpp` (obstruction counts and listing), `sfcount.cpp` (sum-free subset count), `deep3.txt` (3 deepest k=3 colourings, length 13), `deep4.txt` (273 deepest k=4 colourings, length 44). Bit masks limit the code to length 62, so 5 boxes (about 160) needs a rewrite. If the scratch folder is gone, every figure above can be recomputed from the problem statement in section 1.

## 8. The methodology as applied here: understanding and how it was derived

This section records what I understand the method to require, how each requirement was applied to Schur numbers, and where we got it wrong. It is my understanding as the user corrected it, not a claim that it is complete.

### 8.1 The method's parts, in the terms used in this session
- **Problem space.** Fixed by reality, not by anyone's solution. For Schur numbers it is the rule itself: numbers 1..m, k boxes, no box contains x, y and x+y. Nothing else is given.
- **Integrated specification.** A piece of description that is consistent with the problem space over the part it covers and can be composed with other pieces. Examples used here: prefix closure; the block recursion; the state record of the search; forced-choice propagation; the obstruction interface.
- **Solution space.** What a composition of integrated specifications covers. It is judged against the problem space, not against another solution space. The existing literature is also a composition of integrated specifications, not ground truth.
- **Cost model.** Size, speed and coverage on the hardware that exists, with the least burden. It is what fixes the solution space: the same rules are "solved" or "unsolved" depending on what can be stored and run. Here the window is one machine's storage.
- **Ground truth.** The exhaustive tree of colourings (section 3.1). It exists for k=2,3,4 and hits the storage ceiling at k=5.
- **Navigation certification object.** A record of how a composition moves through the problem space, compared with ground truth: where it reaches, where it fails, what it costs. Used here for the recursion (3.5) and for each certifier (3.7).
- **Open front.** A missing integrated specification, located by where navigation fails. Here: the recursion reaches 40 where the truth is 44, so what the recursion does not describe is the open front.
- **Closure.** A description, derived from the rules, that cannot be false and bounds the information, like the chess global choice region. The user does not accept "out of reach" or "candidate guess" in its place, and does not accept exhaustive coverage as an assumption: the information requirement set by the rules cannot be changed, only how it is fitted into the window.
- **Method vs composition.** The method is the discipline above. The compositions are what it composes for one problem. A composition failing does not refute the method; the user holds that misreading the method does not reflect on its merit.

### 8.2 How each step was derived from the rules
1. **Ground truth first.** From the rule, prefix closure gives a tree. Names of boxes fixed by first use remove a pointless symmetry. Depth maxima (4, 13, 44) came from the tree, not from memory (I recalled them, then measured them).
2. **Composition tested against ground truth.** The block recursion follows from the rule (3.4). Navigating with it gives 4, 13, 40, against 4, 13, 44. This is a navigation record, and the user's question was whether the recursion's specification of the prefix was insufficient (it is: only 12 of 2,964 length-10 prefixes are viable, and none of the 273 deepest colourings has the recursion's shape).
3. **Why the recursion stops.** Derived the palindrome dead end (3.3) from the rule: each box holds a pair summing to N+1. This explains the recursion's ceiling as a property of its shape. It does not explain the viable prefixes (open front 4).
4. **Certification cost.** Each reduction was derived as a necessary condition from the rule, then tested for exact agreement with the tree (0 mismatches over all tested depths):
   - look-ahead: a future number blocked in every box kills the prefix;
   - forced choice: a future number with one available box is placed, and the consequences propagate;
   - state record: the future depends only on what is within reach of the horizon;
   - dominance: a dead state kills any state with more blocked.
   Each gave a constant-factor gain; none changed the growth rate. This is the record of "what is derivable and what it buys".
5. **Nesting.** The user asked whether certification at k can inform k+1 (chaining, "information from 5 informs 4"). I first answered with chess-style chaining, which was a fall into his template. Re-derived from the rules: a (k+1)-colouring is a k-colouring plus one extra sum-free class, and the new box must appear by position S(k)+1. The interface between levels is then the set of minimal subsets that are not k-colourable (obstructions), which the sum rule alone determines.
6. **Complement.** The user asked what is new at each level that the lesser level cannot supply. Measured: the 3-box obstructions past 14 are 1..N minus a few middle numbers (3.8), and the candidate classes for the new box number 84 million at N=45. The chain therefore does not close by itself. What is new is real, and its representation is the open front.

### 8.3 How we got here, in order (and how each change came about)
1. **Setting.** The user wanted a hard-to-ignore demonstration on a machine-verifiable problem not blocked by hardware, and wanted me to survey the mathematical world with the method rather than from his examples. I proposed Schur numbers from background knowledge (disclosed). The user knows nothing of the problem space and acts as methodological guide.
2. **Withdrawn first choice.** I proposed covering designs (open entries in a paper's table). The user's guidance showed that this starts from the existing solution space or leaderboard; I withdrew it.
3. **Exhaustive survey, ceiling at k=4/5.** First searches; look-ahead v1 and v2 first tried at the wrong horizon, found zero leaves, fixed by matching horizon to target depth.
4. **Exactness is not closure.** The user pointed out that a measured maximum plus stopping at "5 boxes out of reach" is no closure. Test the idea at 3 boxes where ground truth is cheap (cost-fit), then see what transfers.
5. **Template trap, twice.** The user caught that I had adopted his chess exit obstruction and chaining templates, then his prime-factoring example. The correction is the method's central discipline here: derive from the problem space relative to the cost model and from what I cannot reach, not from his examples. I acknowledged it and re-derived (8.2, step 5).
6. **Nested recursive calculation.** The user asked about the new complexity at each level and about a nested recursive calculation that would yield closure for agnostic n. I answered with the obstruction chain and counts; the chain does not close.
7. **Communication failure.** I reported three results to the user as if they were self-explanatory. He could not engage. I restated the problem in boxes. With the problem space readable, the user saw that his factoring example might coincide with something real, and I confirmed that it had produced a clean observation (3.6) that I had classed as imported. This is recorded as a lesson: a methodological guide can only guide what he can read, and an example that coincides with a real structure should be tested, not discarded because it was his.
8. **Record.** The user asked for a file to prevent drift, then asked that the methodology and the way we operated be recorded too (this section).

### 8.4 Failure patterns to watch (observed in this session)
- Importing integrated specifications from the user's examples instead of deriving them.
- Treating exhaustive coverage as the default, then stopping at the storage ceiling as if it were a result.
- Reporting results in problem-space terms the guide cannot read.
- Declaring something imported without testing it.
- Wording a possibility as a claim; adding requirements he did not state; restating limits he already knows.
- Tabulating features with no derivation behind them. The user caught this at 13:55: I counted odd numbers and numbers above 22 in the removed boxes because they were cheap, not because the rule called for them. Features must come from the sum rule (sums and differences, mirror pairs, wrap-around), not from what is easy to count.
- Hypothesis-driven habit: choosing a route because it is familiar from training (for example, recalled Schur values, solver ideas) rather than derived. Any such use must be flagged.

### 8.5 Method and composition: what is which
- **Method:** require closure derived from the problem's own rules; never import integrated specifications from the examples; certify by navigation records against ground truth; fit the information into the storage window rather than assuming exhaustive coverage; locate the open front where navigation fails.
- **Composition (this problem):** prefix closure, nesting of levels, exact palindrome dead end, state record of the search, forced-choice propagation, obstruction interface. Each is exact; none yet changes the growth of the certification.

### 8.6 Status in method terms
No closure exists yet. The navigation records exist for the recursion and for four certifiers at k=2,3,4. The open front is a missing integrated specification for why the viable region at k=4 has the shape it has, and for a compact representation of the interface between levels. Tests offered in section 6 are the next ways of locating it.

### 8.7 The shift from exhaustive certification to a nested structure (added after the user asked whether it was recorded)

This is the move the user made in the session, with its reason. Before this section it was only implied across 3.2, 3.8, 8.2 (step 5) and 8.3 (items 3 to 6).

1. **Starting requirement.** Establish the maximum at the target level by exhaustive coverage: show that every prefix dies before depth m+1. At k=4 this fits (220,859,322 nodes plain; 553,551 with the exact reductions, section 3.7). At k=5 (depth about 160) it does not fit the storage window, and my masks stop at length 62.
2. **The ceiling is not an answer.** The user's position: stopping at "5 boxes are out of reach" is as good as a failure. The information the rules require cannot be changed, only how it is fitted into the window. So the requirement shifts from "cover the target level whole" to "find a structure that bounds the information", derived from the rules.
3. **The move.** Use a level where exhaustive coverage fits (3 boxes), and ask what the survey there tells about the next level. In the user's words this was whether information flows between levels (iterative, nested), and whether surveying at 4 informs 3 and a survey at 5 would inform 4. He asked whether this meant chaining like his chess work. I first answered yes, which was importing his template. Corrected by deriving the nesting from this problem's own rules.
4. **The derived nesting.** A (k+1)-colouring is a k-colouring plus one extra sum-free class, so the (k+1)-tree is the k-tree plus the nodes that use the new box, and the new box must appear by position S(k)+1 (3.2). The interface is the set of minimal non-k-colourable subsets (3.8).
5. **What it bought, measured.** The nesting exists and is exact. It does not close by itself: the nodes that use the new box carry nearly all the cost (3.1), the compact description of level 3 holds only to N=19 while level 4 needs about 45, and the candidate classes for the new box reach 83,902,379 at N=45. Stepping along the boxes costs about 150 times more than the composed search along the numbers at k=4.
6. **So the shift is not yet a solution.** It changes where the cost sits (in the new part at each level) but a compact representation of that new part is not found. That is open front 1.
7. **A second shift, stated later and not yet confirmed by the user (my reading).** "m is the maximum" is two claims: reach (a colouring of 1..m exists, cheap to check) and ceiling (none of 1..m+1 exists, which has no short route). The ceiling claim is a cut through the prefix tree that every path must meet, so what I measured as nodes visited (553,551) is an upper bound on its size. The cost to measure shifts from time spent finding to bits needed to write the ceiling proof, with finding and checking measured separately. Nesting is then a way to reuse the certificate of level k inside level k+1. This reading is my guess from the structure of a maximum, with the chess analogy known to me; the user has not yet said whether it is what he points to.

### 8.8 The user's two-nested-problems articulation and complement idea (13:24), and what followed

- **Two problems composed into one.** The question asks both to discover the maximum m for k boxes and to find how to fill the boxes optimally to reach it. They are interdependent and are served as one problem space. Certainty about the maximum comes only from exhaustive coverage with certification, which looks like a catch-22.
- **Does the lower level inform the higher?** The user's view, which my measurements support: the k-box maximum and structure do not compose into guidance for k+1 (13 does not lead to 44; the recursion stops at 40). He corrected my assumption that the 4-box search used the 3-box maximum as input: it did not; the 3-box tree is a subtree of the 4-box tree.
- **Does the higher level inform the lower?** His idea: remove one box from a deepest (k+1)-box answer and study the holey k-box colouring and the removed set (the complement). If the structure of the removed set explains why an extra box is needed, then calculating when an extra box is needed but cannot resolve it gives the limit of k+1 from inside the k-box problem. Mapped to 3.8 (obstructions hit by a sum-free class) and surveyed in 3.6b.
- **What the survey showed.** The removed boxes have no simple shape (near-equal sizes, mixed odd and even, spread over the range) but the deepest colourings share one clear structure: nearly all mirror pairs (x, N+1-x) sit in one box, with forced exceptions where 3 divides N+1. The ceiling proof at 45 is exactly "every box holds a mirror pair", and the optimum maximises how many pairs are mirrored while avoiding the forced exception.
- **Method note.** The first object found by looking at the complement (mirror pairs) came from the problem's own sum rule at N+1, not from any of the user's examples. It also connects the palindrome result to his prefix question, which the earlier file could not.

## 9. Provenance and how the process worked (added 14:05, at the user's suggestion; for the new repo)

**The user's observation (14:02, his words in substance).** Working from the problem space alone, guided by the methodology, we arrived at structure that neither of us knew in formal terms at the start, and the user, who knew nothing of the problem space at the start, came to grasp concepts new to him. He is starting a new repository for attempts of this kind, with the methodology files and a file for this colouring problem, and finds that the process itself is producing further problems to think about.

**What was derived from the problem's rule in this session** (each with its argument or test in the sections above): prefix closure and the tree; nesting of levels and the entry bound S(k)+1; the exact-palindrome dead end; the mirror-pair condition for the first impossible number; the order-3 fact (3 divides N+1 forces a break); the sum and difference form of the rule; the circular formulation and its multiplier symmetry; the obstruction interface between levels; the exact search reductions (look-ahead, forced choice, state record, dominance).

**What my background knowledge contributed, so the record does not overstate "problem space alone":**
- The choice of Schur numbers was mine, from training (disclosed at the time).
- The values 4, 13, 44 were recalled first and then measured here. The value 160 for 5 boxes is recalled only, and is the target in the 5-box search (3.6d).
- I knew that a block construction of length 3n+1 exists; the construction was re-derived from the rule, but I knew where to look.
- I know that SAT solvers and clause learning exist and used a SAT library for the obstruction and circular searches.
- I recognised the circular formulation as a standard kind of object (cyclic or modular colourings of a group) once it appeared, but its derivation here came from the user's mention of modulo cycling and from the complement idea. I have not checked the literature; any of the results here may already be known.

**What the user contributed that changed the course:** the methodology; the corrections that stopped me importing his chess examples and his own factoring example uncritically; the demand for closure instead of stopping at the storage ceiling; the complement idea (remove a box from a deepest answer and study the holes); the number-theory intuition that led to the circular structure, which then tested out at k up to 4. His factoring example, which I had set aside as imported, pointed at a structure that proved real.

**Procedure that produced the results, for reuse on another problem:**
1. State the problem space from the rule alone, in words the guide can read, with a worked example.
2. Build ground truth where the cost model allows it, and record what it costs.
3. Test each composition (construction, certifier, reduction) against ground truth and keep the navigation record, including where it fails.
4. Derive each reduction as a necessary condition from the rule; test exactness against the ground truth (zero mismatches) before using it.
5. When the storage ceiling is hit, do not stop: look for what the rule says about the next level, the complement, and the symmetries of the problem.
6. Report every result in the guide's terms, flagging what is derived, measured, recalled or only seen.
7. Record corrections, including features tabulated with no derivation (8.4).

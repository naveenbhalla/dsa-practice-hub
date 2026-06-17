# Dynamic Programming Patterns

At medium/hard level, DP problems fall into recognizable archetypes. Recognizing the archetype before coding is the skill.

---

## 1. 0/1 Knapsack

**Signal:** "Given N items, pick a subset to maximize/minimize a value subject to a constraint"  
**State:** `dp[i][w]` = best value using first `i` items with weight limit `w`  
**Transition:** `dp[i][w] = max(dp[i-1][w], dp[i-1][w-wt[i]] + val[i])`

**Problems:**
- [Partition Equal Subset Sum](https://leetcode.com/problems/partition-equal-subset-sum/) — Medium
- [Target Sum](https://leetcode.com/problems/target-sum/) — Medium
- [Last Stone Weight II](https://leetcode.com/problems/last-stone-weight-ii/) — Medium

---

## 2. Unbounded Knapsack

**Signal:** Items can be reused unlimited times  
**Transition:** `dp[w] = max(dp[w], dp[w-wt[i]] + val[i])` — same item reusable  

**Problems:**
- [Coin Change](https://leetcode.com/problems/coin-change/) — Medium
- [Coin Change II](https://leetcode.com/problems/coin-change-ii/) — Medium
- [Integer Break](https://leetcode.com/problems/integer-break/) — Medium

---

## 3. Longest Common Subsequence (LCS)

**Signal:** Two sequences, find length of shared structure  
**State:** `dp[i][j]` = LCS of `s1[0..i]` and `s2[0..j]`  
**Transition:**
```
if s1[i] == s2[j]: dp[i][j] = dp[i-1][j-1] + 1
else:              dp[i][j] = max(dp[i-1][j], dp[i][j-1])
```

**Problems:**
- [Longest Common Subsequence](https://leetcode.com/problems/longest-common-subsequence/) — Medium
- [Edit Distance](https://leetcode.com/problems/edit-distance/) — Hard
- [Distinct Subsequences](https://leetcode.com/problems/distinct-subsequences/) — Hard
- [Interleaving String](https://leetcode.com/problems/interleaving-string/) — Medium

---

## 4. Palindromic Subsequence / Substring

**Signal:** "Longest/count palindromic subsequence/substring in a string"  
**State:** `dp[i][j]` = property of substring `s[i..j]`  
**Transition:** Expand from center outward or shrink from edges inward

**Problems:**
- [Longest Palindromic Substring](https://leetcode.com/problems/longest-palindromic-substring/) — Medium
- [Palindromic Substrings](https://leetcode.com/problems/palindromic-substrings/) — Medium
- [Longest Palindromic Subsequence](https://leetcode.com/problems/longest-palindromic-subsequence/) — Medium

---

## 5. DP on Trees

**Signal:** "Maximum/minimum path sum, diameter, or count on a binary tree"  
**State:** Return value from recursive DFS carries bottom-up DP state  
**Key insight:** Split decisions — what to use for the answer at this node vs. what to return to parent

**Problems:**
- [Binary Tree Maximum Path Sum](https://leetcode.com/problems/binary-tree-maximum-path-sum/) — Hard
- [Diameter of Binary Tree](https://leetcode.com/problems/diameter-of-binary-tree/) — Easy (but teaches the pattern)
- [House Robber III](https://leetcode.com/problems/house-robber-iii/) — Medium

---

## 6. DP on Intervals

**Signal:** "Optimal way to split/merge an array, burst balloons, matrix chain"  
**State:** `dp[i][j]` = optimal cost for subarray `[i..j]`  
**Transition:** Try all split points `k` in `[i, j]`  
**Order:** Fill by increasing interval length

**Problems:**
- [Burst Balloons](https://leetcode.com/problems/burst-balloons/) — Hard
- [Strange Printer](https://leetcode.com/problems/strange-printer/) — Hard
- [Minimum Cost Tree From Leaf Values](https://leetcode.com/problems/minimum-cost-tree-from-leaf-values/) — Medium

---

## 7. State Machine DP

**Signal:** "At each step you're in one of a fixed set of states (hold, sold, cooldown)"  
**State:** `dp[day][state]`  
**Transition:** State transitions follow rules (can't buy after buy, etc.)

**Problems:**
- [Best Time to Buy and Sell Stock with Cooldown](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-with-cooldown/) — Medium
- [Best Time to Buy and Sell Stock III](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-iii/) — Hard
- [Best Time to Buy and Sell Stock IV](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-iv/) — Hard

---

## 8. Digit DP

**Signal:** "Count numbers in range [L, R] satisfying some digit-level property"  
**State:** `dp[pos][tight][...property state]`  
**Key:** `tight` flag — whether current prefix is still at the upper bound

**Problems:**
- [Non-negative Integers without Consecutive Ones](https://leetcode.com/problems/non-negative-integers-without-consecutive-ones/) — Hard
- [Numbers At Most N Given Digit Set](https://leetcode.com/problems/numbers-at-most-n-given-digit-set/) — Hard

---

## Decision Framework

```
See a DP problem?
│
├─ Two sequences involved?          → LCS family
├─ Items with weight/capacity?      → Knapsack family
│   ├─ Items reusable?              → Unbounded Knapsack
│   └─ Items used once?             → 0/1 Knapsack
├─ Palindrome in string?            → Palindromic DP
├─ Subarray/substring range?        → Interval DP
├─ On a tree?                       → Tree DP (DFS return value)
├─ States like hold/sell/cooldown?  → State Machine DP
└─ Count numbers with digit rules?  → Digit DP
```

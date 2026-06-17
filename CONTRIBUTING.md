# Contributing to DSA Practice Hub

This repo is for **medium–hard** level problem solving. Submissions should reflect the expected depth of a professional engineer — not just a working solution, but an understood one.

---

## 📁 File Naming Convention

```
problems/<topic>/<problem-slug>.<ext>
```

Examples:
```
problems/arrays/two-sum.py
problems/graphs/number-of-islands.java
problems/dynamic-programming/coin-change.cpp
problems/trees/serialize-deserialize-binary-tree.ts
```

Rules:
- Use **kebab-case** for filenames (match the LeetCode problem slug)
- One file per problem per language — if adding a second language, suffix with lang: `two-sum.java`
- No spaces in filenames

---

## 📝 Solution File Format

Every solution file **must** include this header block:

```
/**
 * Problem   : <Problem Title>
 * Link      : https://leetcode.com/problems/<slug>/
 * Difficulty: Medium | Hard
 * Pattern   : <e.g. Sliding Window, BFS, DP - Knapsack>
 *
 * Approach  :
 *   - Briefly explain the key insight (2–4 lines)
 *   - Why this approach over brute force?
 *
 * Complexity:
 *   Time  : O(?)
 *   Space : O(?)
 *
 * Edge Cases Handled:
 *   - Empty input
 *   - Single element
 *   - Negatives / overflow (if applicable)
 */
```

Any PR missing this header will be sent back for revision.

---

## 🌿 Branch Naming

```
solution/<topic>/<problem-slug>
```

Examples:
```
solution/dp/coin-change
solution/graphs/course-schedule
solution/trees/lca-binary-tree
```

---

## ✅ PR Checklist

Before opening a PR, confirm:

- [ ] Header block is complete (problem, link, difficulty, pattern, complexity)
- [ ] Solution is correct on LeetCode (paste your submission screenshot or mention AC)
- [ ] At least one edge case mentioned
- [ ] If there's a brute-force, the optimal approach is the primary submission
- [ ] Filename follows kebab-case convention
- [ ] File is in the correct `problems/<topic>/` folder

---

## 🔍 Code Review Expectations

Reviewers should check for:
- **Correctness** — does it pass edge cases?
- **Complexity** — is the stated Big-O accurate?
- **Readability** — are variable names meaningful?
- **Alternatives** — is there a better approach worth noting?

Leave comments as suggestions, not demands. The goal is learning.

---

## 🚫 What Not to Submit

- Easy LeetCode problems (this repo is Medium+)
- Solutions without complexity analysis
- Copy-pasted solutions without understanding
- Multiple problems in one PR

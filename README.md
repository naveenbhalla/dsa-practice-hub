# 🧠 DSA Practice Hub

> A collaborative repository for **medium–hard level** DSA and LeetCode problem solving.  
> Built for engineers who are past the basics and want to sharpen problem-solving depth, pattern recognition, and interview readiness.

![Problems Solved](https://img.shields.io/badge/Problems%20Solved-0-blue)
![Contributors](https://img.shields.io/github/contributors/naveenbhalla/dsa-practice-hub)
![Last Commit](https://img.shields.io/github/last-commit/naveenbhalla/dsa-practice-hub)

---

## 📐 Scope

This repo targets **LeetCode Medium → Hard**, with focus on:
- Pattern-first thinking (not brute-force memorization)
- Time/space complexity analysis on every solution
- Multiple approaches per problem (brute → optimal)
- Mock interview readiness

**Assumed knowledge:** Big-O notation, basic data structures, recursion.

---

## 📂 Repository Structure

```
dsa-practice-hub/
├── problems/                  # Solutions grouped by topic
│   ├── arrays/
│   ├── strings/
│   ├── linked-list/
│   ├── stack-queue/
│   ├── trees/
│   ├── graphs/
│   ├── dynamic-programming/
│   ├── greedy/
│   ├── backtracking/
│   ├── binary-search/
│   ├── heap/
│   ├── trie/
│   ├── bit-manipulation/
│   └── math/
│
├── patterns/                  # Reusable algorithmic patterns (core value)
│   ├── sliding-window.md
│   ├── two-pointers.md
│   ├── fast-slow-pointers.md
│   ├── merge-intervals.md
│   ├── cyclic-sort.md
│   ├── in-place-reversal.md
│   ├── tree-bfs.md
│   ├── tree-dfs.md
│   ├── two-heaps.md
│   ├── subsets.md
│   ├── binary-search.md
│   ├── bitwise-xor.md
│   ├── top-k-elements.md
│   ├── k-way-merge.md
│   ├── dp-patterns.md
│   └── monotonic-stack.md
│
├── daily-challenges/          # Monthly daily problem logs
│   └── 2026-06/
│
├── mock-interviews/           # Curated interview problem sets
│   ├── rounds/
│   └── system-design/
│
├── leaderboard/               # Contribution tracking
│   └── progress.md
│
└── resources/                 # Curated study material
    ├── cheat-sheets.md
    ├── useful-links.md
    └── roadmap.md
```

---

## 🔁 Contribution Workflow

1. Pick a problem (from daily challenge, open issues, or self-chosen)
2. Fork or branch: `git checkout -b solution/topic-problem-name`
3. Add your solution under `problems/<topic>/`
4. Follow the [solution template](.github/SOLUTION_TEMPLATE.md)
5. Open a PR — others review, suggest alternatives, discuss complexity
6. Merged solutions become the canonical reference

See [CONTRIBUTING.md](CONTRIBUTING.md) for full rules.

---

## ⚡ Quick Start

```bash
git clone git@github-personal:naveenbhalla/dsa-practice-hub.git
cd dsa-practice-hub

# Create your solution
cp .github/SOLUTION_TEMPLATE.md problems/arrays/two_sum.md
# Fill in the template, then open a PR
```

---

## 📌 Labels Used in Issues/PRs

| Label | Meaning |
|-------|---------|
| `difficulty: medium` | LeetCode medium |
| `difficulty: hard` | LeetCode hard |
| `pattern: dp` | Dynamic programming pattern |
| `pattern: graph` | Graph traversal |
| `needs-review` | Awaiting peer review |
| `optimizable` | Has a better solution |
| `interview-freq: high` | Frequently asked in FAANG |

---

## 🏆 Leaderboard

See [leaderboard/progress.md](leaderboard/progress.md)

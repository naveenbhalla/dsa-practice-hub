# Complexity & Pattern Cheat Sheet

---

## Big-O Quick Reference

| Complexity | Name | Acceptable Input Size |
|------------|------|-----------------------|
| O(1) | Constant | Any |
| O(log n) | Logarithmic | Any |
| O(n) | Linear | ≤ 10⁸ |
| O(n log n) | Linearithmic | ≤ 10⁶ |
| O(n²) | Quadratic | ≤ 10⁴ |
| O(n³) | Cubic | ≤ 500 |
| O(2ⁿ) | Exponential | ≤ 25 |
| O(n!) | Factorial | ≤ 12 |

---

## Pattern Trigger Cheatsheet

| Problem Signal | Pattern to Use |
|----------------|---------------|
| Contiguous subarray/substring property | Sliding Window |
| Pair/triplet in sorted array | Two Pointers |
| Cycle detection in linked list / array | Fast & Slow Pointers |
| Find something in sorted/rotated array | Binary Search |
| "Next greater/smaller element" | Monotonic Stack |
| BFS on graph / shortest path | BFS + Queue |
| Permutations / combinations / subsets | Backtracking |
| Overlapping subproblems, optimal substructure | Dynamic Programming |
| Merge sorted structures, top K | Heap / Priority Queue |
| Prefix/word search | Trie |
| Connected components, union queries | Union-Find |
| Topological ordering, dependencies | Topological Sort |
| Range queries with updates | Segment Tree / BIT |
| Count complement pairs | HashMap |
| Intervals overlap/merge | Sort by start + greedy |

---

## Data Structure Operations

| Structure | Insert | Delete | Search | Notes |
|-----------|--------|--------|--------|-------|
| Array | O(n) | O(n) | O(n) | O(1) indexed access |
| Hash Map | O(1) avg | O(1) avg | O(1) avg | O(n) worst |
| Heap (min/max) | O(log n) | O(log n) | O(n) | O(1) peek top |
| BST (balanced) | O(log n) | O(log n) | O(log n) | In-order = sorted |
| Trie | O(m) | O(m) | O(m) | m = key length |
| Union-Find | O(α(n)) ≈ O(1) | — | O(α(n)) | With path compression |

---

## Sorting Algorithms

| Algorithm | Time (avg) | Time (worst) | Space | Stable |
|-----------|-----------|--------------|-------|--------|
| QuickSort | O(n log n) | O(n²) | O(log n) | No |
| MergeSort | O(n log n) | O(n log n) | O(n) | Yes |
| HeapSort | O(n log n) | O(n log n) | O(1) | No |
| TimSort (Python default) | O(n log n) | O(n log n) | O(n) | Yes |
| Counting Sort | O(n + k) | O(n + k) | O(k) | Yes |

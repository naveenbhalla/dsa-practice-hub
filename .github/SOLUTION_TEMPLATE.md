# Solution Template

Copy this file to `problems/<topic>/<problem-slug>.<ext>` and fill in all sections.

---

```python
"""
Problem   : <Problem Title>
Link      : https://leetcode.com/problems/<slug>/
Difficulty: Medium | Hard
Pattern   : <e.g. Sliding Window | Two Pointers | BFS | DP-Knapsack | Monotonic Stack>

Approach  :
  1. <Key insight — the "aha" moment>
  2. <How the data structure choice supports the approach>
  3. <Any pruning or optimization applied>

Complexity:
  Time  : O(?)  — justify briefly
  Space : O(?)  — justify briefly

Edge Cases:
  - []
  - Single element
  - All duplicates
  - Integer overflow (if applicable)
"""

# ─── Brute Force (for reference only, skip if obvious) ───────────────────────
def brute_force(input):
    # O(n^2) or worse — here for comparison
    pass


# ─── Optimal Solution ─────────────────────────────────────────────────────────
def solution(input):
    pass


# ─── Test Cases ───────────────────────────────────────────────────────────────
if __name__ == "__main__":
    assert solution([2, 7, 11, 15], 9) == [0, 1]
    assert solution([], 0) == []
    print("All tests passed")
```

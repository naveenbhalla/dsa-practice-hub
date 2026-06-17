# Sliding Window Pattern

---

## Core Idea

Use two pointers (`left`, `right`) to maintain a window over a sequence.  
Expand `right` to grow the window, shrink from `left` when a constraint is violated.  
Avoids O(n²) brute-force nested loops → O(n).

---

## Fixed-size Window Template

```python
def fixed_window(nums, k):
    window_sum = sum(nums[:k])
    result = window_sum

    for i in range(k, len(nums)):
        window_sum += nums[i] - nums[i - k]
        result = max(result, window_sum)

    return result
```

---

## Variable-size Window Template

```python
def variable_window(s):
    left = 0
    state = {}   # track window state (frequency map, count, etc.)
    result = 0

    for right in range(len(s)):
        # 1. Expand: add s[right] to window
        state[s[right]] = state.get(s[right], 0) + 1

        # 2. Shrink: while window violates constraint
        while <constraint_violated(state)>:
            state[s[left]] -= 1
            if state[s[left]] == 0:
                del state[s[left]]
            left += 1

        # 3. Update result
        result = max(result, right - left + 1)

    return result
```

---

## Key Problems

| Problem | Window Type | Difficulty |
|---------|------------|------------|
| [Longest Substring Without Repeating Characters](https://leetcode.com/problems/longest-substring-without-repeating-characters/) | Variable | Medium |
| [Minimum Window Substring](https://leetcode.com/problems/minimum-window-substring/) | Variable (shrink to min) | Hard |
| [Sliding Window Maximum](https://leetcode.com/problems/sliding-window-maximum/) | Fixed + Deque | Hard |
| [Longest Repeating Character Replacement](https://leetcode.com/problems/longest-repeating-character-replacement/) | Variable | Medium |
| [Permutation in String](https://leetcode.com/problems/permutation-in-string/) | Fixed | Medium |
| [Fruit Into Baskets](https://leetcode.com/problems/fruit-into-baskets/) | Variable (at most 2 types) | Medium |
| [Subarray Product Less Than K](https://leetcode.com/problems/subarray-product-less-than-k/) | Variable | Medium |

---

## Complexity
- **Time:** O(n) — each element enters and exits the window once
- **Space:** O(k) for fixed, O(alphabet size) for variable

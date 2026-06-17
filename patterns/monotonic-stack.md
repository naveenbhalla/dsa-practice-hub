# Monotonic Stack Pattern

**The most underrated pattern at medium/hard level.**

---

## Core Idea

Maintain a stack where elements are always in **monotonically increasing or decreasing** order.  
When the monotonicity is violated, pop and process — that popped element has found its "boundary".

---

## When to Use

| Signal | Type |
|--------|------|
| "Next greater element" | Monotonic Decreasing |
| "Next smaller element" | Monotonic Increasing |
| "Previous greater/smaller element" | Same — just iterate right-to-left |
| "Maximum rectangle / area" | Monotonic Increasing |
| "Sum of subarray minimums" | Monotonic Increasing |
| "Remove k digits to get smallest number" | Monotonic Increasing |

---

## Template

```python
# Next Greater Element (Monotonic Decreasing Stack)
def next_greater(nums):
    n = len(nums)
    result = [-1] * n
    stack = []  # stores indices

    for i in range(n):
        # while current element breaks monotonicity (is greater than stack top)
        while stack and nums[i] > nums[stack[-1]]:
            idx = stack.pop()
            result[idx] = nums[i]  # nums[i] is the next greater for idx
        stack.append(i)

    return result
```

```python
# Previous Smaller Element (Monotonic Increasing Stack)
def prev_smaller(nums):
    n = len(nums)
    result = [-1] * n
    stack = []  # stores indices

    for i in range(n):
        while stack and nums[stack[-1]] >= nums[i]:
            stack.pop()
        result[i] = stack[-1] if stack else -1
        stack.append(i)

    return result
```

---

## Key Problems

| Problem | Variant | Difficulty |
|---------|---------|------------|
| [Next Greater Element I](https://leetcode.com/problems/next-greater-element-i/) | Basic NGE | Easy |
| [Daily Temperatures](https://leetcode.com/problems/daily-temperatures/) | NGE with distance | Medium |
| [Largest Rectangle in Histogram](https://leetcode.com/problems/largest-rectangle-in-histogram/) | Monotonic increasing | Hard |
| [Trapping Rain Water](https://leetcode.com/problems/trapping-rain-water/) | Two pointer or stack | Hard |
| [Sum of Subarray Minimums](https://leetcode.com/problems/sum-of-subarray-minimums/) | Count contribution | Medium |
| [Remove K Digits](https://leetcode.com/problems/remove-k-digits/) | Build smallest | Medium |
| [132 Pattern](https://leetcode.com/problems/132-pattern/) | Decreasing stack | Medium |
| [Maximum Width Ramp](https://leetcode.com/problems/maximum-width-ramp/) | Pre-build + stack | Medium |

---

## Complexity

- **Time:** O(n) — each element is pushed and popped at most once
- **Space:** O(n) — stack

---

## Common Mistakes

1. **Storing values instead of indices** — always store indices; values can be retrieved, but indices carry position info needed for distance/width calculations
2. **Off-by-one on equal elements** — decide upfront: `>` vs `>=` in the while condition changes whether duplicates collapse
3. **Forgetting remaining stack** — after the loop, elements still in the stack have no next greater (result stays -1 or 0 depending on the problem)

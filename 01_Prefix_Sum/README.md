# Prefix Sum

Prefix-sum (cumulative-sum) is a technique that keeps a running total of elements seen so far. It's useful for answering range-sum queries and detecting subarrays with a target sum by reusing previous totals instead of recomputing sums repeatedly.

## How Prefix Sum is Calculated

Given an array `arr = [3, 1, 2, 4, 5]`, the prefix sum array is built as follows:

| Index | Value | Prefix Sum | Calculation |
|-------|-------|------------|-------------|
| 0     | 3     | 3          | 3           |
| 1     | 1     | 4          | 3 + 1       |
| 2     | 2     | 6          | 4 + 2       |
| 3     | 4     | 10         | 6 + 4       |
| 4     | 5     | 15         | 10 + 5      |

**Algorithm to build prefix sum array:**
```python
arr = [3, 1, 2, 4, 5]
prefix = [0] * len(arr)
prefix[0] = arr[0]  # First element
for i in range(1, len(arr)):
    prefix[i] = prefix[i-1] + arr[i]
# Result: prefix = [3, 4, 6, 10, 15]
```

**To find sum in range [i, j]:**
- Sum from index `i` to `j` = `prefix[j] - prefix[i-1]` (if i > 0)
- Example: Sum from index 1 to 3 = `prefix[3] - prefix[0]` = `10 - 3` = `7` (which is `1+2+4`)

---

## Key Ideas

- Maintain a running prefix sum `pref` while iterating the array.
- For problems that ask for subarrays summing to `k`, check whether `pref - k` has occurred before: if so, any previous index with prefix `pref-k` marks a subarray ending at the current index with sum `k`.
- Use a hashmap to store counts (or indices) of seen prefix sums for O(1) lookup.

---

## Example Problem (Use-Case)

- **LeetCode 724: Find Pivot Index** — https://leetcode.com/problems/find-pivot-index/

**Problem Statement:**
Given an array `nums`, find the index where the sum of all elements to the left equals the sum of all elements to the right.

**Example:**
```
Input: nums = [1, 7, 3, 6, 5, 6]
Output: 3
Explanation: At index 3, left sum = 1 + 7 + 3 = 11, right sum = 5 + 6 = 11
```

**Solution with Prefix Sum:**
1. Calculate the total sum of the array.
2. Iterate through the array, maintain a running `left_sum`.
3. At each index `i`, the `right_sum = total_sum - left_sum - nums[i]`.
4. If `left_sum == right_sum`, return `i`.
5. Otherwise, add `nums[i]` to `left_sum` and move to next index.

**Why Prefix Sum?**
- Instead of recalculating left and right sums at each index (O(n²)), we reuse the running total.
- O(n) time, O(1) space.

**Python Implementation:**
```python
def pivotIndex(nums):
    total_sum = sum(nums)
    left_sum = 0
    for i, num in enumerate(nums):
        right_sum = total_sum - left_sum - num
        if left_sum == right_sum:
            return i
        left_sum += num
    return -1
```

**Complexity:**
- Time: O(n) — two passes (one for total sum, one for checking each index).
- Space: O(1) — no extra data structures.

---

## More Complex Example: Subarray Sum Equals K

After mastering pivot index, tackle **LeetCode 560: Subarray Sum Equals K** — https://leetcode.com/problems/subarray-sum-equals-k/

This uses prefix sum + hashmap for O(n) efficiency on a harder problem.

**Short Explanation:**
- Iterate the array keeping `pref` = running sum.
- Keep a dictionary `seen` mapping prefix-sum → count of times it occurred. Initialize `seen = {0: 1}` so subarrays starting at index 0 are counted.
- At each element, update `pref`. The number of subarrays ending here with sum `k` equals `seen.get(pref - k, 0)`. Add that to the answer, then increment `seen[pref]`.

**Algorithm (outline):**
1. Set `pref = 0`, `ans = 0`, and `seen = {0:1}`.
2. For each `x` in `nums`:
   - `pref += x`
   - `ans += seen.get(pref - k, 0)`
   - `seen[pref] = seen.get(pref, 0) + 1`
3. Return `ans`.

**Complexity:
- Time: O(n) — single pass over the array.
- Space: O(n) — hashmap of distinct prefix sums.

Python reference implementation
```python
def subarray_sum(nums, k):
    seen = {0: 1}
    pref = 0
    ans = 0
    for x in nums:
        pref += x
        ans += seen.get(pref - k, 0)
        seen[pref] = seen.get(pref, 0) + 1
    return ans
```

Tips
- When values are large or you need indices instead of counts, store lists of indices for each prefix sum.
- For fixed-range queries (many queries on the same array), consider a prefix-sum array (no hashmap) and answer each query in O(1).

Related patterns: `Sliding Window` (when all numbers non-negative), `Hashing` (for prefix counts), `Two Pointer` (for some range-sum variants).

---

## Problems to Solve (In-Depth Understanding)

### Beginner Level
1. **LeetCode 724 — Find Pivot Index**
   - Find index where left sum equals right sum.
   - Teaches: using prefix sum for left/right balance queries.

2. **LeetCode 1480 — Running Sum of 1D Array**
   - Compute and return prefix sum array.
   - Teaches: basic prefix sum construction.

3. **LeetCode 560 — Subarray Sum Equals K**
   - Find count of subarrays with sum equal to `k`.
   - Teaches: hashmap + prefix sum to avoid brute force O(n²).

### Intermediate Level
4. **LeetCode 525 — Contiguous Array**
   - Find longest subarray with equal 0s and 1s.
   - Teaches: prefix sum + hashmap for equal-count subarrays (treat 0 as -1).

5. **LeetCode 974 — Subarray Sum Divisible by K**
   - Find count of subarrays divisible by `k`.
   - Teaches: modulo operations with prefix sum.

6. **LeetCode 523 — Continuous Subarray Sum**
   - Find if subarray sum is multiple of `k`.
   - Teaches: modulo + hashmap for repeated prefix patterns.

7. **LeetCode 1031 — Maximum Sum of Two Non-Overlapping Subarrays**
   - Find two non-overlapping subarrays of fixed length with max sum.
   - Teaches: prefix sum array for range queries + dynamic programming.

### Advanced Level
8. **LeetCode 930 — Binary Subarrays With Sum**
   - Count subarrays with sum equal to `goal` (binary array).
   - Teaches: prefix sum + hashmap for complex subarray queries.

9. **LeetCode 1310 — XOR Queries of a Subarray**
   - Preprocess array to answer XOR queries on ranges efficiently.
   - Teaches: prefix computation for XOR instead of sum.

10. **LeetCode 862 — Shortest Subarray with Sum at Least K**
    - Find shortest subarray with sum ≥ `k`.
    - Teaches: prefix sum + monotonic deque for complex range queries.

11. **LeetCode 1171 — Remove Zero Sum Consecutive Nodes from Linked List**
    - Remove consecutive nodes summing to zero.
    - Teaches: prefix sum + hashmap on linked lists.

### Practice Strategy
- **Start:** Problems 1–3 (basic prefix sum idea)
- **Middle:** Problems 4–7 (hashmap + modulo variations)
- **Advanced:** Problems 8–11 (optimize with deques, XOR, linked lists)
- **Key Insight:** Always ask: "Can I reuse a previous computation?" → That's where prefix sum shines.
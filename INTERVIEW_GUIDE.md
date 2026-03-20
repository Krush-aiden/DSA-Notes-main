# DSA Interview Guide for Frontend Roles (Product-Based Companies)

## Overview

This guide prioritizes DSA patterns by interview frequency and relevance for **frontend-heavy roles** at product-based companies like Amazon, Google, Microsoft, Flipkart, etc.

---

## 🔴 Must-Have Patterns (80% of Interviews)

Master these patterns first. They appear in most frontend interviews.

### 1. Two Pointer (`02_Two_Pointer`)

**Relevance:** 85% interview frequency

**Why:** String/array manipulation is fundamental in frontend — form validation, data filtering, DOM manipulation.

**Key problems:**
- Reverse a string/array
- Container with most water
- 3Sum / 2Sum
- Partition array (even-odd, positive-negative)
- Merge sorted arrays

**Interview tips:**
- Always think: "Can I use two pointers to reduce O(n²) to O(n)?"
- Common in: input validation, list reconciliation, sliding operations

**Time investment:** 25-30% of total DSA study

---

### 2. Sliding Window (`03_Sliding_Window`)

**Relevance:** 82% interview frequency

**Why:** "Find longest/shortest substring/subarray" is a classic pattern in frontend — search filters, pagination, data aggregation.

**Key problems:**
- Longest substring without repeating characters
- Minimum window substring
- Max consecutive ones
- Fruit into baskets
- Permutation in string

**Interview tips:**
- Fixed window vs variable window — understand both
- Use hashmap/set to track characters/frequencies
- Often combined with two pointers

**Time investment:** 30-35% of total DSA study

---

### 3. Depth-First Search (DFS) (`11_Depth_First_Search_DFS`)

**Relevance:** 75% interview frequency

**Why:** Tree/graph traversal, nested data structures (menus, categories, DOM trees).

**Key problems:**
- Inorder/Preorder/Postorder traversal
- Path sum
- Validate BST
- Flatten nested lists
- Clone graph

**Interview tips:**
- Master both recursive and iterative approaches
- Recognize problems: "traversal," "nested structure," "all paths"
- Common in: e-commerce category trees, permission hierarchies, DOM traversal

**Time investment:** 20-25% of total DSA study

---

### 4. Breadth-First Search (BFS) (`12_Breadth_First_Search_BFS`)

**Relevance:** 72% interview frequency

**Why:** Level-order operations, shortest path, recommendation systems.

**Key problems:**
- Level-order traversal
- Shortest path in unweighted graph
- Word ladder
- Rotting oranges
- Course prerequisites (topological sort with BFS)

**Interview tips:**
- Always use a queue (not recursion)
- Think in "levels" — especially for social graphs, user networks
- Common in: friend suggestions, recommendation algorithms

**Time investment:** 15-20% of total DSA study

---

## 🟡 Highly Likely Patterns (50-60% of Interviews)

Learn these after mastering must-haves. They appear frequently but are less universal.

### 5. Modified Binary Search (`10_Modified_Binary_Search`)

**Relevance:** 58% interview frequency

**Why:** Search optimization in sorted/rotated data; common in filter/pagination on large datasets.

**Key problems:**
- Search in rotated sorted array
- Find first/last position of element
- Peak element
- Find K closest elements

**Interview tips:**
- Master the template: left/mid/right pointers
- Rotated array is a classic variation
- Common in: search bars, typeahead, pagination

**Time investment:** 12-15% of total DSA study

---

### 6. Backtracking (`14_Backtracking`)

**Relevance:** 55% interview frequency

**Why:** Permutations, combinations, constraint satisfaction (form validation, multi-select filters).

**Key problems:**
- Permutations / Combinations
- N-Queens
- Word search
- Subsets
- Letter combinations of phone number

**Interview tips:**
- Recognize the pattern: "generate all," "explore all choices," "constraint"
- Use DFS + backtrack (undo choice)
- Common in: multi-select filters, form validation, recommendation engines

**Time investment:** 10-12% of total DSA study

---

### 7. Dynamic Programming (`15_Dynamic_Programming`)

**Relevance:** 52% interview frequency

**Why:** Optimization, caching, memoization (React re-renders, performance optimization).

**Key problems:**
- Fibonacci (classic)
- Climbing stairs
- House robber
- Coin change
- Longest increasing subsequence

**Interview tips:**
- Look for: overlapping subproblems, optimal substructure
- Master top-down (memoization) and bottom-up (tabulation)
- Common in: caching strategies, render optimization

**Time investment:** 10-12% of total DSA study

---

### 8. Prefix Sum (`01_Prefix_Sum`)

**Relevance:** 48% interview frequency

**Why:** Range queries, cumulative calculations (dashboards, analytics, budget tracking).

**Key problems:**
- Subarray sum equals K
- Contiguous array
- Range sum queries
- Maximum subarray

**Interview tips:**
- Ask: "Can I reuse a previous computation?"
- Hashmap + prefix sum for O(n) solutions
- Common in: analytics dashboards, cumulative metrics

**Time investment:** 8-10% of total DSA study

---

## 🟢 Moderate Priority Patterns (20-30% of Interviews)

Know these if you have time; they appear less frequently but are still valuable.

### 9. Monotonic Stack (`06_Monotonic_Stack`)

**Relevance:** 28% interview frequency

**Key problems:**
- Next greater element
- Daily temperatures
- Largest rectangle in histogram
- Stock span

**When asked:** Usually alongside other patterns; rarely standalone

---

### 10. Matrix Traversal (`13_Matrix_Traversal`)

**Relevance:** 25% interview frequency

**Key problems:**
- Spiral traversal
- Rotate matrix
- Search in 2D matrix
- Island problems (variant of DFS)

**When asked:** 2D grid problems, image processing, game grids

---

### 11. Fast & Slow Pointer (`04_Fast_and_Slow_Pointer`)

**Relevance:** 22% interview frequency

**Key problems:**
- Cycle detection
- Find middle of linked list
- Happy number

**When asked:** Mostly for linked list problems (less common in modern frontend)

---

## ⚪ Lower Priority Patterns (<15% of Interviews)

- **Linked List In-Place Reversal** (`05_Linked_List_In-Place_Reversal`) — 15%
- **Top K Elements** (`07_Top_k_Elements`) — 12%
- **Quick Select** (`08_Quick_Select`) — 10%
- **Overlapping Intervals** (`09_Overlapping_Intervals`) — 8%

---

## 📊 Interview Preparation Strategy

### Phase 1: Foundation (Weeks 1-2)
Focus on the 🔴 **Must-Have** patterns.

**Allocation:**
- Two Pointer: 30% (6 problems)
- Sliding Window: 35% (7 problems)
- DFS/BFS: 35% (7 problems)

**Goal:** Solve 20 easy-to-medium problems; develop pattern recognition.

---

### Phase 2: Intermediate (Weeks 3-4)
Master the 🟡 **Highly Likely** patterns.

**Allocation:**
- Binary Search: 25% (5 problems)
- Backtracking: 25% (5 problems)
- DP: 30% (6 problems)
- Prefix Sum: 20% (4 problems)

**Goal:** Solve 20 medium problems; combine patterns in same problem.

---

### Phase 3: Advanced (Weeks 5-6)
Polish weak areas and practice 🟢 **Moderate** patterns.

**Allocation:**
- Monotonic Stack: 20%
- Matrix Traversal: 30%
- Mixed patterns: 50%

**Goal:** Solve 15-20 medium-to-hard problems; be comfortable with variations.

---

### Phase 4: Mock Interviews (Weeks 7-8)
Practice under time pressure.

**Strategy:**
- Solve 2-3 problems per session (60-90 mins each)
- Mix patterns: not all Two Pointer, but various
- Focus on communication and complexity analysis

---

## 🎯 Top 50 Problems by Frequency

### Tier 1: Do These First (Top 15)
1. LeetCode 3 — Longest Substring Without Repeating (Sliding Window)
2. LeetCode 2 — Add Two Numbers (Two Pointer / LinkedList)
3. LeetCode 1 — Two Sum (Hashing / Two Pointer)
4. LeetCode 704 — Binary Search (Binary Search)
5. LeetCode 94 — Binary Tree Inorder Traversal (DFS)
6. LeetCode 102 — Binary Tree Level Order (BFS)
7. LeetCode 46 — Permutations (Backtracking)
8. LeetCode 70 — Climbing Stairs (DP)
9. LeetCode 560 — Subarray Sum Equals K (Prefix Sum)
10. LeetCode 253 — Meeting Rooms II (Intervals / Sorting)
11. LeetCode 200 — Number of Islands (DFS/BFS)
12. LeetCode 236 — Lowest Common Ancestor (DFS / Tree)
13. LeetCode 100 — Same Tree (DFS / Tree)
14. LeetCode 11 — Container With Most Water (Two Pointer)
15. LeetCode 76 — Minimum Window Substring (Sliding Window)

### Tier 2: Do After (Next 20)
16. LeetCode 33 — Search in Rotated Sorted Array (Binary Search)
17. LeetCode 39 — Combination Sum (Backtracking)
18. LeetCode 114 — Flatten Binary Tree to Linked List (DFS)
19. LeetCode 206 — Reverse Linked List (Two Pointer)
20. LeetCode 234 — Palindrome Linked List (Two Pointer)
21. LeetCode 141 — Linked List Cycle (Fast & Slow)
22. LeetCode 155 — Min Stack (Stack)
23. LeetCode 5 — Longest Palindromic Substring (DP / Sliding Window)
24. LeetCode 105 — Construct Binary Tree from Inorder & Preorder (DFS / Recursion)
25. LeetCode 98 — Validate Binary Search Tree (DFS)
26. LeetCode 17 — Letter Combinations of Phone Number (Backtracking)
27. LeetCode 322 — Coin Change (DP)
28. LeetCode 62 — Unique Paths (DP)
29. LeetCode 215 — Kth Largest Element (Heap / QuickSelect)
30. LeetCode 572 — Subtree of Another Tree (DFS)
31. LeetCode 230 — Kth Smallest in BST (DFS / InOrder)
32. LeetCode 297 — Serialize & Deserialize Binary Tree (DFS / BFS)
33. LeetCode 146 — LRU Cache (Hashmap / LinkedList)
34. LeetCode 227 — Basic Calculator II (Stack / Parsing)
35. LeetCode 199 — Binary Tree Right Side View (BFS / DFS)

### Tier 3: Polish (Next 15)
36-50: Mix of medium-hard problems from each pattern

---

## 💡 Key Interview Tips

### Before Coding
1. **Clarify the problem** — Ask edge cases (empty array, single element, duplicates)
2. **Think aloud** — Explain your approach before writing code
3. **Analyze complexity** — Time and space before you code

### While Coding
1. **Use clear variable names** — Not `a`, `b`; use `left`, `right`, `count`
2. **Optimize immediately** — Brute force first, then optimize
3. **Test mentally** — Trace through with an example

### Common Optimizations
- **O(n²) → O(n):** Two pointers / Hashing
- **O(n) to get one answer → O(log n):** Binary search
- **Repeated calculations → Memoization:** DP / Prefix sum

---

## 📚 Study Resources

- **LeetCode:** Primary resource (free/premium both OK)
- **NeetCode:** Video explanations (especially backtracking, graphs)
- **Blind 75:** Famous curated list
- **InterviewBit:** Interactive problems with hints

---

## 🚀 Success Checklist

Before your interview:
- [ ] Solved 20+ Two Pointer problems
- [ ] Solved 25+ Sliding Window problems
- [ ] Solved 20+ DFS/BFS problems
- [ ] Solved 15+ Binary Search problems
- [ ] Solved 15+ Backtracking problems
- [ ] Solved 10+ DP problems
- [ ] Can write solutions in <30 mins per problem
- [ ] Can explain time/space complexity clearly
- [ ] Practiced 5+ mock interviews

---

## Quick Pattern Matching Flowchart

```
Problem asks to find/count something in array/string?
├─ "Longest/shortest substring/subarray" → Sliding Window
├─ "Two numbers sum to target" → Two Pointer / Hashing
└─ Other array manipulation → Two Pointer or Hashing

Problem has tree/graph structure?
├─ "Traverse all nodes" → DFS (recursive) or BFS (queue)
├─ "Shortest path" → BFS
└─ "All paths/combinations" → Backtracking (DFS variant)

Problem has sorted array/binary nature?
├─ "Search for target" → Binary Search
└─ "Find position" → Binary Search

Problem about combinations/permutations?
└─ Backtracking

Problem about optimization/counting subarrays?
├─ DP if overlapping subproblems
└─ Prefix Sum if range queries
```

---

**Last Updated:** February 5, 2026
**Difficulty:** Based on product-based company interview patterns

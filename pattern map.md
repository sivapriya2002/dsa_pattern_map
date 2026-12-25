DSA Pattern Roadmap

## 1. Arrays + Hashing

### Pattern A: HashMap lookup / complement
- 1. Two Sum
- 167. Two Sum II (also two pointers)
- 49. Group Anagrams
- 347. Top K Frequent Elements
- 128. Longest Consecutive Sequence

### Pattern B: Frequency counting
- 217. Contains Duplicate
- 242. Valid Anagram
- 383. Ransom Note
- 169. Majority Element
- 451. Sort Characters By Frequency

### Pattern C: Index tracking
- 1. Two Sum
- 219. Contains Duplicate II
- 525. Contiguous Array
- 560. Subarray Sum Equals K

### Pattern D: Prefix sum
- 303. Range Sum Query - Immutable
- 724. Find Pivot Index
- 560. Subarray Sum Equals K
- 974. Subarray Sums Divisible by K
- 525. Contiguous Array

### Pattern E: Difference array - later
- 1109. Corporate Flight Bookings
- 1094. Car Pooling

## 2. Two Pointers

### Pattern A: Opposite direction
- 125. Valid Palindrome
- 167. Two Sum II
- 11. Container With Most Water
- 15. 3Sum
- 18. 4Sum
- 42. Trapping Rain Water

### Pattern B: Same direction / in-place
- 26. Remove Duplicates from Sorted Array
- 27. Remove Element
- 283. Move Zeroes
- 88. Merge Sorted Array
- 905. Sort Array By Parity

### Pattern C: Partition
- 75. Sort Colors - Dutch National Flag (new alg)
- 86. Partition List
- 905. Sort Array By Parity

### Pattern D: Fast/slow pointer
- 141. Linked List Cycle
- 142. Linked List Cycle II
- 202. Happy Number
- 287. Find the Duplicate Number - later
- 876. Middle of the Linked List

*Fast/slow pointer is an important standalone pattern, not merely a variant of two pointers.*

## 3. Sliding Window

### Fixed-size window
- 643. Maximum Average Subarray I
- 1456. Maximum Number of Vowels in a Substring of Given Length
- 2461. Maximum Sum of Distinct Subarrays With Length K

### Variable-size window
- 3. Longest Substring Without Repeating Characters
- 209. Minimum Size Subarray Sum
- 1004. Max Consecutive Ones III
- 424. Longest Repeating Character Replacement
- 904. Fruit Into Baskets

### Frequency-map window
- 438. Find All Anagrams in a String
- 567. Permutation in String
- 76. Minimum Window Substring

### Advanced - later
- 239. Sliding Window Maximum
- 1438. Longest Continuous Subarray With Absolute Diff ≤ Limit

## 4. Strings

### Basic manipulation
- 14. Longest Common Prefix
- 28. Find the Index of the First Occurrence in a String
- 58. Length of Last Word
- 151. Reverse Words in a String

### Palindrome
- 125. Valid Palindrome
- 5. Longest Palindromic Substring
- 647. Palindromic Substrings

### String construction
- 6. Zigzag Conversion
- 443. String Compression
- 394. Decode String

### Advanced string matching - later
**Learn conceptually:**
- KMP
- Trie
- Rolling Hash
- Z algorithm

*You don't need to solve dozens of KMP/Rolling Hash problems initially.*

## 5. Stack

### Basic stack
- 20. Valid Parentheses
- 155. Min Stack
- 225. Implement Stack using Queues

### Expression parsing
- 150. Evaluate Reverse Polish Notation
- 227. Basic Calculator II
- 224. Basic Calculator
- 394. Decode String - later

### Monotonic stack
*Treat as a separate pattern.*
- 496. Next Greater Element I
- 503. Next Greater Element II - later
- 739. Daily Temperatures
- 901. Online Stock Span
- 84. Largest Rectangle in Histogram
- 85. Maximal Rectangle
- 42. Trapping Rain Water

## 6. Queue / Deque

### BFS queue
- 102. Binary Tree Level Order Traversal
- 994. Rotting Oranges
- 200. Number of Islands

### Monotonic deque - later
- 239. Sliding Window Maximum
- 1438. Longest Continuous Subarray With Absolute Diff ≤ Limit

### Design
- 232. Implement Queue using Stacks
- 622. Design Circular Queue - later

## 7. Linked List

### Basics
- 206. Reverse Linked List
- 21. Merge Two Sorted Lists
- 83. Remove Duplicates from Sorted List
- 203. Remove Linked List Elements

### Fast/slow pointer
- 141. Linked List Cycle
- 142. Linked List Cycle II
- 876. Middle of the Linked List
- 234. Palindrome Linked List

### Reversal patterns
- 92. Reverse Linked List II
- 24. Swap Nodes in Pairs
- 25. Reverse Nodes in k-Group

### Merge
- 21. Merge Two Sorted Lists
- 23. Merge k Sorted Lists
- 148. Sort List

### Design
- 146. LRU Cache - later
- 707. Design Linked List

## 8. Binary Search

### Standard binary search
- 704. Binary Search
- 35. Search Insert Position
- 34. Find First and Last Position of Element

### Rotated array
- 33. Search in Rotated Sorted Array
- 81. Search in Rotated Sorted Array II
- 153. Find Minimum in Rotated Sorted Array
- 154. Find Minimum in Rotated Sorted Array II

### Binary search on answer - later
*Very important pattern.*
- 875. Koko Eating Bananas
- 1011. Capacity To Ship Packages Within D Days
- 410. Split Array Largest Sum
- 1482. Minimum Number of Days to Make m Bouquets
- 1552. Magnetic Force Between Two Balls

### Advanced - later
- 4. Median of Two Sorted Arrays

## 9. Sorting

**Know:**
- Merge Sort
- Quick Sort
- Heap Sort
- Counting Sort
- Bucket Sort
- Dutch National Flag

**Problems:**
- 75. Sort Colors
- 56. Merge Intervals
- 347. Top K Frequent Elements
- 215. Kth Largest Element in an Array
- 912. Sort an Array
- 973. K Closest Points to Origin 
## 10. Intervals

### Merge intervals
- 56. Merge Intervals
- 57. Insert Interval
- 986. Interval List Intersections

### Scheduling
- 252. Meeting Rooms
- 253. Meeting Rooms II
- 435. Non-overlapping Intervals

### Advanced
- 452. Minimum Number of Arrows to Burst Balloons
- 1288. Remove Covered Intervals

*Merge intervals is consistently treated as its own interview pattern.*

## 11. Heap / Priority Queue

### Top K
- 215. Kth Largest Element
- 347. Top K Frequent Elements
- 973. K Closest Points to Origin
- 692. Top K Frequent Words

### Two heaps
- 295. Find Median from Data Stream
- 480. Sliding Window Median

### K-way merge
- 23. Merge k Sorted Lists
- 378. Kth Smallest Element in a Sorted Matrix
- 373. Find K Pairs with Smallest Sums

### Scheduling
- 253. Meeting Rooms II
- 621. Task Scheduler
- 1834. Single-Threaded CPU - later

## 12. Trees — DFS

### Traversals
- 144. Binary Tree Preorder Traversal
- 94. Binary Tree Inorder Traversal
- 145. Binary Tree Postorder Traversal

### Basic DFS
- 104. Maximum Depth of Binary Tree
- 100. Same Tree
- 226. Invert Binary Tree
- 543. Diameter of Binary Tree
- 110. Balanced Binary Tree

### Path problems
- 112. Path Sum
- 113. Path Sum II
- 437. Path Sum III
- 124. Binary Tree Maximum Path Sum

### Ancestor
- 236. Lowest Common Ancestor
- 235. Lowest Common Ancestor of a BST

## 13. Trees — BFS

- 102. Binary Tree Level Order Traversal
- 103. Binary Tree Zigzag Level Order Traversal
- 199. Binary Tree Right Side View
- 515. Find Largest Value in Each Tree Row
- 116. Populating Next Right Pointers
- 117. Populating Next Right Pointers II

**Mental trigger:** Tree + level, tree + min/max level, tree + closest node, tree + right/left view → BFS

## 14. BST

- 700. Search in a Binary Search Tree
- 701. Insert into a Binary Search Tree
- 450. Delete Node in a BST
- 98. Validate Binary Search Tree
- 230. Kth Smallest Element in a BST
- 235. Lowest Common Ancestor of a BST
- 173. Binary Search Tree Iterator

## 15. Trie - later

*Important enough to have its own section.*

- 208. Implement Trie
- 211. Design Add and Search Words Data Structure
- 212. Word Search II
- 648. Replace Words
- 720. Longest Word in Dictionary
- 139. Word Break

## 16. Backtracking

### Subsets
- 78. Subsets
- 90. Subsets II

### Permutations
- 46. Permutations
- 47. Permutations II

### Combinations
- 77. Combinations
- 39. Combination Sum - later
- 40. Combination Sum II - later

### Grid / constraint
- 79. Word Search
- 51. N-Queens - later
- 37. Sudoku Solver - later

### Partition
- 131. Palindrome Partitioning
## 17. Graph — DFS/BFS

### Connected components
- 200. Number of Islands
- 695. Max Area of Island
- 547. Number of Provinces
- 323. Number of Connected Components

### Grid BFS
- 994. Rotting Oranges
- 542. 01 Matrix
- 733. Flood Fill

### Cycle detection
- 207. Course Schedule
- 261. Graph Valid Tree
- 684. Redundant Connection

### Clone graph
- 133. Clone Graph

## 18. Multi-source BFS

*Deserves its own pattern.*

- 994. Rotting Oranges
- 542. 01 Matrix
- 286. Walls and Gates
- 1162. As Far from Land as Possible
- 934. Shortest Bridge

**Mental trigger:** Multiple starting points → BFS them simultaneously

## 19. Topological Sort

### Kahn / BFS
- 207. Course Schedule
- 210. Course Schedule II
- 802. Find Eventual Safe States

### Dependency ordering
- 310. Minimum Height Trees
- 269. Alien Dictionary (Premium)

**Mental trigger:** dependency, prerequisite, ordering, course scheduling, build order → Topological sort

## 20. Union-Find / DSU

*Don't skip this.*

- 547. Number of Provinces
- 684. Redundant Connection
- 721. Accounts Merge
- 1319. Number of Operations to Make Network Connected
- 1579. Remove Max Number of Edges to Keep Graph Fully Traversable

**Know:**
- find()
- union()
- path compression
- union by rank/size

## 21. Shortest Path

### BFS — unweighted
- 1091. Shortest Path in Binary Matrix
- 127. Word Ladder
- 752. Open the Lock

### Dijkstra
- 743. Network Delay Time
- 787. Cheapest Flights Within K Stops
- 1631. Path With Minimum Effort
- 1514. Path with Maximum Probability

### Bellman-Ford
*Understand it; fewer problems are required for typical interviews.*

## 22. Minimum Spanning Tree

### Kruskal
- 1584. Min Cost to Connect All Points
- 1135. Connecting Cities With Minimum Cost (Premium)

### Prim
- 1584. Min Cost to Connect All Points

**You mainly need to understand:**
- MST
- Kruskal + DSU
- Prim + Heap

## 23. Greedy

### Basic greedy
- 121. Best Time to Buy and Sell Stock
- 122. Best Time to Buy and Sell Stock II
- 55. Jump Game
- 45. Jump Game II

### Interval greedy
- 435. Non-overlapping Intervals
- 452. Minimum Number of Arrows

### Scheduling
- 621. Task Scheduler
- 134. Gas Station

### Advanced
- 406. Queue Reconstruction by Height
- 763. Partition Labels

## 24. Kadane / Maximum Subarray

*Treat this as a recognizable pattern.*

- 53. Maximum Subarray
- 152. Maximum Product Subarray
- 918. Maximum Sum Circular Subarray

**Understand:**
- current best ending here
- global best

## 25. Bit Manipulation

### XOR
- 136. Single Number
- 137. Single Number II
- 260. Single Number III
- 268. Missing Number
- 287. Find the Duplicate Number

### Bit counting
- 191. Number of 1 Bits
- 338. Counting Bits
- 190. Reverse Bits

### Bit tricks
- 371. Sum of Two Integers
- 201. Bitwise AND of Numbers Range
- 231. Power of Two

## 26. Recursion

*Don't treat recursion as a separate giant problem category. Learn it as a foundation for trees, graphs, backtracking and DP.*

**Practice:**
- 509. Fibonacci Number
- 206. Reverse Linked List
- 104. Maximum Depth of Binary Tree
- 78. Subsets
- 46. Permutations
- 70. Climbing Stairs
## 27. Dynamic Programming — 1D

### Basic state DP
- 70. Climbing Stairs
- 746. Min Cost Climbing Stairs
- 198. House Robber
- 213. House Robber II

### Knapsack-style
- 322. Coin Change
- 518. Coin Change II
- 416. Partition Equal Subset Sum
- 494. Target Sum

### Sequence DP
- 300. Longest Increasing Subsequence
- 139. Word Break

## 28. Dynamic Programming — 2D

### Grid
- 62. Unique Paths
- 63. Unique Paths II
- 64. Minimum Path Sum

### String DP
- 1143. Longest Common Subsequence
- 72. Edit Distance
- 97. Interleaving String

### Knapsack
- 474. Ones and Zeroes

## 29. DP — Subsequences

*Important pattern.*

- 300. Longest Increasing Subsequence
- 1143. Longest Common Subsequence
- 516. Longest Palindromic Subsequence
- 392. Is Subsequence
- 115. Distinct Subsequences

## 30. DP — Partition / Interval DP

*More advanced, but worth knowing.*

- 312. Burst Balloons
- 1039. Minimum Score Triangulation of Polygon
- 1547. Minimum Cost to Cut a Stick

*Don't prioritize these before mastering normal 1D/2D DP.*

## 31. Math

### GCD / number theory
- 1979. Find Greatest Common Divisor of Array
- 1071. Greatest Common Divisor of Strings
- 204. Count Primes

### Arithmetic
- 7. Reverse Integer
- 9. Palindrome Number
- 50. Pow(x, n)
- 69. Sqrt(x)

### Modular / combinatorial thinking
- 62. Unique Paths
- 202. Happy Number
- 166. Fraction to Recurring Decimal

## 32. Matrix / Grid

*Don't leave this hidden inside Graphs.*

### Traversal
- 54. Spiral Matrix
- 59. Spiral Matrix II
- 48. Rotate Image
- 73. Set Matrix Zeroes

### Grid DFS/BFS
- 200. Number of Islands
- 695. Max Area of Island
- 994. Rotting Oranges
- 733. Flood Fill

### Search
- 74. Search a 2D Matrix
- 240. Search a 2D Matrix II

## 33. Design / Data Structure Implementation

*Useful for machine-coding/interviews too.*

- 146. LRU Cache
- 155. Min Stack
- 208. Implement Trie
- 232. Implement Queue using Stacks
- 225. Implement Stack using Queues
- 380. Insert Delete GetRandom O(1)
- 622. Design Circular Queue
- 705. Design HashSet
- 706. Design HashMap
- 981. Time Based Key-Value Store

## 34. Advanced Data Structures — Lower Priority

*Learn these after the core roadmap.*

### Fenwick Tree / BIT
- 307. Range Sum Query - Mutable
- 315. Count of Smaller Numbers After Self

### Segment Tree
- 307. Range Sum Query - Mutable
- 699. Falling Squares

### Ordered structures
- 729. My Calendar I
- 731. My Calendar II

### Advanced string
- Rolling Hash
- KMP
- Z Algorithm

*These are useful, but don't delay your interview preparation for them.*
# The Complete DSA Pattern Mastery Roadmap
### From Beginner to Interview-Ready at FAANG / Top Product Companies

> Philosophy: every problem you will ever see in an interview is a **disguised version of ~25 core patterns**. Memorizing 500 LeetCode problems is a brute-force, low-signal strategy. Internalizing ~25 patterns deeply lets you **derive** the solution to a problem you've never seen, in real time, under pressure. That is what this document trains.

For every pattern you will find: **Overview → Recognition → Expert Thinking Framework → General Template (reasoning, not code) → Complexity → Common Mistakes → Variations → Practice Roadmap (Easy/Medium/Hard)**.

At the very end is a **dependency graph** telling you the correct learning order.

---

## How to use this document

1. Don't read this once. Read each pattern, then immediately solve the Easy → Medium → Hard problems listed for it **without looking at solutions** for at least 25 minutes each.
2. After solving, go back and re-derive the recurrence/invariant from scratch, out loud, as if explaining to an interviewer.
3. Revisit a pattern after 1 week and 1 month (spaced repetition) — this is what converts "I solved it once" into "I can derive it on demand."

---

# PART 1 — FOUNDATIONS

## 1. Arrays & Hashing

**Overview.** Arrays give O(1) indexed access but O(n) search/insert/delete in the middle. Hash maps/sets trade that O(n) search for **O(1) average lookup** by sacrificing order and using extra space. This pattern exists because an enormous fraction of problems reduce to "have I seen this before?" or "what is the count/frequency/position of X?" — and a hash structure answers that instantly instead of via a nested loop.

**When useful:** counting, deduplication, complement-lookup (two-sum style), frequency analysis, grouping, detecting duplicates/cycles indirectly, turning O(n²) brute force into O(n).

**Recognition.**
- Keywords: "count occurrences," "find duplicate," "anagram," "group by," "have you seen," "complement," "frequency," "first unique," "contains pair that sums to."
- Constraint hint: n up to 10^5–10^6 and an O(n²) brute force is suggested first but is clearly too slow → hashing converts it to O(n).
- If a brute force is "for each element, scan the rest of the array," ask: "can I remember what I've already scanned in O(1)?" — if yes, hashing applies.

**Thinking framework.**
- Identify what you need to "remember" about elements you've already processed: existence? count? last index? all indices? a transformed key (sorted string for anagrams, normalized value)?
- Decide between `HashSet` (existence only), `HashMap<value,count>` (frequency), `HashMap<value,index>` (position), or `HashMap<key,List<elements>>` (grouping).
- One-pass vs two-pass: can you build the map while scanning once (online), or do you need the full picture first (two passes — e.g., majority element needs full counts before deciding)?

**General template (reasoning).**
1. Ask "what's the brute force?" — usually nested loops, O(n²).
2. Identify the *inner loop's* job — usually "check if some related value exists / count something."
3. Replace that inner loop with a hash map/set lookup built incrementally as you do a single outer pass.
4. Decide what the key is (raw value? sorted version? frequency tuple?) and what the value stored is.
5. Handle edge cases: empty input, all duplicates, negative numbers (for sum patterns).

**Complexity.** Time: O(n) typical (each element processed O(1) amortized via hashing). Space: O(n) for the hash structure. Space is the price paid to buy time.

**Common mistakes.**
- Forgetting hash collisions can degrade worst case to O(n) per op (rarely matters in interviews, but mention it).
- Using array index as key when values can be negative/huge without normalizing.
- Mutating a map while iterating over it.
- For "group anagrams," using a sort-based key when a 26-count tuple key is faster (O(n) vs O(n log n) per word).

**Variations:** two-sum / two-sum-all-pairs, group anagrams, top-k frequent (ties to heaps), longest consecutive sequence (hashing + smart skip), subarray sum equals k (prefix sum + hashmap), majority element (Boyer-Moore alternative).

**Practice roadmap.**
- Easy: Two Sum; Contains Duplicate; Valid Anagram.
- Medium: Group Anagrams; Top K Frequent Elements; Product of Array Except Self; Longest Consecutive Sequence; Subarray Sum Equals K.
- Hard: First Missing Positive (array-as-hashmap trick); Substring with Concatenation of All Words.

---

## 2. Two Pointers

**Overview.** Two pointers exploit **monotonic structure** (usually sortedness) to avoid the O(n²) pair-checking inner loop. Instead of fixing one index and scanning all others, you move two indices toward each other (or in the same direction) using the ordering to *eliminate* large chunks of the search space each step.

**When useful:** sorted arrays, pair/triplet sum problems, partitioning, in-place array modification, merging two sorted structures, palindrome checks.

**Recognition.**
- Keywords: "sorted array," "pair that sums to," "triplet," "palindrome," "remove duplicates in-place," "merge two sorted," "container with most water."
- If brute force is O(n²) checking all pairs, and the array is sorted (or can be sorted without losing needed info), suspect two pointers.
- If there's a monotonic relationship: moving one pointer right always increases some quantity, moving the other left always decreases it → classic opposite-direction two pointers.

**Thinking framework.**
- **Opposite-direction (converging):** left=0, right=n-1. At each step, compare `current result` to `target`. The key insight: if `arr[left]+arr[right] > target`, then *no left value paired with this right* can work better (since the array is sorted, decreasing right is the only way to decrease the sum) — so move right left. Symmetric logic for the other side. This is a **monotonic elimination argument**: every step provably discards a row or column of the conceptual n×n grid of pairs.
- **Same-direction (fast/slow):** one pointer reads, one pointer writes/tracks a "valid window boundary." Used for in-place filtering/deduplication and cycle detection (Floyd's).
- Always articulate: "why is it safe to never reconsider the pointer I just moved past?" — that's the correctness proof you must be able to say out loud in an interview.

**General template (reasoning).**
1. Confirm/establish sort order (sort if order doesn't matter to the answer, e.g., 3Sum; don't sort if order matters, e.g., container with most water—there array order IS the data).
2. Initialize two pointers at the boundaries (or one at start for fast/slow).
3. Loop while `left < right`: compute the current "result" from both pointers, compare to target/condition, move the pointer that *must* move to improve correctness, document the elimination reasoning.
4. Handle duplicates explicitly if the problem says "no duplicate triplets" (skip-equal-values loops).

**Complexity.** Time: O(n) or O(n log n) if sorting is required first. Space: O(1) extra (excluding output).

**Common mistakes.**
- Forgetting to skip duplicate values in k-sum problems → duplicate triplets in output.
- Using two pointers on an unsorted array when order matters to the answer (e.g., trying it on "max subarray" — wrong pattern).
- Off-by-one on `left < right` vs `left <= right`.
- Not handling the "fixed pointer + two pointers" combo correctly in 3Sum/4Sum (outer loop + inner two-pointer).

**Variations:** 2Sum (sorted), 3Sum, 3Sum Closest, 4Sum, container with most water, trapping rain water (can also be DP/stack), sort colors (Dutch flag — three pointers), remove duplicates from sorted array, valid palindrome, merge sorted arrays in place (from the back!).

**Practice roadmap.**
- Easy: Valid Palindrome; Two Sum II (sorted); Merge Sorted Array.
- Medium: 3Sum; Container With Most Water; Sort Colors; Remove Duplicates from Sorted Array II.
- Hard: Trapping Rain Water; 4Sum II variants.

---

## 3. Sliding Window

**Overview.** A specialization of two pointers for **contiguous subarrays/substrings** where you maintain a "window" `[left, right]` and a running aggregate (sum, count, frequency map) that you update incrementally rather than recomputing from scratch — turning an O(n²) or O(n³) brute force into O(n).

**When useful:** any "contiguous subarray/substring satisfying some condition" problem — max/min length, count of windows, longest/shortest with constraint.

**Recognition.**
- Keywords: "contiguous subarray," "substring," "at most K," "exactly K," "longest/shortest substring with...," "maximum sum subarray of size k," "no repeating characters."
- The condition must be **monotonic-ish**: as the window grows, the "badness" (violating the constraint) only grows; as it shrinks, it only improves. If growing the window can make a violated condition spontaneously fix itself without shrinking, sliding window doesn't directly apply (check prefix-sum/hashmap instead).

**Thinking framework.**
- **Variable-size window (most common):** expand `right` every iteration (always). After expanding, check if the window is *invalid*. If invalid, shrink from `left` in a `while` loop until valid again. Update the answer *at the right moment* — usually right after the window becomes valid, which differs per problem (longest valid window vs counting all valid windows vs shortest valid window).
- **Fixed-size window:** window size k is given. Slide by adding `arr[right]`, removing `arr[right-k]`, no inner while loop needed.
- Key invariant to state explicitly: "the window `[left,right]` is always the *largest/smallest possible* window ending at `right` satisfying the condition" — this is what guarantees you don't miss answers by only moving forward.
- "Exactly K" is usually solved as `atMost(K) - atMost(K-1)` — a major expert trick: convert "exactly" into a difference of two "at most" sliding windows, because "exactly" isn't monotonic but "at most" is.

**General template (reasoning).**
1. Define what makes a window "valid" and what aggregate state you need to check validity in O(1) (sum, char-count map, distinct-count).
2. `left = 0`; for `right` in range(n): add `arr[right]` to state.
3. While window invalid: remove `arr[left]` from state; `left += 1`.
4. Update answer using current window (length `right-left+1`, or count `right-left+1` for counting problems).

**Complexity.** Time: O(n) — each element is added once and removed at most once, so `left` and `right` each traverse the array at most once → amortized O(n), not O(n²) despite the nested-looking while loop. Space: O(k) or O(charset size) for the state map.

**Common mistakes.**
- Writing `if` instead of `while` when shrinking (window may need to shrink by more than 1).
- Updating the answer at the wrong point (before shrinking instead of after, or vice versa) — must match exactly what's being asked (max length vs min length vs count).
- Forgetting that "amortized O(n)" requires `left` to be monotonically non-decreasing — never reset `left` to 0.
- Misapplying sliding window to non-monotonic conditions (e.g., "subarray with sum exactly equal to target" with negative numbers present — use prefix sum + hashmap instead, NOT sliding window, since window validity isn't monotonic with negatives).

**Variations:** longest substring without repeating characters, minimum window substring, longest substring with at most K distinct characters, max sum subarray of size k, fruit into baskets, permutation in string (fixed window + frequency match), exactly K distinct (atMost trick), sliding window maximum (needs monotonic deque — separate pattern below).

**Practice roadmap.**
- Easy: Maximum Average Subarray I; Best Time to Buy/Sell Stock (can be seen as 1-pointer).
- Medium: Longest Substring Without Repeating Characters; Longest Repeating Character Replacement; Permutation in String; Fruit Into Baskets.
- Hard: Minimum Window Substring; Sliding Window Maximum (combine with monotonic deque); Subarrays with K Different Integers.

---

## 4. Prefix Sum

**Overview.** Precompute cumulative sums so that **any range-sum query becomes O(1)** instead of O(n). This exists because range queries are extremely common, and recomputing a sum over `[i,j]` from scratch every time is wasteful when ranges overlap across queries.

**When useful:** repeated range-sum queries, subarray sum problems, 2D submatrix sums, problems involving "difference between two running totals."

**Recognition.**
- Keywords: "range sum query," "subarray sum equals K," "number of subarrays with sum...," "submatrix sum," "running total."
- If you find yourself wanting to ask "what's the sum of elements between index i and j" more than once, prefix sum is the tool.

**Thinking framework.**
- Build `prefix[i] = arr[0] + arr[1] + ... + arr[i-1]` (prefix[0] = 0 sentinel). Then `sum(i,j) = prefix[j+1] - prefix[i]`.
- **The big unlock:** "subarray sum equals K" becomes "for the current prefix sum `P`, how many earlier prefix sums equal `P - K`?" — turning an O(n²) double loop into one O(n) pass with a hashmap counting prefix-sum frequencies. This is the single most reused trick in the prefix-sum + hashing combo pattern.
- For 2D, build a 2D prefix sum table where `prefix[i][j]` = sum of the rectangle from (0,0) to (i,j), using inclusion-exclusion: `prefix[i][j] = arr[i][j] + prefix[i-1][j] + prefix[i][j-1] - prefix[i-1][j-1]`.

**General template (reasoning).**
1. Decide if you need a materialized prefix array (multiple queries) or just a running variable (single pass, hashmap-based).
2. Build prefix array with a 0-sentinel at the front to avoid index-out-of-bounds for ranges starting at 0.
3. Answer each range query in O(1) via subtraction.
4. For "count subarrays with property," combine running prefix sum with a hashmap of `{prefixSum: countSeenSoFar}`.

**Complexity.** Time: O(n) to build, O(1) per query (O(n) total for n queries vs O(n·q) brute force). Space: O(n) for the prefix array (O(1) if only single-pass running sum + hashmap, hashmap itself O(n)).

**Common mistakes.**
- Off-by-one: forgetting the 0-sentinel, causing wrong results for ranges starting at index 0.
- For "count subarrays summing to K," initializing the hashmap without `{0:1}` (misses subarrays starting at index 0).
- Confusing "number of subarrays" (needs counts in hashmap) with "does a subarray exist" (needs a set).
- In 2D prefix sums, getting the inclusion-exclusion signs wrong.

**Variations:** range sum query (immutable), subarray sum equals K, subarray sums divisible by K, continuous subarray sum (mod trick), 2D range sum query, count of range sum (harder — needs merge sort or BIT), product of array except self (prefix product variant).

**Practice roadmap.**
- Easy: Range Sum Query - Immutable; Running Sum of 1d Array.
- Medium: Subarray Sum Equals K; Subarray Sums Divisible by K; Continuous Subarray Sum; Range Sum Query 2D - Immutable.
- Hard: Count of Range Sum; Maximum Size Subarray Sum Equals k.

---

## 5. Prefix XOR

**Overview.** Same idea as prefix sum but exploiting XOR's special algebraic properties: `x ^ x = 0` and `x ^ 0 = x`. This means `xor(i,j) = prefixXor[j+1] ^ prefixXor[i]` (XOR is its own inverse — no separate "subtraction" operator needed). It exists because many problems involve "find a range/pair with a target XOR" where direct brute force pairing is O(n²).

**When useful:** subarray XOR queries, "find pair with given XOR," single-number-style problems, problems combined with Trie for "maximum XOR pair."

**Recognition.**
- Keywords: "XOR of subarray," "maximum XOR," "XOR equals K," any problem with bitwise XOR and "subarray"/"pair."

**Thinking framework.**
- Identical structural logic to prefix sum's "subarray sum = K" trick: maintain running `prefixXor`, and ask "have I seen `prefixXor ^ K` before?" using a hashmap, because `prefixXor[j] ^ prefixXor[i] = K  ⟺  prefixXor[i] = prefixXor[j] ^ K`.
- For **maximum XOR pair/subarray**, prefix XOR values get inserted into a **Trie of bits** (most significant bit first), and for each new prefix XOR you greedily walk the trie choosing the opposite bit at each level to maximize the XOR — this is the bridge to the Trie pattern (see Trie section).

**General template (reasoning).**
1. Maintain `prefixXor = 0`, hashmap `{0: 1}` (sentinel exactly like prefix sum).
2. For each element, `prefixXor ^= arr[i]`.
3. If counting subarrays with XOR = K: check `prefixXor ^ K` in map, add its count to answer, then add current `prefixXor` to map.
4. If maximizing XOR: insert `prefixXor` into a bit-Trie, and query the Trie greedily for the best partner.

**Complexity.** Time: O(n) for counting variant; O(n · bits) ≈ O(32n) for Trie-based max-XOR variant. Space: O(n) for hashmap/Trie.

**Common mistakes.**
- Forgetting XOR's self-inverse property and trying to use subtraction logic.
- Forgetting the `{0:1}` sentinel (misses subarrays starting at index 0, same as prefix sum bug).
- For max-XOR-pair, building the Trie with too few bits (must cover the max possible value's bit-width, typically 32).

**Variations:** subarray XOR equals K, maximum XOR of two numbers in an array, maximum XOR with an element from array (Trie + offline sorting), single number II/III (XOR + bit counting, more bit-manipulation than prefix-XOR).

**Practice roadmap.**
- Easy: Single Number.
- Medium: Subarray XOR Equals K (XOR Queries variant); Find the Longest Substring Containing Vowels in Even Counts (prefix-XOR-as-bitmask trick).
- Hard: Maximum XOR of Two Numbers in an Array; Maximum XOR With an Element From Array.

---

## 6. Binary Search

**Overview.** Binary search exploits a **monotonic predicate** over a sorted (or conceptually sorted/answer-space-monotonic) domain to find a boundary in O(log n) instead of O(n). The deepest insight experts have: binary search isn't about "sorted arrays" — it's about **searching over any space where a yes/no predicate is monotonic** (false...false true...true). This generalizes it to "binary search on the answer."

**When useful:** find element/position in sorted array, find boundary (first/last occurrence), search in rotated sorted array, **binary search on the answer** (minimize/maximize a value subject to a feasibility check), search in 2D sorted matrices.

**Recognition.**
- Keywords: "sorted array," "find minimum/maximum such that," "smallest/largest value satisfying," "find peak," "find first/last position," "rotated sorted array," "capacity to ship in D days," "split array largest sum," "Koko eating bananas."
- If brute force is "try every possible answer from low to high and check feasibility," and feasibility is monotonic (once true, stays true as the candidate increases, or vice versa) → binary search on the answer.

**Thinking framework.**
- Step 1: Identify the **search space** — is it array indices, or is it a range of *possible answers* (e.g., possible "minimum capacity" from `max(arr)` to `sum(arr)`)?
- Step 2: Define the **predicate** `canAchieve(mid)` — must be provably monotonic. State out loud: "if `mid` works, does `mid+1` (or `mid-1`) also work?" If you can't prove monotonicity, binary search is the wrong tool.
- Step 3: Decide which half to discard based on the predicate — this is the actual "search," shrinking the space by half every iteration.
- Step 4: Carefully choose `lo`, `hi` boundaries (inclusive/exclusive) and the loop invariant — the single biggest source of bugs in this pattern is inconsistent boundary semantics.

**General template (reasoning).**
1. Set `lo`, `hi` to the smallest/largest plausible answers (or array bounds).
2. While `lo < hi` (or `lo <= hi`, pick one convention and be consistent): compute `mid = lo + (hi-lo)//2` (avoids overflow).
3. Evaluate predicate at `mid`.
4. If predicate true → this could be the answer, but maybe a better one exists on one side → narrow `hi = mid` (or `lo = mid+1`, depending on whether you want first-true or last-true).
5. If predicate false → discard that half entirely.
6. After loop, `lo` (or `hi`) holds the boundary answer — but always double check with the actual problem statement (off-by-one).

**Complexity.** Time: O(log n) for array search, O((n or n log n) · log(range)) for binary-search-on-answer (since each predicate check often costs O(n)). Space: O(1) iterative, O(log n) if recursive (call stack).

**Common mistakes.**
- Infinite loops from `mid = lo` when it should be `mid = lo+1` (or vice versa) depending on which half includes `mid`.
- Integer overflow from `(lo+hi)/2` in languages with fixed-width ints (use `lo + (hi-lo)/2`).
- Applying binary search to an array that isn't actually monotonic in the relevant property (e.g., naive binary search on an unsorted/unrotated-incorrectly array).
- Not proving the predicate is monotonic before committing to the approach — leads to silently wrong answers that pass some test cases.
- Confusing "find any occurrence" with "find first/last occurrence" templates.

**Variations:** classic search, search insert position, first/last position of element, search in rotated sorted array (I & II with duplicates), find minimum in rotated sorted array, find peak element, median of two sorted arrays (binary search on partition!), binary search on answer (Koko eating bananas, ship packages in D days, split array largest sum, minimize max distance to gas station), search a 2D matrix.

**Practice roadmap.**
- Easy: Binary Search; Search Insert Position; First Bad Version.
- Medium: Search in Rotated Sorted Array; Find Minimum in Rotated Sorted Array; Find Peak Element; Koko Eating Bananas; Search a 2D Matrix.
- Hard: Median of Two Sorted Arrays; Split Array Largest Sum; Capacity To Ship Packages Within D Days.

---

## 7. Linked Lists

**Overview.** Linked lists trade O(1) indexed access (which arrays have) for O(1) insertion/deletion *given a pointer to the node*, and they exist to teach/test **pointer manipulation discipline** — many interview problems are really about safely rewiring `next` pointers without losing references or creating cycles/leaks.

**When useful:** problems explicitly given as linked lists; also a vehicle for the "fast/slow pointer" and "reversal" sub-patterns that recur constantly.

**Recognition.**
- Keywords: "linked list," "reverse," "merge two lists," "detect cycle," "middle of the list," "remove Nth node from end," "Kth node."

**Thinking framework.**
- **Dummy head trick:** Whenever the head of the list might change (deletion at head, building a new list), use a `dummy -> head` sentinel node so you never special-case "is this the first node?"
- **Fast/slow pointers (Floyd's):** slow moves 1 step, fast moves 2 steps. Used for: finding the middle (fast reaches end when slow is at middle), detecting a cycle (they will meet inside a cycle, proof via modular arithmetic on cycle length), and finding the cycle's start (after meeting, reset one pointer to head, move both 1 step at a time — they meet at the cycle start; this is provable via the math of the distance from head to cycle start equaling the distance from the meeting point to the cycle start, modulo cycle length).
- **Reversal:** maintain three pointers `prev, curr, next`; iteratively flip `curr.next = prev` then advance all three. Always draw this on paper/whiteboard with 4 boxes before coding — visualize before touching pointers.
- **Two-pass vs one-pass for "Nth from end":** two-pass is trivial (count then walk); one-pass uses two pointers offset by N.

**General template (reasoning).**
1. Decide if a dummy node simplifies edge cases (almost always yes when head might be removed/changed).
2. For traversal/modification, always keep references to `prev`, `curr`, and sometimes `next` *before* you mutate any pointer (classic bug: mutate `curr.next` before saving it, losing the rest of the list).
3. For fast/slow problems, carefully define loop termination (`fast` and `fast.next` both non-null) to avoid null pointer errors.
4. After any pointer surgery, verify by mentally tracing 2–3 nodes.

**Complexity.** Time: O(n) for virtually all linked-list traversal/reversal/merge problems. Space: O(1) for iterative pointer manipulation, O(n) if recursive (call stack) or if extra structures (hashmap for cycle detection alternative) are used.

**Common mistakes.**
- Losing the rest of the list by overwriting `next` before saving it.
- Forgetting to handle empty list / single-node list edge cases.
- Off-by-one in "remove Nth from end" two-pointer offset.
- Creating an accidental cycle when merging/reversing and forgetting to set the final `next` to `null`.
- Using O(n) extra space (hashmap of visited nodes) for cycle detection when O(1) Floyd's is expected/preferred.

**Variations:** reverse linked list (iterative & recursive), reverse in groups of K, detect & find start of cycle, merge two/K sorted lists (ties to heaps for K-way), remove Nth from end, palindrome linked list (find middle + reverse half + compare), add two numbers (digit-by-digit with carry), copy list with random pointer (hashmap or interleaving trick), flatten a multilevel list.

**Practice roadmap.**
- Easy: Reverse Linked List; Merge Two Sorted Lists; Linked List Cycle.
- Medium: Add Two Numbers; Remove Nth Node From End of List; Reorder List; Copy List with Random Pointer; Linked List Cycle II.
- Hard: Merge K Sorted Lists; Reverse Nodes in k-Group.

---

## 8. Stack

**Overview.** A stack (LIFO) exists because many problems have a **nested / "most recent unmatched thing"** structure: parentheses matching, function call chains, undo operations, expression evaluation. Whenever the "thing you need next" is always the most recently seen unresolved item, a stack is the natural model.

**When useful:** matching/balancing, expression parsing/evaluation, "undo" semantics, simulating recursion iteratively (DFS), nested structure validation.

**Recognition.**
- Keywords: "valid parentheses," "balanced," "evaluate expression," "decode string," "simplify path," "nested," "asteroid collision," "remove adjacent duplicates."
- If the problem has a notion of "the most recent unclosed/unmatched X," it's a stack.

**Thinking framework.**
- Ask: "when I see a new element, does it resolve/cancel something I saw earlier (the most recent unresolved one)?" If yes → push when unresolved, pop when resolved/cancelled.
- For expression evaluation, think in terms of: operand stack + operator stack (or a single stack with running computation), respecting precedence by only collapsing the stack when a lower-precedence operator appears.
- For "decode string" / nested structure building, think of the stack as holding **"contexts to return to"** — push current state before descending into a nested context, pop to restore it after.

**General template (reasoning).**
1. Initialize an empty stack.
2. Iterate input; for each element decide: does it open a new unresolved context (push) or does it attempt to close/resolve the most recent one (check stack top, pop if it matches, else it's invalid)?
3. At the end, an empty stack usually means "fully resolved/valid"; a non-empty stack means leftover unmatched items.

**Complexity.** Time: O(n) — each element pushed/popped at most once. Space: O(n) worst case (e.g., all opening brackets).

**Common mistakes.**
- Not checking if the stack is empty before popping (causes errors on invalid/malformed input like extra closing brackets).
- Forgetting to check the stack is empty at the very end (e.g., `"((("` has no closing — naive checks might miss this).
- Mixing up which stack holds operators vs operands in expression evaluation.

**Variations:** valid parentheses, min stack (see Design section), evaluate RPN, decode string, simplify path (Unix path), asteroid collision, remove all adjacent duplicates, basic calculator (I/II/III — increasing complexity with parentheses + operators).

**Practice roadmap.**
- Easy: Valid Parentheses; Baseball Game.
- Medium: Evaluate Reverse Polish Notation; Decode String; Asteroid Collision; Simplify Path.
- Hard: Basic Calculator; Basic Calculator II/III; Remove Duplicate Letters.

---

## 9. Monotonic Stack

**Overview.** A specialization of stack that maintains elements in **strictly increasing or decreasing order**, used to answer "next greater/smaller element" style queries in O(n) total instead of O(n²). It exists because for each element, you want to know about the nearest element to its left/right satisfying a comparison — and a monotonic stack lets you discard elements that can *never* be the answer for anything in the future.

**When useful:** next greater/smaller element, daily temperatures, largest rectangle in histogram, stock span, trapping rain water (alternative to two pointers), removing elements to form smallest/largest sequence.

**Recognition.**
- Keywords: "next greater element," "next smaller," "daily temperatures," "largest rectangle," "stock span," "remove k digits to form smallest number," "trapping rain water."
- If brute force is "for each element, scan forward/backward to find the next bigger/smaller" (O(n²)), monotonic stack reduces it to O(n).

**Thinking framework.**
- Walk left to right. Maintain a stack that is monotonic (say, decreasing) by **value**, storing **indices**.
- When the current element is bigger than the stack's top, that means the current element is the "next greater element" for everything still on the stack that's smaller — pop them all, resolving their answer, *then* push the current index.
- The critical insight for amortized O(n): each element is pushed once and popped at most once — total work across the whole loop is O(n) even though it looks like a nested loop.
- For histogram/rectangle problems, the monotonic stack tracks "bars whose rectangle hasn't been closed yet" — popping a bar means "this bar's rectangle can't extend further right," so compute its area using the new top as the left boundary.

**General template (reasoning).**
1. Decide direction of traversal (left→right or right→left) based on whether you need "next" or "previous" greater/smaller.
2. Decide monotonic direction (increasing or decreasing) based on whether you want greater or smaller elements.
3. For each new element: while stack not empty and current violates monotonicity with the top → pop and resolve the popped element's answer using current element.
4. Push current element (or its index) onto the stack.
5. Whatever remains on the stack at the end has "no answer" (e.g., no next greater element — often answered as -1 or boundary value).

**Complexity.** Time: O(n) amortized (each element pushed/popped once). Space: O(n) for the stack.

**Common mistakes.**
- Storing values instead of indices when the index is needed for distance/width calculations (e.g., histogram area).
- Getting the monotonic direction backwards (increasing vs decreasing) for the specific "next greater" vs "next smaller" requirement.
- For histogram problems, forgetting to push a sentinel (height 0) at the end to flush remaining bars from the stack.
- Off-by-one in width calculation `right - left - 1` for histogram rectangles.

**Variations:** next greater element I/II (circular array — traverse array twice), daily temperatures, largest rectangle in histogram, maximal rectangle (2D extension using histogram per row), trapping rain water, remove K digits, online stock span, sum of subarray minimums.

**Practice roadmap.**
- Easy: Next Greater Element I.
- Medium: Daily Temperatures; Next Greater Element II; Online Stock Span; Remove K Digits.
- Hard: Largest Rectangle in Histogram; Maximal Rectangle; Trapping Rain Water; Sum of Subarray Minimums.

---

## 10. Queue & Monotonic Queue

**Overview.** A queue (FIFO) models "process things in the order they arrived" — essential for BFS (level-order processing) and for any "first come first served" simulation. A **monotonic queue** (usually implemented via a deque) is the queue analog of monotonic stack: it maintains a window's max/min in O(1) amortized by discarding elements that can never again be the maximum/minimum.

**When useful (Queue):** BFS traversal, level-order processing, task scheduling simulations.
**When useful (Monotonic Queue):** sliding window maximum/minimum, problems needing "max/min over the last K elements" updated as the window slides.

**Recognition.**
- Queue: keywords "level order," "shortest path unweighted," "process in order."
- Monotonic Deque: keywords "sliding window maximum/minimum," "maximum of all subarrays of size K," "shortest subarray with sum at least K" (deque of prefix sums).

**Thinking framework (monotonic deque).**
- Maintain a deque of **indices** such that the corresponding values are monotonically decreasing (for max) from front to back.
- When adding a new index: pop from the **back** while the back's value is ≤ the new value (those can never be the max again, since the new element is both bigger and will outlast them in the window) — this is the same elimination argument as monotonic stack, just at both ends.
- When the front index falls outside the current window (`front index <= right - k`), pop from the **front**.
- The front of the deque is always the current window's maximum.

**General template (reasoning).**
1. Initialize an empty deque (will store indices).
2. For each index `i`: while deque not empty and `arr[deque.back()] <= arr[i]`: pop back. Push `i`.
3. If `deque.front() <= i - k`: pop front (out of window).
4. Once `i >= k-1`, `arr[deque.front()]` is the max for the current window — record it.

**Complexity.** Time: O(n) amortized (each index pushed/popped at most once across both ends). Space: O(k) for the deque.

**Common mistakes.**
- Storing values instead of indices (can't check window-boundary expiration without indices).
- Using `<` instead of `<=` when popping the back (affects handling of duplicate values — usually you want `<=` so equal-or-smaller older elements are discarded, keeping the deque small and correct for ties).
- Forgetting to pop expired front elements before reading the max.

**Variations:** sliding window maximum, sliding window minimum, shortest subarray with sum at least K (deque over prefix sums + popping both for monotonicity and for window validity), constrained subsequence sum (DP + monotonic deque combo — advanced).

**Practice roadmap.**
- Easy: (mostly appears embedded in medium/hard problems; treat "Number of Recent Calls" as a basic queue warm-up).
- Medium: Sliding Window Maximum (start here even though tagged hard on some platforms — it's the canonical example).
- Hard: Shortest Subarray with Sum at Least K; Constrained Subsequence Sum; Jump Game VI.

---

# PART 2 — TREES, HEAPS, INTERVALS

## 11. Trees (General / Binary Trees)

**Overview.** Trees model **hierarchical, recursive** structure — every subtree is itself a smaller version of the same problem. This is why trees are the canonical teaching ground for recursion: almost every tree problem has the form "compute something for this node using results computed the same way for its children."

**When useful:** any hierarchical data, recursive divide-and-conquer over structure, representing recursive computations (expression trees, file systems, org charts).

**Recognition.**
- Keywords: "binary tree," "root," "subtree," "depth," "height," "path sum," "diameter," "lowest common ancestor," "serialize/deserialize," "level order."

**Thinking framework.**
- **Define what a node "returns" to its parent.** This is the single most important design decision. E.g., for height: a node returns `1 + max(left height, right height)`. For diameter: a node returns its height, but *along the way* updates a global/passed answer using `leftHeight + rightHeight`. This split — "what do I return" vs "what do I do as a side effect" — is the core mental model for tree recursion.
- **Top-down (preorder) vs bottom-up (postorder) thinking:** top-down passes information *down* to children (e.g., "path sum so far," "depth so far," constraints from ancestors); bottom-up *collects* information from children and combines it at the current node (e.g., height, count of nodes, balanced-check). Many problems need both simultaneously.
- **DFS (recursive) vs BFS (level order):** DFS naturally expresses "path"-style and "subtree aggregate"-style problems; BFS naturally expresses "level"-style problems (max width, right-side view, zigzag, level averages).
- For BST-specific reasoning, see the dedicated BST section (the *ordering invariant* unlocks O(log n) operations).

**General template (reasoning) — DFS.**
1. Define the recursive function's **contract**: what does `dfs(node)` return, in terms of the subtree rooted at `node`?
2. Base case: what happens at `null`? (Usually 0, true, infinity/-infinity, or an empty structure — chosen so it doesn't corrupt the parent's combination logic.)
3. Recursive case: call `dfs(node.left)` and `dfs(node.right)`, then combine their results with `node.val` to produce this node's return value (and/or update a side-channel answer).
4. If passing constraints downward (e.g., remaining path sum, min/max bounds for BST validation), pass them as extra function parameters.

**General template (reasoning) — BFS.**
1. Initialize a queue with the root.
2. While queue not empty: capture `levelSize = queue.size()` *before* the inner loop (this is what separates levels).
3. Process exactly `levelSize` nodes, enqueueing their children, before moving to the next level.

**Complexity.** Time: O(n) — every node visited once (assuming O(1) work per node; some problems do extra work per node, raising this). Space: O(h) for DFS recursion stack (h = height; O(log n) balanced, O(n) skewed), O(w) for BFS queue (w = max width, up to O(n)).

**Common mistakes.**
- Confusing the "value returned for combination" with the "final answer" — many bugs come from returning the final answer instead of the subtree-local quantity needed by the parent.
- Forgetting to update a global/non-local answer when the optimal path doesn't pass through the root (e.g., diameter, max path sum can be entirely within a subtree, not through the current node).
- Off-by-one in depth/height definitions (depth of root = 0 or 1? be consistent and state your convention).
- Not handling skewed trees (worst-case O(n) recursion depth) — relevant for stack-overflow discussions in interviews.

**Variations:** max depth/height, diameter, balanced tree check, path sum (I/II/III), LCA (recursive and iterative-with-parent-pointers), serialize/deserialize, right side view, zigzag level order, construct tree from traversals, max path sum, vertical order traversal, invert tree, symmetric tree.

**Practice roadmap.**
- Easy: Maximum Depth of Binary Tree; Invert Binary Tree; Same Tree; Symmetric Tree.
- Medium: Binary Tree Level Order Traversal; Diameter of Binary Tree; Lowest Common Ancestor of a Binary Tree; Construct Binary Tree from Preorder and Inorder; Path Sum II; Binary Tree Right Side View.
- Hard: Binary Tree Maximum Path Sum; Serialize and Deserialize Binary Tree; Vertical Order Traversal.

---

## 12. Binary Search Trees (BST)

**Overview.** A BST adds the **ordering invariant** (left subtree < node < right subtree) to a binary tree, which lets you do search/insert/delete in O(h) by eliminating half the remaining tree at each step — the tree analog of binary search. Existence reason: maintain a dynamic, sorted collection with faster updates than a sorted array.

**When useful:** anything needing sorted-order operations with frequent insert/delete: range queries, kth-smallest, validate sortedness, closest value lookup, building balanced structures from sorted data.

**Recognition.**
- Keywords: "binary search tree," "validate BST," "kth smallest," "closest value," "convert sorted array to BST," "BST iterator," "successor/predecessor."

**Thinking framework.**
- **Use the invariant, don't ignore it.** A huge mistake is treating BST problems like generic binary tree problems and missing the O(log n) shortcut the ordering gives you (e.g., search/insert doesn't need to explore both subtrees — only one, based on comparison).
- **In-order traversal of a BST produces sorted order** — this is *the* most important fact about BSTs and is the key to: validate BST (in-order should be strictly increasing), kth smallest (in-order traversal, stop at kth), convert BST to sorted list, BST iterator (use an explicit stack to simulate in-order lazily).
- For "closest value"/search-like problems, think like binary search: at each node, decide to go left or right based on a comparison, never exploring both sides.
- For validate BST, the naive "check left.val < node.val < right.val" is **insufficient** — you must pass down a valid `(min, max)` range from ancestors, because a deep node must respect *all* ancestor constraints, not just its immediate parent.

**General template (reasoning).**
1. At each node, ask: "does the BST invariant tell me which single subtree could possibly contain my answer?" If yes, recurse only into that one — O(h) not O(n).
2. For range-based validity (validate BST), thread `(lowerBound, upperBound)` through the recursion, tightening it as you descend.
3. For order-statistics (kth smallest/largest), do an in-order (or reverse in-order) traversal and count as you go, or augment nodes with subtree-size for O(log n) (advanced, "order statistics tree").

**Complexity.** Time: O(h) for search/insert/delete on a single path (O(log n) balanced, O(n) worst-case skewed/unbalanced); O(n) for full traversals. Space: O(h) recursion stack.

**Common mistakes.**
- Validating BST using only immediate parent comparison instead of full ancestor range.
- Forgetting BSTs can be unbalanced (skewed), making "O(log n)" claims wrong unless the tree is balanced (or self-balancing like AVL/Red-Black, which is implementation-level, rarely hand-built in interviews).
- For delete, mishandling the two-children case (must find in-order successor/predecessor, not just splice arbitrarily).
- For "convert sorted array to BST," not picking the middle element as root (needed to keep it height-balanced).

**Variations:** validate BST, kth smallest/largest in BST, BST iterator, insert/delete in BST, lowest common ancestor in BST (simpler than general tree version, using ordering), convert sorted array/list to balanced BST, trim a BST, recover BST (two nodes swapped).

**Practice roadmap.**
- Easy: Convert Sorted Array to Binary Search Tree; Search in a Binary Search Tree.
- Medium: Validate Binary Search Tree; Kth Smallest Element in a BST; Lowest Common Ancestor of a BST; Delete Node in a BST; BST Iterator.
- Hard: Recover Binary Search Tree; Closest Binary Search Tree Value II.

---

## 13. Heaps / Priority Queues

**Overview.** A heap maintains the **min (or max) element accessible in O(1)**, with O(log n) insert/remove — a middle ground between a sorted structure (O(log n) insert but O(1) min) and an unsorted one (O(1) insert but O(n) min). It exists for any problem needing **repeated access to the current extreme value** while the set of candidates keeps changing.

**When useful:** top-K problems, merging K sorted things, scheduling/greedy-with-priority, median maintenance, Dijkstra/Prim's (graph algorithms), any "always process the smallest/largest remaining item next."

**Recognition.**
- Keywords: "top K," "kth largest/smallest," "merge K sorted lists," "median of a stream," "task scheduler," "meeting rooms," "closest points," "minimum cost to connect."
- If brute force involves repeatedly sorting or scanning for the current min/max after each update, a heap turns each such operation from O(n) or O(n log n) into O(log n).

**Thinking framework.**
- Decide **min-heap vs max-heap** based on what you need fast access to. For "top K largest," counter-intuitively use a **min-heap of size K** (keep the K largest seen so far; the smallest of these K, at the heap's root, is the one to evict when a bigger one arrives) — this is a classic "inverted" trick that trips people up.
- For **median of a stream**: maintain a max-heap for the lower half and a min-heap for the upper half, balanced in size — the two heap-tops give you the median in O(1), with O(log n) insert. This "two-heap" trick generalizes to any "maintain a percentile/balance point of a stream" problem.
- For **K-way merge**: push the first element of each of the K lists/arrays into a heap with `(value, sourceIndex, elementIndex)`. Pop the min, push the next element from that same source. This generalizes merge of 2 sorted lists to K.
- Heaps are also the implementation engine for greedy algorithms that need "always pick the cheapest/most urgent next option" (Dijkstra, Prim's, Huffman coding, task scheduling).

**General template (reasoning).**
1. Identify what "best/next" means → decide min-heap or max-heap (or two heaps for median-style).
2. Decide what tuple goes into the heap (often `(priorityValue, identifyingInfo)`).
3. Push initial candidates.
4. Loop: pop the top (it's *guaranteed* optimal among current candidates — that's the heap invariant), process it, possibly push new candidates unlocked by processing it (classic in K-way merge and Dijkstra).
5. For fixed-size-K heaps, after each push, if size > K, pop to maintain exactly K elements.

**Complexity.** Time: O(log n) per insert/extract, so O(n log k) for top-K-style streaming problems, O(n log n) general heap usage. Space: O(n) or O(k) for the heap.

**Common mistakes.**
- Using a max-heap when a min-heap (of size K) is what's actually needed for "top K," leading to O(n log n) instead of optimal O(n log k).
- Forgetting many languages' built-in heaps are min-heaps by default — negate values or use a custom comparator for max-heap behavior.
- Not balancing the two heaps correctly in median-of-stream (size difference must never exceed 1).
- Pushing all elements upfront when a "size-K heap with eviction" approach would be more efficient.

**Variations:** Kth largest element (in array / in stream), top K frequent elements, merge K sorted lists, find median from data stream, task scheduler, meeting rooms II (min-heap of end times), K closest points to origin, ugly number II (heap or DP), reorganize string (max-heap by frequency).

**Practice roadmap.**
- Easy: Kth Largest Element in a Stream; Last Stone Weight.
- Medium: Kth Largest Element in an Array; Top K Frequent Elements; K Closest Points to Origin; Task Scheduler; Meeting Rooms II.
- Hard: Merge K Sorted Lists; Find Median from Data Stream; IPO; Reorganize String / Rearrange String K Distance Apart.

---

## 14. Intervals

**Overview.** Interval problems exist because real-world scheduling/range data (meetings, bookings, ranges of values) is naturally represented as `[start, end]` pairs, and a recurring set of operations (merge overlaps, detect conflicts, insert into sorted set, find minimum resources needed) all reduce to the **same core trick: sort by start (or end) and sweep**.

**When useful:** meeting room scheduling, merging/inserting ranges, calendar conflict detection, minimum resource allocation, line sweep problems.

**Recognition.**
- Keywords: "intervals," "meetings," "merge overlapping," "insert interval," "non-overlapping," "minimum rooms/platforms," "free time."

**Thinking framework.**
- **Sort first — almost always by start time** (sometimes by end time, depending on the greedy goal — see Greedy section for "max non-overlapping intervals," which sorts by *end* time).
- After sorting by start, a single linear sweep suffices: maintain a "current merged interval" and extend/close it as you go — two intervals `[s1,e1]`, `[s2,e2]` (with `s1<=s2` after sorting) overlap iff `s2 <= e1`.
- For "minimum meeting rooms," think of it as a **line sweep / event counting** problem: create `+1` events at each start and `-1` events at each end, sort all events by time, sweep and track the running count's maximum — this is the generalization beyond simple merging, and connects to the heap approach (min-heap of end times, pop when a room frees up).
- For "insert interval," recognize three zones: intervals entirely before the new one (copy as-is), intervals overlapping the new one (merge into it), intervals entirely after (copy as-is) — a single linear pass.

**General template (reasoning).**
1. Sort intervals by start time (default choice).
2. Initialize result with the first interval.
3. For each subsequent interval, compare its start to the last result interval's end: overlap → merge (extend end to the max); no overlap → push as new separate interval.
4. For "minimum rooms" style, use the event-counting sweep or a min-heap of active end-times instead.

**Complexity.** Time: O(n log n) dominated by the sort; O(n) for the sweep itself. Space: O(n) for the output / event list, O(1)–O(n) for the heap depending on variant.

**Common mistakes.**
- Sorting by end time when start-time sorting was needed (or vice versa) — depends on the specific problem's greedy goal.
- Using `<` vs `<=` incorrectly for "overlap" when intervals are allowed to touch at endpoints (e.g., `[1,2]` and `[2,3]` — overlapping or not, depends on problem statement).
- For "insert interval," forgetting to handle the case where the new interval doesn't overlap with *any* existing interval.
- Conflating "merge overlapping intervals" logic with "count minimum rooms" logic — they look similar but need different sweep techniques.

**Variations:** merge intervals, insert interval, non-overlapping intervals (min removals — greedy, see Greedy section), meeting rooms I/II, minimum number of arrows to burst balloons, employee free time, my calendar I/II/III (online insertion with conflict checks — ties to ordered structures/segment trees for the hardest variant).

**Practice roadmap.**
- Easy: Meeting Rooms (existence check).
- Medium: Merge Intervals; Insert Interval; Non-overlapping Intervals; Meeting Rooms II; Minimum Number of Arrows to Burst Balloons.
- Hard: Employee Free Time; My Calendar III.

---

# PART 3 — GREEDY, BACKTRACKING, GRAPHS

## 15. Greedy

**Overview.** Greedy algorithms make the **locally optimal choice at each step**, hoping (and, crucially, *proving*) it leads to a globally optimal solution. Greedy exists for problems with special structure — typically "matroid-like" or "exchange argument" structure — where you can prove that any optimal solution can be transformed into the greedy solution without making it worse. Greedy is not a "try it and see" pattern in interviews — you must articulate *why* the greedy choice is safe.

**When useful:** scheduling/interval problems, problems with a clear "do the cheapest/earliest/most-promising thing first" structure that can be proven correct, problems where DP would work but is overkill because of extra structure.

**Recognition.**
- Keywords: "minimum number of," "maximum number of," "as many as possible," "earliest," "schedule," "jump game," "gas station," "assign cookies."
- Strong hint: if sorting the input by some key and then making a single pass with a simple local rule seems to work on examples, suspect greedy — but **always try to construct a counter-example** before trusting it; if you can't, look for an exchange-argument proof.

**Thinking framework.**
- **Greedy choice property:** at each step, there's a choice that is provably part of *some* optimal solution — articulate it as "if the optimal solution didn't make this choice, we could modify it to make this choice without making it worse" (an exchange argument).
- **Optimal substructure:** after making the greedy choice, the remaining problem is a smaller instance of the same problem.
- Common greedy strategies to recognize: sort by one attribute and process in order (interval scheduling sorts by end time to maximize count of non-overlapping intervals — proof: the interval ending earliest leaves the most room for future intervals); maintain a running "budget" or "reach" and greedily extend it (jump game — track farthest reachable index); use a heap to always grab the cheapest/most urgent next item (Huffman coding, task scheduling, connecting ropes).
- **When greedy fails:** if the locally best choice can lock you out of a better global solution (no exchange argument holds), you need DP instead — greedy and DP are often presented on overlapping problem types (e.g., coin change: greedy works for canonical coin systems like US currency, but fails for arbitrary denominations — must use DP). Always sanity check with a tricky denomination set like `{1, 3, 4}` for target `6`.

**General template (reasoning).**
1. Identify the metric to optimize and a candidate "greedy rule" (sort key + local decision).
2. Try to prove the exchange argument: "swapping any optimal solution's choice for the greedy choice doesn't make it worse."
3. If you can't prove it confidently, stress-test mentally with a small adversarial example.
4. Implement as sort + single linear pass (most common shape) or sort + heap (when the "next best" changes dynamically).

**Complexity.** Time: usually O(n log n) (dominated by sort) plus O(n) pass, or O(n log n) if a heap is used throughout. Space: O(1) to O(n) depending on whether extra structures are needed.

**Common mistakes.**
- Applying greedy without proof — passing the visible test cases but failing hidden edge cases (the classic greedy trap).
- Sorting by the wrong key (e.g., by start instead of end time, or by ratio instead of absolute value in problems like fractional knapsack).
- Forgetting greedy requires *re-deriving* per problem — there's no single universal "greedy template" the way there is for sliding window; the recognition skill IS the exchange-argument intuition.
- Confusing problems that *look* greedy but are actually 0/1 knapsack (no greedy exchange argument exists) — e.g., 0/1 knapsack genuinely needs DP, while fractional knapsack is greedy.

**Variations:** activity selection / non-overlapping intervals, jump game I/II, gas station, candy distribution, task scheduler, partition labels, gas station, minimum platforms, Huffman encoding, fractional knapsack, assign cookies, queue reconstruction by height (sort + insert trick).

**Practice roadmap.**
- Easy: Assign Cookies; Lemonade Change.
- Medium: Jump Game; Jump Game II; Gas Station; Partition Labels; Non-overlapping Intervals; Task Scheduler.
- Hard: Candy; Queue Reconstruction by Height; Minimum Number of Refueling Stops.

---

## 16. Backtracking

**Overview.** Backtracking systematically explores a **decision tree of choices**, building a solution incrementally and abandoning ("backtracking" from) a partial solution as soon as it's determined to be invalid or suboptimal — avoiding the full brute-force exploration of all possibilities by **pruning early**. It exists for problems that require enumerating all (or counting/finding one) valid configurations from a combinatorial space (permutations, combinations, subsets, constraint-satisfaction).

**When useful:** generate all permutations/combinations/subsets, constraint satisfaction (N-Queens, Sudoku), word search/path-finding with constraints, partitioning problems.

**Recognition.**
- Keywords: "all possible," "all combinations," "all permutations," "all subsets," "generate," "valid arrangements," "N-Queens," "Sudoku solver," "word search," "partition into."
- If the answer requires enumerating a combinatorial set of configurations (not just one optimal number), backtracking is almost always the approach (possibly combined with memoization if there's overlapping substructure → DP).

**Thinking framework.**
- **Model as a decision tree:** at each node, you have a set of choices for "what to do next" (which element to include/exclude, which character to place, which number to try in this cell). Each path root-to-leaf is one full candidate solution.
- **State:** what does a "partial solution" look like (e.g., current permutation built so far, current subset, current board state)?
- **Choice:** what are the available next moves from this state (remaining unused elements, untried digits, valid next cells)?
- **Constraint/Pruning:** can I detect *early* that this partial state can never lead to a valid solution, and skip exploring further (this is what separates backtracking from naive brute force — pruning is the entire point)?
- **Base case:** when is a partial solution "complete" (length reached, board filled, all positions assigned)?
- The recursion always follows: **choose → explore → un-choose** (the "un-choose" / undo step is the literal "backtrack," restoring state for the next sibling branch to try).

**General template (reasoning).**
1. Define `backtrack(state)`.
2. If `state` is a complete/terminal solution: record it (add a copy to results) and return.
3. For each candidate choice from this state:
   a. If choice violates a constraint, skip it (pruning).
   b. **Choose**: apply the choice to state (mutate in place is common for efficiency).
   c. **Explore**: recursively call `backtrack(newState)`.
   d. **Un-choose**: revert the mutation (undo) so the next sibling choice starts from a clean state.
4. Use in-place mutation + undo (rather than copying state at every level) to keep this efficient — copying is a very common, costly mistake.

**Complexity.** Time: typically exponential — O(2^n) for subsets, O(n!) for permutations, O(k^n) for combinations with k choices per step — but **pruning reduces the practical constant factor enormously**, even though worst-case complexity is unchanged; you must still state the theoretical worst case in an interview. Space: O(n) for recursion depth + O(n) for the current partial solution (plus O(result size) for storing all answers).

**Common mistakes.**
- Forgetting to "un-choose" (undo the mutation), causing state to leak across sibling branches.
- Appending a *reference* to the current partial-solution list instead of a copy, so all stored results end up pointing to the same (eventually empty/mutated) list.
- Not pruning early enough — checking constraints only at the leaf instead of as soon as a partial state becomes invalid (massively hurts performance on problems like N-Queens/Sudoku).
- Generating duplicate results when input has duplicates (need to sort first and skip over equal siblings at the same recursion level).
- Confusing "subsets" (don't need a `start` index restriction across branches the same way) vs "combinations/permutations" (need to track used elements or a start index to avoid repeats/reorderings).

**Variations:** subsets (with/without duplicates), permutations (with/without duplicates), combination sum (I/II/III — with/without reuse, with duplicates), N-Queens, Sudoku solver, word search, palindrome partitioning, generate parentheses, letter combinations of a phone number, restore IP addresses.

**Practice roadmap.**
- Easy: (most backtracking starts at Medium; use Subsets as the gentle entry point).
- Medium: Subsets; Permutations; Combination Sum; Letter Combinations of a Phone Number; Generate Parentheses; Palindrome Partitioning; Word Search.
- Hard: N-Queens; Sudoku Solver; Word Search II (combine with Trie for pruning).

---

## 17. Graphs — Overview & Modeling

**Overview.** Graphs generalize trees to arbitrary connections (cycles allowed, multiple paths, no single root). The hardest part of graph problems is rarely the algorithm itself — it's **modeling the problem as a graph** correctly: deciding what nodes and edges represent, whether the graph is directed/undirected, weighted/unweighted, and what you're actually trying to compute (reachability, shortest path, connectivity, ordering, cycles).

**Graph modeling checklist (do this before choosing an algorithm):**
- What are the **nodes**? (Often not literally given — e.g., in "word ladder," each word is a node; in "course schedule," each course is a node.)
- What are the **edges**, and are they directed or undirected? What do they represent (dependency, adjacency, transformation)?
- Is the graph **weighted**? If so, are weights uniform (use BFS) or varied (use Dijkstra/Bellman-Ford)?
- Could there be **cycles**, and does that matter (topological sort requires a DAG; cycle presence might itself be the question)?
- Is it given as an **adjacency list/matrix**, or do you need to **build the graph** from raw input first (grids, words, pairs)?

---

### 17a. DFS (Depth-First Search)

**When useful:** connectivity/reachability, detecting cycles, counting connected components, exploring all paths, topological sort (DFS-based variant), backtracking-on-graphs, tree-like recursive exploration of a graph.

**Recognition:** "is there a path," "all paths," "connected components," "detect cycle," "flood fill," "number of islands."

**Thinking framework.** Pick a start node, recurse into unvisited neighbors, mark visited *before* or *during* recursion (never after, to avoid infinite loops in cyclic graphs). Maintain a `visited` set. For "all paths" problems, allow un-marking (backtracking) since you need to revisit nodes via different paths; for "any path / connectivity" problems, never un-mark (one visit suffices, true backtracking-style state restore is unnecessary and would blow up runtime).

**Template (reasoning).** `dfs(node)`: mark visited; for each neighbor not visited: recurse. Iterative version uses an explicit stack mimicking the call stack when recursion depth risks stack overflow.

**Complexity.** Time O(V+E) — every vertex and edge examined once. Space O(V) for visited set + O(V) recursion stack worst case.

**Common mistakes:** forgetting to mark visited before recursing (infinite loop on cycles); not resetting visited between independent component searches when counting components; using DFS for shortest-path on unweighted graphs (wrong tool — that's BFS).

---

### 17b. BFS (Breadth-First Search)

**When useful:** shortest path in an **unweighted** graph (BFS explores in increasing distance "shells," guaranteeing the first time you reach a node is via a shortest path), level-by-level processing.

**Recognition:** "shortest path," "minimum number of steps/moves," "fewest," combined with unweighted/uniform-cost edges (e.g., grid moves, word ladder single-letter swaps).

**Thinking framework.** A queue processes nodes in order of discovery; because all edges have equal "cost," the queue naturally processes nodes in non-decreasing distance order — first arrival = shortest distance, guaranteed. Mark visited **at the time of enqueueing** (not at dequeue) to avoid enqueueing the same node multiple times via different paths, which would waste work (a very common subtle bug/inefficiency).

**Template (reasoning).** Initialize queue with start node(s), distance 0; mark visited. While queue non-empty: dequeue node; for each unvisited neighbor: mark visited, set its distance = current+1, enqueue. Track distance via a parallel map/array or by processing level-by-level (capture queue size before the inner loop, like tree BFS).

**Complexity.** Time O(V+E). Space O(V) for the queue + visited set.

**Common mistakes:** marking visited at dequeue time instead of enqueue time (causes duplicate enqueues, blowing up runtime, sometimes even infinite queue growth in cyclic graphs); using BFS on weighted graphs expecting correct shortest paths (wrong — need Dijkstra).

---

### 17c. Multi-Source BFS

**When useful:** "shortest distance from *any* of a set of sources" — e.g., rotting oranges, walls and gates, distance to nearest 0 in a binary grid.

**Thinking framework.** Instead of starting BFS from one node, **enqueue all sources simultaneously at distance 0**. The BFS then naturally computes, for every node, the shortest distance to its *nearest* source, because all sources expand their "shells" in lockstep — a node is first reached at the true minimum distance to any source. This is provably equivalent to adding a virtual super-source connected to all real sources with 0-weight edges.

**Template (reasoning).** Initialize queue with **all** source nodes at distance 0, mark all visited upfront. Run standard BFS layer by layer; the layer number at which a node is first reached is its answer.

**Complexity.** Time O(V+E), same as single-source BFS — multi-source doesn't add asymptotic cost, since each node/edge is still visited once total.

**Common mistakes:** running BFS separately from each source and taking the min (correct but O(sources × (V+E)), far slower) instead of seeding all sources at once.

---

### 17d. Topological Sort

**When useful:** ordering tasks with dependencies (must do A before B), detecting cycles in directed graphs (a valid topological order exists **iff** the graph is a DAG — no cycles).

**Recognition:** "course schedule," "build order," "task dependencies," "prerequisite," "alien dictionary," "compilation order."

**Thinking framework — two methods:**
- **Kahn's algorithm (BFS-based):** compute in-degree of every node. Start with all in-degree-0 nodes in a queue (no prerequisites). Process a node, decrement in-degree of its neighbors; when a neighbor's in-degree hits 0, enqueue it. If you process all V nodes, it's a valid DAG with that topo order; if fewer than V nodes get processed, a cycle exists (remaining nodes are stuck in a cycle, never reaching in-degree 0).
- **DFS-based:** run DFS, and after fully exploring a node (post-order, all descendants done), push it onto a stack. At the end, popping the stack gives topological order. Cycle detection needs a 3-color scheme (white/unvisited, gray/in-progress, black/done) — encountering a gray node during DFS means a back-edge, i.e., a cycle.

**Template (reasoning, Kahn's).** Build adjacency list + in-degree array from edges. Queue ← all nodes with in-degree 0. While queue non-empty: pop node, append to result, for each neighbor: decrement in-degree, if 0 enqueue. If `result.length != V`: cycle exists, no valid ordering.

**Complexity.** Time O(V+E). Space O(V) for in-degree array + queue/stack.

**Common mistakes:** forgetting the cycle-detection check (assuming a topo order always exists); using plain DFS visited (2-color) instead of 3-color, missing cycle detection; building the graph in the wrong direction (edge direction must match "prerequisite → dependent," easy to invert accidentally).

---

### 17e. Union-Find (Disjoint Set Union)

**When useful:** dynamic connectivity queries ("are these two nodes in the same component?"), incrementally merging groups, detecting cycles in undirected graphs, Kruskal's MST algorithm, counting connected components with online updates.

**Recognition:** "connected components," "number of provinces," "redundant connection," "accounts merge," "smallest equivalent string," any problem with incremental "union these two things" operations.

**Thinking framework.** Maintain a `parent[]` array where each node points toward a representative ("root") of its set. **Find(x)** follows parent pointers to the root. **Union(x,y)** links the roots of x's and y's sets. Two critical optimizations make this near O(1) amortized: **path compression** (during Find, make every visited node point directly to the root, flattening future lookups) and **union by rank/size** (always attach the smaller/shallower tree under the bigger one's root, preventing degenerate long chains). Together these give the famous **inverse-Ackermann** amortized complexity, effectively O(1) for all practical purposes.

**Template (reasoning).** Initialize `parent[i] = i`, `rank[i] = 0` for all nodes. `find(x)`: if `parent[x] != x`, recursively set `parent[x] = find(parent[x])` (path compression), return `parent[x]`. `union(x,y)`: `rootX = find(x)`, `rootY = find(y)`; if equal, already connected (this fact alone often answers "does adding this edge create a cycle?"); else attach the smaller-rank root under the larger, increment rank if equal.

**Complexity.** Time: O(α(n)) per operation amortized (α = inverse Ackermann, effectively constant ≤4 for any realistic n) with both optimizations; O(log n) with only one optimization. Space: O(n).

**Common mistakes:** forgetting path compression or union by rank (degrades to O(n) per operation on adversarial input, i.e., a plain linked-list-shaped tree); using union-find for problems needing actual shortest paths/full traversal info (it only answers connectivity, not paths); off-by-one in node indexing when mapping problem entities to array indices.

---

### 17f. Dijkstra's Algorithm

**When useful:** single-source shortest path in a **weighted graph with non-negative edge weights**.

**Recognition:** "shortest path," "minimum cost," "cheapest," combined with weighted edges (different costs per edge) and a guarantee (explicit or implicit) of non-negative weights.

**Thinking framework.** Greedy + heap: maintain a min-heap of `(distance, node)`, always process the currently-closest unvisited node next (greedy choice — once a node is popped with its true shortest distance, that distance can never improve, **because all edge weights are non-negative**, so no future, longer path through an unprocessed node could ever shortcut it). For each popped node, relax its outgoing edges: if `dist[node] + weight < dist[neighbor]`, update and push the better distance. This is essentially BFS generalized to weighted edges, using a heap instead of a plain queue to always expand the "currently nearest" frontier first.

**Template (reasoning).** `dist[] = infinity`, `dist[source] = 0`. Min-heap ← `(0, source)`. While heap non-empty: pop `(d, node)`; if `d > dist[node]`, skip (stale entry); else for each `(neighbor, weight)`: if `dist[node]+weight < dist[neighbor]`: update `dist[neighbor]`, push `(newDist, neighbor)`.

**Complexity.** Time: O((V+E) log V) with a binary heap. Space: O(V+E) for graph + O(V) for distances/heap.

**Common mistakes.**
- Using Dijkstra on graphs with **negative edge weights** — the greedy "once popped, finalized" argument breaks, giving wrong answers silently (must use Bellman-Ford instead).
- Not handling stale heap entries (a node can be pushed multiple times with different distances; always check if the popped distance is still the best known before processing).
- Forgetting to mark nodes "finalized" or rely on the stale-check, leading to redundant/incorrect relaxations.

---

### 17g. Bellman-Ford

**When useful:** single-source shortest path when **negative edge weights are allowed**; also detects **negative weight cycles**.

**Recognition:** "shortest path" with possible negative weights mentioned explicitly, "detect negative cycle," "arbitrage detection," "at most K stops" shortest path variants (e.g., cheapest flights within K stops — bounded relaxation rounds map directly to Bellman-Ford's structure).

**Thinking framework.** Relax **all** edges, V-1 times. Why V-1: the longest possible *simple* shortest path in a graph with V vertices has at most V-1 edges, so after V-1 full relaxation passes, every shortest path (if no negative cycle is reachable) has been found, since each pass guarantees shortest paths using at most one more edge are correctly computed. A **V-th pass** that still finds an improvement proves a negative cycle exists (a true shortest path would need more than V-1 edges only if it can loop around a negative cycle indefinitely, decreasing without bound).

**Template (reasoning).** `dist[] = infinity`, `dist[source]=0`. Repeat V-1 times: for each edge `(u,v,w)`: if `dist[u]+w < dist[v]`: update `dist[v]`. After V-1 passes, do one more pass: if any edge can still relax, a negative cycle exists (reachable from source).

**Complexity.** Time: O(V·E) — much slower than Dijkstra, but handles negative weights. Space: O(V).

**Common mistakes:** running only V passes instead of V-1 (off-by-one, though running V is harmless, just slightly wasteful — the bug is usually running too *few*); forgetting the extra pass needed specifically to *detect* (not just compute) negative cycles; applying Dijkstra-style "mark finalized and never revisit" logic, which is invalid here.

---

### 17h. Floyd-Warshall

**When useful:** **all-pairs shortest paths** in a (relatively small, V ≤ ~400-500) weighted graph, possibly with negative edges (but no negative cycles, or used to detect them).

**Recognition:** "shortest path between every pair," "all pairs," small V, transitive closure style problems.

**Thinking framework.** Dynamic programming over an **intermediate-vertex** dimension: `dist[i][j]` = shortest path from i to j using only vertices `{1...k}` as allowed intermediates, built up by increasing k. The recurrence: `dist[i][j] = min(dist[i][j], dist[i][k] + dist[k][j])` — "is it shorter to go from i to j via k than the best known path so far?" Iterating k as the **outermost** loop is essential (this is the part people get backwards) — it represents "now allow vertex k to be used as an intermediate stop," progressively expanding the allowed intermediate set for every pair simultaneously.

**Template (reasoning).** Initialize `dist[i][j] = weight(i,j)` if edge exists, `0` if `i==j`, infinity otherwise. For `k` in `1..V`: for `i` in `1..V`: for `j` in `1..V`: `dist[i][j] = min(dist[i][j], dist[i][k]+dist[k][j])`.

**Complexity.** Time O(V³). Space O(V²).

**Common mistakes:** looping `i, j, k` order instead of `k` outermost (breaks correctness — k must be outermost since it represents the *growing set* of allowed intermediates for all pairs); using this on graphs where V is large (V³ is infeasible beyond a few hundred nodes — recognize when Dijkstra-from-every-node, O(V(V+E)logV), is actually faster).

---

### 17i. Minimum Spanning Tree (Kruskal's & Prim's)

**When useful:** connect all nodes with minimum total edge weight, no cycles — "minimum cost to connect all points/cities/computers."

**Recognition:** "minimum cost to connect all," "minimum spanning tree," "minimum cost to make all connected."

**Thinking framework — Kruskal's (edge-greedy + Union-Find):** sort all edges by weight ascending. Greedily add each edge **if it doesn't create a cycle** (checked via Union-Find: if the two endpoints are already in the same set, skip; otherwise union them and add the edge to the MST). This works because of the **cut property**: the globally cheapest edge crossing any cut must be in some MST, and processing edges in increasing weight order, while avoiding cycles, always respects this property.

**Thinking framework — Prim's (node-greedy + heap):** start from any node, maintain a min-heap of edges crossing the current "grown" tree's boundary; repeatedly add the cheapest crossing edge and expand the tree to include the new node, pushing its new boundary edges. This is structurally identical to Dijkstra, except you compare *edge weight* directly rather than *cumulative distance*.

**Complexity.** Kruskal's: O(E log E) for sorting + near O(E α(V)) for union-find ≈ O(E log E) overall. Prim's: O(E log V) with a heap.

**Common mistakes:** forgetting cycle checks in Kruskal's (just adding edges in weight order without union-find produces an invalid graph with cycles); confusing MST (undirected, minimizes total edge weight, no path-length guarantee between any two nodes) with shortest-path trees (Dijkstra minimizes from one source to all, not total weight); applying MST algorithms to directed graphs (MST is fundamentally an undirected-graph concept; directed analog is "minimum arborescence," rarely asked).

---

### 17j. Strongly Connected Components (SCC)

**When useful:** in a **directed** graph, find maximal groups of nodes where every node can reach every other node in the group — used for condensing graphs, dependency cycle detection at the group level, 2-SAT.

**Recognition:** "strongly connected," "mutually reachable," condensation/contraction of cycles in directed graphs.

**Thinking framework — Kosaraju's (two-pass DFS):** (1) Run DFS on the original graph, pushing nodes onto a stack in order of **finish time** (post-order). (2) Reverse all edges (transpose graph). (3) Pop nodes from the stack one by one; for each not-yet-visited node, run DFS on the **transposed** graph — each such DFS tree is exactly one SCC. The intuition: finishing order from the first pass identifies a valid processing order such that, on the reversed graph, DFS can't "leak" between different SCCs.
**Tarjan's algorithm** is the single-pass alternative using discovery times and a "low-link" value (the smallest discovery time reachable from a node via its DFS subtree, including at most one back-edge) — a node is an SCC root when its low-link equals its own discovery time.

**Complexity.** Both Kosaraju's and Tarjan's: O(V+E).

**Common mistakes:** forgetting to reverse the graph in Kosaraju's second pass; mixing up "low-link" with "discovery time" in Tarjan's (the low-link must track the minimum reachable discovery time through the current DFS subtree, not just the node's own discovery time); applying SCC algorithms to undirected graphs (meaningless — undirected connectivity is just plain connected components via simple DFS/BFS/Union-Find).

---

**Practice roadmap for Graphs (combined).**
- Easy: Flood Fill; Number of Islands; Find if Path Exists in Graph.
- Medium: Course Schedule (I & II — topo sort); Number of Provinces (union-find/DFS); Rotting Oranges (multi-source BFS); Network Delay Time (Dijkstra); Redundant Connection (union-find cycle detect); Min Cost to Connect All Points (MST).
- Hard: Word Ladder (BFS); Alien Dictionary (topo sort); Cheapest Flights Within K Stops (Bellman-Ford-style bounded relaxation); Swim in Rising Water (Dijkstra-variant/binary search + BFS); Critical Connections in a Network (Tarjan's bridges, SCC-adjacent).

---

# PART 4 — TRIE, BIT MANIPULATION, MATH

## 18. Trie (Prefix Tree)

**Overview.** A Trie is a tree where each path from root to a node spells out a prefix of some stored string. It exists because hash maps support O(1) exact-key lookup but are blind to prefix relationships — "give me all words starting with 'pre'" requires scanning all keys. A Trie answers prefix queries in O(L) where L = prefix length, regardless of how many words are stored. Nodes don't store full words; they store single characters, and the tree structure *is* the indexing.

**When useful:** autocomplete, spell-check, prefix matching, "does any stored word match this prefix?", dictionary word break, word search II (Trie + backtracking), maximum XOR (bit-Trie).

**Recognition.**
- Keywords: "autocomplete," "prefix," "dictionary," "word search," "starts with," "implement Trie," "maximum XOR," "replace words."
- If you find yourself storing strings in a hash set and repeatedly checking prefixes of them, a Trie is likely more efficient for the prefix-querying component.

**Thinking framework.**
- Each Trie node has up to 26 children (for lowercase English letters), stored as an array of size 26 or a hash map (hash map is more memory-efficient for sparse alphabets or non-character key domains like integers for bit-Trie).
- A node also needs a boolean `isEndOfWord` flag — don't conflate "this node exists" with "a word ends here"; many prefixes exist as nodes without being complete words.
- **Insert:** walk down existing nodes for each character; create a new node when a needed child doesn't exist; set `isEndOfWord = true` on the last character's node.
- **Search:** walk down the Trie for each character; if any needed child is missing, return false; at the end, return `isEndOfWord` of the terminal node.
- **StartsWith (prefix check):** same as search but without the `isEndOfWord` check at the end — the path existing is enough.
- **Bit-Trie for maximum XOR:** instead of characters, bits of integers are stored (MSB first). For each integer, greedily traverse the Trie choosing the *opposite* bit at each level to maximize XOR, backtracking to same-bit if the opposite child doesn't exist.

**Complexity.** Insert/Search/StartsWith: O(L) where L = word length. Space: O(total characters across all inserted words × 26) — can be large for wide alphabets, which is why hash-map-based children are preferred in some implementations. For bit-Trie: O(32) per operation.

**Common mistakes.**
- Returning true from search when the path exists but `isEndOfWord` is false (found a prefix, not the full word).
- Not initializing children nodes as `null` and checking for existence before traversal.
- Confusing "insert creates nodes" with "search only reads nodes" — never create nodes during a search.
- For word search II (grid + Trie), forgetting to prune the Trie as words are found (removing found words so the same word isn't added multiple times to results).

**Variations:** implement Trie, design Add and Search Words (with wildcards — need DFS through Trie for `.`), word search II, replace words, maximum XOR of two numbers (bit-Trie), longest word in dictionary, palindrome pairs (Trie + reversed words), stream of characters.

**Practice roadmap.**
- Easy: Implement Trie (treat this as foundational, not optional).
- Medium: Design Add and Search Words Data Structure; Replace Words; Longest Word in Dictionary.
- Hard: Word Search II; Maximum XOR of Two Numbers in an Array; Palindrome Pairs.

---

## 19. Bit Manipulation

**Overview.** Bits exist in hardware; bit operations (AND, OR, XOR, NOT, shifts) execute in a single CPU instruction. Bit manipulation exploits this by encoding combinatorial state (subsets, flags, parity) into integers and operating on all 32/64 bits simultaneously — turning O(n) operations into O(1) in many situations. This pattern exists both for performance and for expressing certain mathematical properties cleanly (XOR's self-inverse property, bitmask DP, etc.).

**When useful:** single number problems (XOR-based), counting set bits, checking power of two, subset enumeration via bitmasks (feeds into bitmask DP), bit-level state compression.

**Recognition.**
- Keywords: "single number," "missing number," "power of 2," "count bits," "subset," "XOR," "flip bits," "bitmask."
- If n is small (≤20-25), bitmask DP / subset enumeration becomes feasible; if the problem involves finding an element appearing a non-standard number of times (once among pairs, etc.), XOR properties apply.

**Thinking framework — key bit tricks to internalize:**
- `x & (x-1)` clears the lowest set bit of x. Consequence: `x & (x-1) == 0` iff x is a power of 2 (only one bit set, subtracting 1 flips all bits below it, AND produces 0). Also counts set bits by repeatedly clearing lowest set bit.
- `x & (-x)` isolates the lowest set bit of x (two's complement: -x = ~x+1).
- `x ^ x = 0` and `x ^ 0 = x` — XOR all elements: duplicate pairs cancel, the single unique element remains. Extension: XOR prefix technique for subarray XOR queries.
- To check if bit k is set: `(x >> k) & 1`.
- To set bit k: `x | (1 << k)`.
- To clear bit k: `x & ~(1 << k)`.
- To enumerate all subsets of a set represented as bitmask `mask`: start from `mask`, keep stripping lowest set bit via `subset = (subset-1) & mask`, stop when `subset == 0`. Total subsets: `2^popcount(mask)` but enumeration cost is `3^n` (sum over all masks of their subset count).
- **Counting bits across 1..n:** use DP: `dp[i] = dp[i >> 1] + (i & 1)` — the number of set bits in i equals the bits in i/2 (all bits shifted right, no info lost) plus whether i is odd (its lowest bit).

**Complexity.** O(1) per operation on a fixed-width integer; O(n) for n-element XOR reductions; O(2^n) for full subset enumeration.

**Common mistakes.**
- Operator precedence: `x & 1 == 0` is evaluated as `x & (1 == 0)` in many languages — always parenthesize: `(x & 1) == 0`.
- Arithmetic right shift (fills with sign bit) vs logical right shift (fills with 0) — matters for negative numbers; in Java `>>` is arithmetic, `>>>` is logical.
- Integer overflow when shifting: `1 << 31` overflows a 32-bit signed int — use `1L << 31` (long) when needed.
- Forgetting that XOR solves "one element appears odd-number-of-times among even-times elements" specifically — it doesn't generalize to "appears 3 times among 6-times elements" (that needs bit-counting per bit position modulo 3, the "Single Number II" trick).

**Variations:** single number I/II/III, number of 1 bits (popcount), counting bits (DP), power of two/three/four, missing number, reverse bits, bitwise AND of numbers range, sum of two integers (without + operator), subset XOR/sum problems, bitmask DP (see DP section).

**Practice roadmap.**
- Easy: Single Number; Number of 1 Bits; Counting Bits; Missing Number; Reverse Bits; Power of Two.
- Medium: Sum of Two Integers; Bitwise AND of Numbers Range; Subsets (via bitmask approach as alternative to backtracking).
- Hard: Single Number II; Single Number III; Maximum Product of Word Lengths (bitmask + bit check).

---

## 20. Math Patterns

### 20a. Boyer-Moore Voting Algorithm

**What it is:** An O(n) time, O(1) space algorithm to find a **majority element** (appears more than n/2 times) in an array, without sorting or a frequency hash map. It exists because the naive hashmap approach uses O(n) space, and the requirement "more than n/2 times" gives a special structure that enables the elegant voting metaphor.

**Key insight:** Pair up every non-majority element with a unique majority element to "cancel" them out. Even after all cancellations, the majority element still has survivors. Mechanically: maintain a `candidate` and a `count`. If `count == 0`, the current element becomes the new candidate. If the current element equals the candidate, `count++`; else `count--`. After one pass, `candidate` is guaranteed to be the majority element (but requires a second pass to *verify* if the problem doesn't guarantee one exists).

**Extend to n/3 majority (top-2 candidates):** maintain two candidates and two counts; the element appearing > n/3 times can be found with at most 2 candidates simultaneously — then verify both with a second pass. The generalization: finding elements appearing > n/k times needs at most k-1 candidates simultaneously.

**Practice:** Majority Element; Majority Element II.

---

### 20b. Fast Power (Binary Exponentiation)

**What it is:** Compute `x^n` in O(log n) instead of O(n) by exploiting: `x^n = (x^(n/2))^2` if n is even, `x^n = x · (x^(n/2))^2` if n is odd. Recursively halving the exponent means at most log₂(n) multiplications. With modular arithmetic: `(a·b) mod m = ((a mod m)·(b mod m)) mod m` — distribute mod through every multiplication to keep numbers tractable.

**Key insight:** This is the tree-recursion pattern applied to exponentiation, and it underlies: Fibonacci in O(log n) via matrix exponentiation, modular inverse computation (Fermat's little theorem: `a^(m-2) mod m` for prime m), and cryptographic algorithms. In competitive programming and interviews, it appears whenever you see "compute result modulo 10^9+7."

**Practice:** Pow(x,n); Super Pow; any DP problem requiring "compute dp[i] mod 1e9+7 where dp grows geometrically."

---

### 20c. GCD and the Euclidean Algorithm

**What it is:** `gcd(a,b) = gcd(b, a mod b)`, base case `gcd(a,0) = a`. This runs in O(log(min(a,b))) because each step reduces the larger number by at least half (in terms of the modulo remainder). LCM follows from `lcm(a,b) = a*b / gcd(a,b)`.

**When useful:** simplifying fractions, finding periodic patterns (arrays with period gcd of multiple periods), range-related problems, problems asking "minimum number of steps to make all elements equal using increments/decrements of their GCD."

**Practice:** Greatest Common Divisor of Strings; Fraction Addition and Subtraction; Find Greatest Common Divisor of Array.

---

### 20d. Modular Arithmetic

**Key rules to memorize:** `(a+b)%m = ((a%m)+(b%m))%m`. Same for multiplication. For division: `(a/b)%m ≠ (a%m)/(b%m)` — must use modular inverse: `(a/b)%m = (a · b^(m-2))%m` (when m is prime, by Fermat's little theorem). Subtraction can go negative: always add m before taking mod if the result might be negative: `(a-b+m)%m`.

**When useful:** any problem returning "answer modulo 10^9+7," combinatorics (nCr mod p), DP with large counts.

**Practice:** Count of different permutations; Unique Paths (nCr formula); DP problems with mod.

---

### 20e. Pigeonhole Principle

**What it is:** If n+1 items are placed into n bins, at least one bin has ≥2 items. This sounds trivial but unlocks elegant proofs and algorithms: if you're told "there must exist a duplicate/repeated element," the pigeonhole principle is often the formal reason *why*, and it guides the approach.

**When useful:** proving existence of duplicates without finding them, "find the duplicate number" in [1,n+1] range (pigeonhole guarantees one exists; then use Floyd's cycle detection to find it in O(1) space), longest subarray with repeating element, calendar/scheduling collision problems.

**Practice:** Find the Duplicate Number (the O(1) space Floyd's version is the elegant pigeonhole application); Pigeonhole-based proof problems.

---

# PART 5 — DYNAMIC PROGRAMMING (Deep Dive)

## 21. Dynamic Programming — Master Framework

**What DP is (and isn't).** DP is not "recursion with memoization" as a definition — that's an implementation technique. DP is the observation that a problem has **overlapping subproblems** (the same smaller computation is needed multiple times) *and* **optimal substructure** (the optimal solution to the whole problem can be built from optimal solutions to subproblems). When both hold, you can avoid recomputing subproblems by storing their results — either top-down (recursion + memo table) or bottom-up (iterative table-fill / tabulation).

**The universal DP derivation process (learn this, not specific formulas):**
1. **Find the state:** what information, when specified, completely determines the subproblem? State = a tuple of variables whose values uniquely identify a subproblem. Usually derived by asking "what choices have I made so far?" and "what's left to decide?"
2. **Define the recurrence:** what's the value of `dp[state]` in terms of smaller states? (The "transition" — the relationship between a larger problem and the subproblems it depends on.)
3. **Identify base cases:** what are the smallest possible states whose values can be filled in directly without recursion?
4. **Determine fill order:** for tabulation, in what order must you fill the table so that each cell's dependencies are already computed? (This order is a topological sort of the DAG of subproblem dependencies.)
5. **Space optimization:** once you've derived the table and transitions, ask: does computing `dp[i]` only depend on `dp[i-1]` (or some fixed-width window of prior states)? If so, you can collapse the table to O(1) or O(W) extra space by only keeping the relevant prior rows/columns. *Always do this optimization analysis even if you don't implement it — interviewers ask about it.*
6. **Answer extraction:** which cell(s) of the table contain the final answer?

**Memoization vs Tabulation — when to prefer each:**
- **Top-down / Memoization:** start from the desired answer, recurse into subproblems, cache results. Easier to derive (mirrors the natural recursive thinking), and naturally only computes *needed* subproblems (lazy). Preferred when: the state space is sparse (most states won't be reached), or the fill order is complex/non-obvious.
- **Bottom-up / Tabulation:** fill a table from smallest to largest subproblems. More cache-friendly, no recursion overhead, often faster in practice. Preferred when: the state space is dense (all states needed) and the fill order is clear (often "left to right" or "shorter subproblems first"). Also required for space optimization (hard to do rolling-array optimization with recursion).

---

### 21a. Linear DP

**Overview.** The simplest DP shape: `dp[i]` depends only on prior `dp[j]` values for `j < i`. The "state" is a single index into the array.

**State:** `dp[i]` = some property of the array/sequence ending at (or including) index `i`.
**Decision:** at each position i, consider whether/how to extend from some prior position j.
**Recurrence (general form):** `dp[i] = optimal over j < i of (dp[j] + cost(j,i))`.
**Base case:** usually `dp[0]` = 0 or 1 (empty prefix or single element).
**Fill order:** left to right (i = 0 to n-1).
**Space optimization:** if `dp[i]` only depends on `dp[i-1]`, collapse to two variables. If it depends on multiple prior values, need a 1D array.

**Key examples and how their states are derived:**
- **Climbing Stairs / Fibonacci:** `dp[i] = dp[i-1] + dp[i-2]`. State: number of ways to reach step i. Decision: take 1 or 2 steps. Transition: sum of predecessor states. Space: O(1) (only last two values needed).
- **House Robber:** `dp[i] = max(dp[i-1], dp[i-2] + nums[i])`. State: max money robbing houses 0..i. Decision at house i: rob it (add nums[i] + dp[i-2]) or skip it (dp[i-1]). Space: O(1).
- **Maximum Subarray (Kadane's):** `dp[i] = max(nums[i], dp[i-1] + nums[i])`. State: max subarray sum ending exactly at i. Decision: extend the previous subarray or start fresh at i. Answer: max over all i. Space: O(1).
- **Longest Increasing Subsequence (LIS):** `dp[i] = 1 + max(dp[j] for j<i if nums[j] < nums[i])`. State: length of LIS ending at index i. Decision: which previous element j to extend from. Fill: O(n²) naive; optimized to O(n log n) via patience sorting / binary search on an auxiliary "tails" array (a fundamentally different formulation, not vanilla DP — worth knowing both). Space: O(n) for the DP array.

**Common mistakes.** Not "freezing" what `dp[i]` means — being inconsistent (e.g., sometimes treating it as "ending at i," sometimes "up to i") across a problem's derivation. Always commit to one semantics at the start and be explicit about it.

**Practice roadmap.**
- Easy: Climbing Stairs; Fibonacci Number; Min Cost Climbing Stairs.
- Medium: House Robber; House Robber II (circular — split into two LR ranges); Longest Increasing Subsequence; Maximum Product Subarray.
- Hard: Russian Doll Envelopes (LIS in 2D — sort by one dimension, LIS on the other with strict inequality trick).

---

### 21b. Grid DP

**Overview.** 2D DP where `dp[i][j]` represents some property of the grid up to cell (i,j). Usually transitions come from `dp[i-1][j]` (top) and/or `dp[i][j-1]` (left), making the fill order straightforwardly row-by-row, left-to-right.

**State:** `dp[i][j]` = property of all paths reaching cell (i,j) (or all subrectangles up to (i,j)).
**Decision:** how did I arrive at (i,j)? From above, from the left, or both? The problem's movement rules dictate the set of predecessors.
**Recurrence (paths with min/max cost):** `dp[i][j] = grid[i][j] + min(dp[i-1][j], dp[i][j-1])`.
**Recurrence (count paths):** `dp[i][j] = dp[i-1][j] + dp[i][j-1]`.
**Base cases:** first row (can only come from the left) and first column (can only come from above) need separate initialization.
**Fill order:** row-major (for top-left to bottom-right movement). If movement is only right and down, each cell depends only on already-filled cells.
**Space optimization:** since `dp[i][j]` only depends on the previous row and the current row's left cells, you can reduce to a single 1D array of size n (columns), updating left to right, reusing it for each row.

**Obstacle handling:** if `grid[i][j] == obstacle`, set `dp[i][j] = 0` (for count) or infinity (for min-cost) and don't propagate through it.

**Key examples:**
- **Unique Paths:** `dp[i][j] = dp[i-1][j] + dp[i][j-1]`, base `dp[0][*]=1`, `dp[*][0]=1`.
- **Minimum Path Sum:** `dp[i][j] = grid[i][j] + min(dp[i-1][j], dp[i][j-1])`.
- **Maximal Square (of 1s):** `dp[i][j]` = side length of largest all-1 square with (i,j) as bottom-right corner. Recurrence: `dp[i][j] = min(dp[i-1][j], dp[i][j-1], dp[i-1][j-1]) + 1` if `grid[i][j]==1`, else 0. The min of three neighbors because the square is constrained by the smallest sub-square among the three directions from (i,j).
- **Dungeon Game:** `dp[i][j]` = minimum health needed to reach the exit starting from (i,j). Fill **bottom-right to top-left** (reverse direction — the answer is at top-left, but the base cases are at the exit). This is an example where the fill direction must be the reverse of the "natural" traversal direction.

**Common mistakes.** Incorrect base case initialization for the borders (forgetting to handle obstacles in the first row/column causing wrong propagation). For dungeon game specifically — trying to fill top-left to bottom-right will fail because you'd need to "look ahead" at an unknown future cost.

**Practice roadmap.**
- Easy: Unique Paths; Minimum Path Sum.
- Medium: Unique Paths II (with obstacles); Triangle (top-down or bottom-up on a triangle grid); Maximal Square.
- Hard: Dungeon Game; Cherry Pickup (two agents simultaneously — a significantly harder 3D DP variant).

---

### 21c. Knapsack DP

**Overview.** The classic "select a subset of items with constraints to maximize/minimize something" pattern. Two fundamental variants: **0/1 knapsack** (each item used at most once) and **unbounded knapsack** (each item can be used unlimited times). These underlie a huge family of interview problems under different names.

**State:** `dp[i][w]` = maximum value using items 1..i with total weight exactly (or at most) w.
**Decision at item i:** include it (if `w >= weight[i]`, add `value[i]`, use `dp[i-1][w-weight[i]]`) or exclude it (`dp[i-1][w]`).
**Recurrence (0/1):** `dp[i][w] = max(dp[i-1][w], dp[i-1][w-weight[i]] + value[i])`.
**Recurrence (unbounded):** `dp[i][w] = max(dp[i-1][w], dp[i][w-weight[i]] + value[i])` — note `dp[i]` not `dp[i-1]` for the "include" case, allowing item i to be used again.
**Fill order:** outer loop over items, inner loop over weights. For 0/1: inner weight loop goes **high to low** if doing space optimization (prevents using item i twice in the same row update). For unbounded: inner loop goes **low to high** (allows reusing the item).
**Space optimization:** collapse to 1D `dp[w]` array. For 0/1: inner loop right-to-left (protects against "use the same item twice" — each item can only be used by the current row, not from the same row). For unbounded: inner loop left-to-right (we *want* the same item to be used again via the already-updated left cells).

**THE single most important knapsack insight:** the direction of the inner weight loop (left-to-right vs right-to-left in the 1D optimized version) encodes whether items can be reused. Internalizing this eliminates a whole class of subtle bugs.

**Key examples:**
- **0/1 Knapsack:** exact problem. Items used once. 2D→1D with right-to-left weight loop.
- **Coin Change (minimum coins):** unbounded knapsack variant. `dp[amount] = min(dp[amount-coin]+1)` for each coin. Each coin can be used unlimited times → left-to-right inner loop.
- **Coin Change 2 (count ways):** count distinct combinations (not permutations) of coins summing to amount. Outer loop over coins (not amounts) ensures each combination is counted once. `dp[amount] += dp[amount-coin]`. Left-to-right inner loop. If you put amounts as outer loop, you get permutations (different orderings counted separately) — the nesting order is the key.
- **Partition Equal Subset Sum:** can you partition an array into two equal-sum subsets? ↔ can you find a subset summing to `totalSum/2`? This is 0/1 knapsack with capacity = `totalSum/2` and "does exactly this weight become achievable" as the boolean DP value.
- **Target Sum (assign +/-) → count subsets with given sum:** number of ways to assign + or - to array elements to reach target S. Mathematical reduction: elements assigned + form a subset with sum P, elements assigned - form subset with sum (total-P). P - (total-P) = S → P = (total+S)/2. Now it's "count subsets summing to P" → 0/1 knapsack count variant.

**Common mistakes.** Using 2D when 1D is expected (not wrong, just uses extra space); not recognizing the coin-change problem as "unbounded" leading to right-to-left inner loop (wrong — gives wrong counts, misses reuse); forgetting to check `totalSum` is even/divisible before computing the subset sum target in partition problems; conflating "count combinations" (coins outer loop) with "count permutations" (amounts outer loop).

**Practice roadmap.**
- Easy: Climbing Stairs (reframe as unbounded knapsack with coins {1,2} — insight-building).
- Medium: Coin Change (min coins); Coin Change 2 (count combinations); Partition Equal Subset Sum; Target Sum; Last Stone Weight II (disguised partition).
- Hard: Ones and Zeroes (2D 0/1 knapsack with two capacity dimensions); Profitable Schemes (3D knapsack — profit ≥ threshold).

---

### 21d. Coin Change Pattern (as a standalone pattern)

This is worth isolating because it recurs so frequently under many guises:

**Template recurrence:** `dp[i] = optimal over all "last choices" c of (dp[i - cost(c)] + value(c))`.

This structure appears in: coin change, word break (last word chosen), decode ways (last 1 or 2 digits decoded), perfect squares (last square chosen), integer break (last factor split off). Whenever you see "build up to a target by making repeated choices from a fixed set, and the order of choices doesn't matter (or does — then be careful about permutations vs combinations)," this template applies.

**Decode Ways specific reasoning:** `dp[i]` = number of ways to decode `s[0..i-1]`. Transition: if `s[i-1]` is a valid 1-digit decode (not '0'), add `dp[i-1]`; if `s[i-2..i-1]` forms a valid 2-digit decode (10–26), add `dp[i-2]`. This is linear DP but fits the "coin change structure" because each step considers 1 or 2 digits as the "last coin."

**Practice:** Coin Change; Coin Change 2; Word Break; Decode Ways; Perfect Squares; Integer Break.

---

### 21e. Sequence DP (Two-Sequence / LCS Family)

**Overview.** Problems involving two sequences (strings or arrays) where the state is an index pair `(i,j)` — one index into each sequence — and the transition relates `dp[i][j]` to `dp[i-1][j]`, `dp[i][j-1]`, and `dp[i-1][j-1]`.

**State:** `dp[i][j]` = some property of the relationship between `seq1[0..i-1]` and `seq2[0..j-1]`.
**Decision:** at position (i,j), do the last characters match? If yes, a "diagonal" transition is available. If no, we take the best of skipping a character from either sequence.
**Recurrence (LCS — Longest Common Subsequence):**
  - If `s1[i-1] == s2[j-1]`: `dp[i][j] = dp[i-1][j-1] + 1` (match, extend).
  - Else: `dp[i][j] = max(dp[i-1][j], dp[i][j-1])` (skip one character from either seq, take the best).
**Fill order:** row by row, left to right — each cell depends on the cell above, to the left, and diagonally above-left, all already filled.
**Space optimization:** since `dp[i][j]` only uses row i-1, collapse to two 1D arrays (current row and previous row), or even one 1D array with a saved "diagonal" variable.
**Answer:** `dp[m][n]` where m, n are the sequence lengths.

**Key examples and derivations:**
- **LCS:** as above. Foundational — many other problems reduce to LCS.
- **Edit Distance (Levenshtein):** `dp[i][j]` = min operations (insert, delete, replace) to transform `s1[0..i-1]` into `s2[0..j-1]`. If chars match: `dp[i][j] = dp[i-1][j-1]`. Else: `dp[i][j] = 1 + min(dp[i-1][j-1] (replace), dp[i-1][j] (delete from s1), dp[i][j-1] (insert into s1))`.
- **Longest Common Substring (contiguous):** `dp[i][j]` = length of longest common substring ending at `s1[i-1]` and `s2[j-1]`. If match: `dp[i][j] = dp[i-1][j-1]+1`. Else: 0 (contiguous requirement breaks). Answer: max over all (i,j). No "skip" transitions since contiguity must hold.
- **Shortest Common Supersequence:** length = `len(s1) + len(s2) - LCS(s1,s2)`. Building the actual supersequence requires backtracking through the LCS DP table.
- **Distinct Subsequences:** count how many times `t` appears as a subsequence in `s`. `dp[i][j]` = count of subsequence matches of `t[0..j-1]` in `s[0..i-1]`. If `s[i-1]==t[j-1]`: `dp[i][j] = dp[i-1][j-1] + dp[i-1][j]` (either use this match or ignore it). Else: `dp[i][j] = dp[i-1][j]` (can't use this char of s for the match).

**Common mistakes.** Confusing "subsequence" (non-contiguous, can skip) with "substring" (contiguous, can't skip) — leads to incorrect transitions. Not using the "i-1, j-1 are 1-indexed into DP, 0-indexed into the string" convention consistently, causing off-by-one errors in character comparisons.

**Practice roadmap.**
- Easy: (foundation — read LCS concept before tackling this tier).
- Medium: Longest Common Subsequence; Edit Distance; Longest Common Substring; Uncrossed Lines (disguised LCS); Delete Operation for Two Strings.
- Hard: Shortest Common Supersequence; Distinct Subsequences; Interleaving String.

---

### 21f. String DP

**Overview.** DP problems where the sequence is a *single string* and the state often captures properties of substrings or palindromic structure.

**State:** `dp[i]` or `dp[i][j]` where i and j are string indices.

**Key problems:**

**Palindrome DP:**
- `dp[i][j]` = whether `s[i..j]` is a palindrome. Recurrence: `dp[i][j] = (s[i]==s[j]) && dp[i+1][j-1]`. Fill order: **by substring length** (shorter substrings first — `dp[i+1][j-1]` must be filled before `dp[i][j]`). This fill order is *non-obvious* and trips people up.
- **Longest Palindromic Substring:** instead of checking all O(n²) dp cells, use the **expand-around-center** O(n) trick: for each center (n odd-length centers + n-1 even-length centers), expand outward while `s[left]==s[right]`. This is O(n) time, O(1) space — better than DP for this specific problem, but DP is needed for palindrome *partition* problems below.

**Palindrome Partition DP:**
- **Min cuts to partition s into palindromes:** `cuts[i]` = min cuts for `s[0..i]`. For each `i`, try all `j ≤ i` where `s[j..i]` is a palindrome: `cuts[i] = min(cuts[j-1]+1)`. Precompute the palindrome table `dp[i][j]` first. Total: O(n²) time.

**Word Break:** `dp[i]` = whether `s[0..i-1]` can be segmented using dictionary words. For each `i`, try all `j < i`: if `dp[j]` is true and `s[j..i-1]` is in the dictionary, set `dp[i] = true`. Uses coin-change DP structure.

**Common mistakes.** Wrong fill order for the 2D palindrome table (must fill by length: `l` from 1 to n, `i` from 0 to n-l, `j=i+l-1`). Using the palindrome table O(n²) space when expand-around-center O(n) suffices for the substring version.

**Practice roadmap.**
- Medium: Longest Palindromic Substring; Palindromic Substrings (count); Word Break.
- Hard: Palindrome Partitioning II (min cuts); Word Break II (all valid segmentations — backtracking + memoization).

---

### 21g. Interval DP

**Overview.** DP where subproblems are defined by **intervals** `[i,j]` within a sequence, and the optimal answer for a larger interval is built from answers for smaller sub-intervals split at some "split point" k. These problems involve making a sequential decision about how to process/merge/split the interval, and the order of operations matters.

**State:** `dp[i][j]` = optimal cost/value for the interval `[i,j]`.
**Decision:** choose a split point k (where the "last merge" happens or the "outermost operation" is applied): `dp[i][j] = optimal over k in [i,j-1] of (dp[i][k] + dp[k+1][j] + merge_cost(i,k,j))`.
**Fill order:** **by interval length** — shorter intervals must be filled before longer ones (because `dp[i][j]` depends on `dp[i][k]` and `dp[k+1][j]`, which are strictly shorter). Outer loop on `len` from 2 to n; inner loops on `i` (then `j=i+len-1`) and `k` (split point within the interval).
**Base cases:** `dp[i][i]` = cost for single-element interval (usually 0 — no merging needed yet).

**Complexity.** O(n³) time (n² intervals × n possible split points), O(n²) space. This structure is inherent — optimal substructure here requires trying all split points.

**Key examples:**
- **Matrix Chain Multiplication:** `dp[i][j]` = min scalar multiplications to compute the chain of matrices i through j. Split: `dp[i][j] = min over k of (dp[i][k] + dp[k+1][j] + cost(i,k,j))` where cost is the cost of multiplying the two resulting matrices. Classic textbook O(n³) interval DP.
- **Burst Balloons:** "remove balloons to maximize coins, gaining `nums[left]*nums[i]*nums[right]` when i is the last balloon left in the range (left,right)." The key trick: think of choosing which balloon to *burst last* within a range (not first), so the "neighbors" left and right are the guaranteed boundaries, not variable. This converts an order-dependent problem into a clean interval DP: `dp[i][j]` = max coins from bursting all balloons strictly between boundaries i and j, k = the last balloon burst in (i,j).
- **Strange Printer / Zuma Game / Remove Boxes:** harder interval DP with more complex split logic or state augmentation.

**Common mistakes.** Wrong fill order (trying to fill left-to-right within a row instead of by interval length). For burst balloons, trying to model "which balloon to burst first" (which depends on unknown future neighbors) instead of "last" (which has fixed boundaries i and j, already set by the interval). Not adding the "merge cost" term — only combining dp values without the additional cost of the merge operation itself.

**Practice roadmap.**
- Medium: (Interval DP starts at Hard for most; use Burst Balloons as the introductory problem despite its Hard tag — it's the most elegant motivating example).
- Hard: Burst Balloons; Strange Printer; Remove Boxes; Minimum Cost Tree From Leaf Values; Zuma Game.

---

### 21h. Partition DP

**Overview.** A subtype of interval DP where you're partitioning a sequence into K parts to optimize some cost. Related to palindrome partition and matrix chain multiplication but often involves a constraint on the number of partitions.

**State:** `dp[i][k]` = optimal cost of partitioning the first i elements into exactly k parts.
**Decision:** where is the boundary of the k-th part? Try all positions j: `dp[i][k] = optimal over j of (dp[j][k-1] + cost(j+1, i))`.
**Fill order:** outer loop on k (number of parts), inner loop on i (elements considered), innermost on j (split point).
**Optimization:** for problems where `cost(j,i)` is convex/monotone, the optimal split point j is itself monotone in i — allowing a **divide-and-conquer** or **Convex Hull Trick** optimization to reduce from O(n²k) to O(nk log n) or O(nk). This is an advanced optimization covered in competitive programming but worth knowing exists.

**Key examples:** Split Array Largest Sum (also solvable via binary search — the two approaches connect when you think about the monotonic structure); Allocate Books; Divide Chocolate; Painting Houses (k colors, k colors constraint).

**Practice roadmap.**
- Medium: Split Array Largest Sum (binary search approach is more natural here; DP is a good exercise).
- Hard: Largest Sum of Averages; Allocate Mailboxes; Painting the Walls (disguised partition DP).

---

### 21i. Tree DP

**Overview.** DP where the subproblem structure follows the tree's recursive structure. State is per-node; the solution for a node is computed from solutions for its children. This is the "bottom-up" tree recursion pattern elevated to DP when there are choices at each node (e.g., include or exclude the node).

**State:** `dp[node][0]` = optimal for subtree rooted at `node`, with node *not selected/included*. `dp[node][1]` = optimal for subtree rooted at `node`, with node *selected/included*.
**Decision at each node:** include or exclude the current node. Transitions come from children's dp values with the opposite/compatible states.
**Base case:** leaves are computed directly from their inclusion/exclusion values.
**Fill order:** post-order DFS (process children before parent — children's dp values needed to compute parent's).

**Key examples:**
- **House Robber III (tree robbing):** dp[node][0] = max value without robbing node = sum over children of `max(dp[child][0], dp[child][1])`. dp[node][1] = node.val + sum over children of `dp[child][0]` (can't rob a child if the current node is robbed).
- **Maximum Sum BST in Binary Tree:** at each node, return (sum, min, max, maxBSTSum) upward — tracking multiple quantities per node simultaneously. Combines tree DP with BST validity checking.
- **Diameter/Binary Tree Maximum Path Sum:** the "answer may not pass through root" paradigm — maintain a global max updated during post-order DFS, while the DFS function returns only the best "one-sided" extension upward to the parent.
- **Number of Ways to Color a Tree:** dp[node][color] (k choices) with compatibility constraints between parent and child colors.

**Common mistakes.** Trying top-down (pre-order) when the value depends on children (should be post-order/bottom-up). Forgetting that the "answer" for the whole tree might be at any internal node, not just the root — requiring a global variable to track the running maximum across all nodes.

**Practice roadmap.**
- Medium: House Robber III; Diameter of Binary Tree (revisit as tree DP); Binary Tree Maximum Path Sum (revisit as tree DP).
- Hard: Binary Tree Cameras; Maximum Sum BST in Binary Tree; Count Good Nodes in Binary Tree; Tree of Coprimes.

---

### 21j. Digit DP

**Overview.** Count numbers in a range [L, R] satisfying some digit-level property (sum of digits, count of specific digits, divisibility by a number encoded digit-by-digit, non-decreasing digits, no two adjacent equal digits, etc.). Digit DP lets you count such numbers in O(digits × state_size) rather than O(R) by DP over digit positions with a "tight constraint" flag tracking whether we're still bounded by the original number's digits.

**State:** `dp[pos][tight][...problem-specific-state...]`. `pos` = current digit position being filled. `tight` = boolean, are we still constrained by the upper bound's digits? (if tight, next digit can be at most the upper bound's digit at this position; if not tight, next digit can be 0–9 freely). Problem-specific state: sum of digits so far, last digit chosen, whether a non-zero digit has been placed yet ("started" flag for leading zeros), etc.
**Decision at each position:** which digit d to place (0 to 9, or 0 to upper_bound[pos] if tight).
**Recurrence:** sum over valid digit choices d → recurse with updated (pos+1, newTight, newProblemState).
**Fill/Answer:** count(R) - count(L-1) for a range query (the standard "digit DP over prefix" trick).
**Fill order:** top-down with memoization is almost always used (because the tight flag makes bottom-up tricky — the state space splits into "tight" paths which are unique per number and "non-tight" paths which are reusable across many numbers, and memoization naturally captures this).

**Key insight:** non-tight states are reusable across different numbers (hence memoizable). Tight states represent the unique path along the upper bound's exact digits and are not reused — you only follow one tight path at each position.

**Common mistakes.** Memoizing tight states (wrong — these represent a unique path, not a reusable subproblem; only cache non-tight states). Forgetting the "leading zeros" / "started" flag, causing incorrect counting of numbers with fewer digits than the maximum. Off-by-one in the range (count numbers from 0 to N, then subtract for [L,R] ranges).

**Practice roadmap.**
- Medium: Count Special Integers; Non-negative Integers Without Consecutive Ones.
- Hard: Numbers At Most N Given Digit Set; Digit Count in Range; Numbers With Repeated Digits; K-th Smallest in Lexicographic Order (not pure digit DP but related).

---

### 21k. Bitmask DP

**Overview.** When n is small (typically ≤ 20-25), bitmask DP encodes subset membership into integer bits — bit k of the "mask" integer is 1 if element k is in the current subset. This lets you enumerate all 2^n subsets and transition between them in O(1) bitwise operations, making problems like "assign tasks to workers optimally" or "Travelling Salesman Problem (TSP)" tractable for small n.

**State:** `dp[mask]` = optimal value considering the subset of elements represented by `mask`. Sometimes `dp[mask][last]` where `last` is the most recently added element.
**Decision:** what's the next element to add to the current subset? Try all elements not yet in the mask.
**Recurrence:** `dp[mask | (1<<i)] = optimal(dp[mask | (1<<i)], dp[mask] + cost(last, i))` where `i` is not in `mask`.
**Fill order:** by increasing popcount of mask (number of bits set) — subsets are dependencies of their supersets. Conveniently, iterating mask from 0 to 2^n - 1 naturally goes from smaller to larger subsets (not strictly by popcount, but all proper sub-subsets of a mask have smaller integer values, so iterating mask 0...2^n-1 is always a valid topological order for the DP).
**Base cases:** `dp[0]` = cost of starting state (e.g., 0 for TSP, 0 for "no elements assigned").

**Key examples:**
- **TSP (Travelling Salesman Problem):** `dp[mask][i]` = minimum cost to visit exactly the cities in `mask`, ending at city i. Transition: `dp[mask | (1<<j)][j] = min(dp[mask | (1<<j)][j], dp[mask][i] + dist[i][j])` for j not in mask. Final answer: `min over i of (dp[(1<<n)-1][i] + dist[i][0])`.
- **Minimum Cost to Hire K Workers / Assign Tasks:** encode which tasks are done in the mask; the number of bits set = number of people used = current "row" of workers.
- **Maximum AND/XOR/sum over subsets:** enumerate all masks.
- **Subset sum enumeration:** generate all sub-subsets of a mask using `for s = mask; s > 0; s = (s-1) & mask`.

**Complexity.** Time: O(2^n × n) for TSP-style (2^n states, n transitions each). Space: O(2^n × n). Feasible only for n ≤ 20-25.

**Common mistakes.** Not recognizing when n is small enough for bitmask DP (n=20 → 2^20 ≈ 10^6, feasible; n=40 → 10^12, not feasible). Iterating masks in the wrong order (though 0 to 2^n - 1 is almost always correct). Forgetting to initialize dp values to infinity (for min) or 0 (for max/count).

**Practice roadmap.**
- Medium: Maximum AND Sum of Array; Matchsticks to Square (bitmask DP or backtracking).
- Hard: Travelling Salesman (classic); Stickers to Spell Word; Minimum Cost to Connect Two Groups of Points; Shortest Path Visiting All Nodes (BFS + bitmask); Count Ways to Build Rooms in an Anthill (tree DP + combinatorics).

---

# PART 6 — ADVANCED DATA STRUCTURES

## 22. Segment Tree

**Overview.** A Segment Tree is a binary tree built over an array that answers **range queries** (sum, min, max, GCD over any [l,r]) and supports **point or range updates** — both in O(log n). It exists because prefix sums answer range queries in O(1) but break on updates (you'd need to recompute the entire prefix array), while a naive loop answers updates in O(1) but queries in O(n). The Segment Tree gives the optimal O(log n) for both simultaneously.

**Structure.** Build a complete binary tree where:
- Each leaf node stores `arr[i]`.
- Each internal node stores the aggregate (sum/min/max) of the range covered by its subtree.
- Node at index i covers `[l, r]`; its left child covers `[l, mid]`, right child covers `[mid+1, r]`.
- Array representation: for node at index i, left child is at `2i`, right child at `2i+1`, parent at `i//2`. Array size: `4 × n` to safely fit all nodes.

**Build:** O(n) — post-order: fill leaves, then internal nodes bottom-up.
**Query `[ql, qr]`:** recurse from root; if current node's range is fully inside [ql,qr], return its value; if fully outside, return identity (0 for sum, ∞ for min); else recurse into both children and combine results. O(log n) — at most 4 nodes per level are "partial" overlaps.
**Update point i:** recurse to leaf i, update it, then update all ancestors on the path back up. O(log n).

**Lazy Propagation (range updates):** when updating a range [l,r] (e.g., add v to all elements in [l,r]), instead of pushing the update down to all leaves immediately (O(n)), store a "lazy tag" at the highest node(s) whose range is fully covered, mark it "pending." When you later need to query or update a child of a lazy-tagged node, **push down** the lazy tag to the children first (propagate lazily). This maintains O(log n) for both range updates and range queries.

**When useful:** range sum/min/max with point updates; range updates with range queries (with lazy propagation); count of inversions; problems with "update a range, query a range" structure that rules out simpler prefix-sum-only approaches.

**Recognition.** Keywords: "range query + update," "sum/min/max over subarray with modifications," "number of elements in range satisfying condition," "dynamic range statistics."

**Complexity.** Build: O(n). Query/Update: O(log n). With lazy propagation: O(log n) for range updates and range queries. Space: O(n).

**Common mistakes.** Using array size `2n` instead of `4n` (causes index out of bounds for non-power-of-two n). Forgetting to push down lazy tags before recursing into children (causes stale results). Incorrect identity values (using 0 as identity for min — should be +∞). Not combining left and right child results correctly (the merge function must match what you're querying: sum, min, max, etc.).

**Variations.** Point update + range query (basic); range update + range query (lazy propagation); persistent segment tree (immutable versions for "kth element in historical query"); merge sort tree (store sorted lists at nodes for "count elements in range [l,r] less than k"); segment tree beats (range min/max with complex constraints — competitive programming level).

**Practice roadmap.**
- Medium: Range Sum Query - Mutable; Count of Smaller Numbers After Self.
- Hard: The Skyline Problem; Rectangle Area II; Count of Range Sum; Falling Squares.

---

## 23. Fenwick Tree (Binary Indexed Tree / BIT)

**Overview.** A Fenwick Tree (BIT) solves the same problem as a Segment Tree for **prefix sums with point updates** — but with a much simpler implementation and smaller constants. It exploits binary representations: each index i in the BIT is responsible for a range of `i & (-i)` consecutive elements (the "lowest set bit" of i). This gives a remarkably compact structure where prefix sum queries and point updates both traverse O(log n) "responsible ranges" by repeatedly adding/clearing the lowest set bit.

**Core operations:**
- **Update point i:** add v to `bit[i]`, then propagate to `bit[i + (i & -i)]`, and so on, until out of bounds. O(log n).
- **Prefix sum query [1..i]:** add `bit[i]`, then go to `bit[i - (i & -i)]`, and so on, until 0. O(log n).
- **Range query [l..r]:** `prefixSum(r) - prefixSum(l-1)`. O(log n).

**When useful:** same as a Segment Tree for the restricted case of prefix-sum-queries + point-updates, but BIT is much simpler to code (10 lines vs 50+ for Segment Tree). When you need range min/max or lazy propagation, use a Segment Tree instead (BIT doesn't support those naturally).

**Recognition.** Keywords: "count elements less than X seen so far," "number of inversions," "dynamic prefix sum," "rank in a stream." If you need range queries + updates and the aggregate is **summable** (sum, count), prefer BIT for simplicity; if you need min/max or range updates, use Segment Tree.

**1-indexed convention:** BIT is inherently 1-indexed — always shift your problem's 0-indexed values to 1-indexed. This is where most BIT bugs originate.

**Counting Inversions with BIT:** a classic application. Process elements from left to right. For each element x, query how many already-inserted elements are greater than x (this is `total_inserted - prefixQuery(x)`), count those as inversions, then update the BIT at position x. Coordinate compress x values first if they're large.

**2D BIT:** for 2D range sum queries with point updates — update and query operate on both row and column BITs simultaneously. Used in problems like "count points in a rectangle" with online updates.

**Complexity.** Build: O(n log n) (n updates) or O(n) with a smarter construction. Update/Query: O(log n). Space: O(n).

**Common mistakes.** 0-indexing instead of 1-indexing (causes infinite loops or off-by-one errors). Not coordinate-compressing large values before using as BIT indices. Confusing BIT with prefix-sum array (BIT supports updates; plain prefix array does not).

**Practice roadmap.**
- Medium: Range Sum Query - Mutable (implement with BIT as an alternative to Segment Tree).
- Hard: Count of Smaller Numbers After Self; Reverse Pairs; Count of Range Sum; Create Sorted Array through Instructions.

---

## 24. Sparse Table

**Overview.** A Sparse Table answers **static range minimum/maximum queries** (RMQ) in **O(1)** after an O(n log n) preprocessing step. Unlike Segment Tree, it doesn't support updates (it's a static structure). It exists for offline scenarios where the array never changes and you need very fast repeated queries.

**Structure.** `sparse[i][j]` = minimum in the range `[j, j + 2^i - 1]` (range of length `2^i` starting at j). Build: `sparse[0][j] = arr[j]`; for each level i, `sparse[i][j] = min(sparse[i-1][j], sparse[i-1][j + 2^(i-1)])`.

**Query `[l, r]`:** let k = floor(log₂(r-l+1)). Answer = `min(sparse[k][l], sparse[k][r - 2^k + 1])`. The two ranges overlap, but for min/max that's fine — the overlap doesn't affect the answer (idempotence of min/max: `min(x,x) = x`). This idempotence is why Sparse Table works for min/max in O(1) but NOT for sum (you'd double-count overlapping elements).

**When useful:** static array, many range min/max queries, when O(1) per query (not O(log n)) matters — e.g., used as a subroutine inside other algorithms like LCA (Lowest Common Ancestor via Euler tour + RMQ), suffix array + LCP array queries.

**Complexity.** Build: O(n log n). Query: O(1). Space: O(n log n).

**Common mistakes.** Trying to use Sparse Table for range sum (wrong due to overlap double-counting — only min/max/GCD work with overlapping windows because of idempotence). Using it when the array has updates (Sparse Table is static only — use Segment Tree/BIT for dynamic arrays). Integer overflow in `j + 2^i - 1` during build.

**Practice:** RMQ problems, LCA via Euler tour (advanced), problems where O(log n) per query is too slow and the array is static.

---

## 25. Disjoint Set Union (DSU / Union-Find) — Extended

*(Core concept covered in Graph section 17e. Extended applications here.)*

**Advanced DSU applications:**
- **Offline LCA (Tarjan's offline LCA):** process LCA queries offline using DSU — when a node's DFS subtree is fully explored, union it with its parent; then for pending queries involving this node, the current root of its set is the LCA. O((V+Q)α(V)) total.
- **Kruskal's MST:** process edges in increasing weight; union endpoints if not already connected; add edge to MST if they weren't connected. DSU makes the cycle check O(α(n)) per edge.
- **Dynamic connectivity (offline):** use DSU on a timeline to answer connectivity queries at different times offline (segment tree on the timeline of edge additions/deletions + DSU rollback with union by rank only, no path compression since rollback is needed).
- **Bipartiteness check:** DSU with "parity" stored at each node — when unioning, check if two nodes are in the same component but with the same parity (violates bipartiteness).

---

## 26. Ordered Set / Ordered Map (Policy-Based / TreeMap)

**Overview.** An ordered set (e.g., Java's `TreeSet`, C++'s `std::set`, Python's `SortedList` from sortedcontainers) maintains elements in **sorted order** with O(log n) insert/delete/lookup and O(log n) predecessor/successor queries. It's the right tool when you need both insertion/deletion and sorted-order access simultaneously — something neither a plain array (slow inserts) nor a hash map (no order) provides.

**When useful:** sliding window median with deletions, "find the smallest element greater than X," "find the kth smallest element," problems requiring "insert, delete, find floor/ceiling" operations dynamically.

**Key operations (know these):**
- `floor(x)`: largest element ≤ x.
- `ceiling(x)`: smallest element ≥ x.
- `lower(x)`: largest element < x.
- `higher(x)`: smallest element > x.
- `kth element`: only O(log n) if the structure supports order statistics (C++ policy-based tree / Java TreeMap with size augmentation); otherwise O(n) — use a Fenwick Tree + coordinate compression for O(log n) kth-element in a dynamic set.

**Recognition.** Keywords: "find closest element," "insert and find floor/ceiling," "sliding window with sorted access," "median maintenance with deletions," "count elements in range dynamically."

**Common mistakes.** Using a sorted array when you need dynamic inserts (O(n) insert makes it O(n²) overall — use the right structure). Forgetting that Python's `SortedList` is not built-in and needs `sortedcontainers` import. Not knowing TreeMap vs TreeSet: TreeSet stores unique elements, TreeMap stores key-value pairs with keys in sorted order (use for frequency maps or when you need to store associated data per key).

**Practice roadmap.**
- Medium: My Calendar I; Sliding Window Median (with deletions — two ordered multisets for lower/upper halves, like the two-heap median approach but with O(log n) deletion); Minimum Absolute Difference in BST (in-order traversal gives sorted order).
- Hard: Count of Smaller Numbers After Self (ordered set or BIT); My Calendar III; Sliding Window Median.

---

# PART 7 — DESIGN PATTERNS

## 27. Design Questions

Design questions test your ability to **combine multiple data structures** to meet multiple simultaneous constraints (O(1) get AND O(1) put, etc.). The skill is not memorizing the solution — it's recognizing which combination of structures satisfies all constraints simultaneously.

**Universal Design Question Thinking Framework:**
1. List all required operations and their target time complexities explicitly.
2. For each operation, ask: "which single data structure gives me this in the required complexity?"
3. When two required operations point to different structures, ask: "can I maintain both simultaneously, keeping them in sync on every mutation, without violating either structure's invariants?"
4. Identify any "pointer linking" needed between the two structures (almost always the answer — e.g., a hashmap stores a pointer/reference into a doubly linked list node so you can remove from the list in O(1) without searching for it).

---

### 27a. LRU Cache

**Requirements:** `get(key)` in O(1); `put(key, value)` in O(1); on capacity overflow, evict the **Least Recently Used** item; any access (get or put) makes that item the "most recently used."

**The problem with a single structure:**
- HashMap alone: O(1) get/put, but can't efficiently track recency order.
- Queue/linked list alone: O(1) append/remove-from-front, but O(n) to find a specific key for get/put.

**Solution:** HashMap + Doubly Linked List (DLL).
- HashMap maps `key → node (in DLL)`.
- DLL maintains nodes in recency order: head = most recently used, tail = least recently used.
- On `get(key)`: look up node in O(1) via hashmap, move node to head of DLL in O(1) (O(1) removal from DLL because we have a direct pointer to the node — no searching), return value.
- On `put(key, value)`: if key exists, update value and move to head. If new key: create node, add to head, add to hashmap. If over capacity: remove tail node from DLL in O(1) (tail pointer is maintained), remove corresponding key from hashmap in O(1).

**Key insight:** The hashmap gives O(1) arbitrary access by key; the doubly linked list (not singly — you need O(1) removal which requires the `prev` pointer) gives O(1) insertion and removal once you have the node pointer. Together they satisfy all O(1) requirements.

**Dummy head and tail sentinels:** use two dummy nodes (head sentinel and tail sentinel) so you never have to special-case "is this the first/last real node?" during insert/remove. This eliminates a whole class of null-pointer edge cases.

**Common mistakes.** Using a singly linked list (can't remove in O(1) without the previous node pointer). Forgetting to remove the old hashmap entry when evicting the LRU tail. Not updating the hashmap when an existing key's value is overwritten via put.

**Practice:** LRU Cache (LC 146 — implement from scratch).

---

### 27b. LFU Cache

**Requirements:** `get(key)` in O(1); `put(key, value)` in O(1); on capacity overflow, evict the **Least Frequently Used** item; ties in frequency are broken by LRU (least recently used among items with the same minimum frequency).

**Structures needed:**
- `key_to_val`: HashMap of key → value.
- `key_to_freq`: HashMap of key → current frequency.
- `freq_to_keys`: HashMap of frequency → **ordered set of keys** (ordered by recency, so the LRU key in this frequency bucket is the first one — use a LinkedHashSet or a doubly linked list of keys per frequency).
- `min_freq`: integer tracking the current minimum frequency.

**On `get(key)`:**
1. Look up value in O(1).
2. Increment key's frequency (`key_to_freq[key]++`).
3. Remove key from `freq_to_keys[old_freq]`.
4. Add key to `freq_to_keys[new_freq]` (at the "most recent" position of that frequency bucket).
5. If `freq_to_keys[min_freq]` is now empty, increment `min_freq`.

**On `put(key, value)` (new key):**
1. If at capacity, evict: the LRU key from `freq_to_keys[min_freq]` (the "oldest/first" key in that ordered set).
2. Insert new key with frequency 1.
3. Set `min_freq = 1` (new key always starts at frequency 1).

**On `put(key, value)` (existing key):** same as get but also update the value.

**Key insight:** `min_freq` only needs to be reset to 1 on a new key insertion (new keys always start at frequency 1, which is always ≤ any existing frequency). On gets/updates, `min_freq` can only increase (since you're bumping a key's frequency up) or stay the same — and you only need to bump `min_freq` when the current min-freq bucket becomes empty.

**Common mistakes.** Using a regular HashMap for `freq_to_keys` values instead of an ordered (insertion-order-preserving) structure — regular HashMap loses recency order, breaking LRU tie-breaking. Forgetting to evict before inserting when at capacity. Incorrectly updating `min_freq` on updates (should only reset to 1 on new inserts, not on frequency updates of existing keys).

**Practice:** LFU Cache (LC 460 — one of the hardest design problems).

---

### 27c. Min Stack

**Requirements:** `push(val)`, `pop()`, `top()`, and `getMin()` all in O(1).

**Problem:** a regular stack gives O(1) push/pop/top but getMin() naively requires O(n) scanning.

**Solution:** maintain two stacks — the main stack and an **auxiliary min-stack** that at each position stores the current minimum of everything in the main stack at that depth.
- `push(val)`: push val to main stack; push `min(val, minStack.top())` to min-stack.
- `pop()`: pop from both stacks simultaneously.
- `getMin()`: return `minStack.top()` — always holds the current minimum in O(1).

**Why it works:** the min-stack's top always reflects "what is the minimum of all elements currently in the main stack?" Since it's updated synchronously with every push and pop, it's always accurate.

**Space optimization:** instead of storing full min-value at every level, only push to the min-stack when a new minimum is encountered (and pop from it only when that minimum is removed). Saves space when there are few distinct minimums but requires careful pop logic.

**Common mistakes.** Not popping the min-stack when popping the main stack (min-stack grows unboundedly). Using a single integer `currentMin` instead of a stack — then you can't recover the previous minimum after the current minimum is popped.

**Practice:** Min Stack (LC 155).

---

### 27d. Randomized Set (Insert Delete GetRandom O(1))

**Requirements:** `insert(val)`, `remove(val)`, `getRandom()` all in O(1) average.

**Problem:** getting a *uniformly random* element in O(1) requires being able to pick a random index — which requires the elements to be in a **contiguous array** (so you can pick index `rand() % size`). But arrays have O(n) removal. Hashmaps have O(1) removal but no random-index access.

**Solution:** ArrayList + HashMap.
- ArrayList stores elements (enables O(1) random access by index for getRandom).
- HashMap stores `value → index_in_arraylist` (enables O(1) lookup for remove).
- **The O(1) remove trick:** to remove a value v at index i from the array without shifting (O(n)): swap v with the **last element** in the array (update the last element's index in the hashmap), then pop the last element (O(1)). Remove v from the hashmap. This is the core insight — swapping with the last element makes removal O(1) in an array.
- `getRandom()`: return `array[rand() % array.size()]`.

**Common mistakes.** Not updating the swapped element's index in the hashmap (causes stale indices on future removes). Forgetting to handle the edge case where the element to remove IS the last element (swapping it with itself is fine, but you must handle the hashmap update correctly).

**Practice:** Insert Delete GetRandom O(1) (LC 380); Insert Delete GetRandom O(1) - Duplicates Allowed (LC 381 — store sets of indices per value).

---

### 27e. Iterator Design

**Requirements:** design an iterator over a complex structure (nested lists, BST, matrix, 2D vector) that supports `next()` and `hasNext()` in O(1) or O(1) amortized.

**Pattern 1 — Flatten upfront:** at construction, flatten the entire structure into a plain list, then iterate with a pointer. O(1) next/hasNext but O(n) construction and O(n) space. Simple but defeats the purpose of lazy iteration.

**Pattern 2 — Stack-based lazy flattening:** maintain a stack of iterators (one per nesting level). `next()`: peek at the top iterator; if its current element is a plain value, return it and advance; if it's a nested structure, push a new iterator for that nested structure onto the stack. `hasNext()`: pop exhausted iterators until you find one with remaining elements or the stack is empty. This gives O(1) amortized next/hasNext with O(depth) space.

**Pattern 3 — Stack-based BST iterator:** maintain a stack of nodes representing the "leftmost path not yet processed." `next()`: pop the top node (smallest remaining), push all nodes on the rightmost-left-path of the popped node's right subtree. This gives O(1) amortized next() and O(h) space — the key interview answer for "implement BST iterator in O(h) space."

**Common mistakes.** Not handling the `hasNext()` correctly — it must *not* advance the iterator (it must be idempotent and only peek). For nested iterators, calling next() without first calling hasNext() and assuming the structure is non-empty.

**Practice:** Binary Search Tree Iterator (LC 173); Flatten Nested List Iterator (LC 341); Peeking Iterator (LC 284); Flatten 2D Vector (LC 251).

---

---

# PART 8 — DEPENDENCY GRAPH & LEARNING ORDER

## 28. Pattern Dependency Graph

The following graph tells you "learn A before B." Follow it strictly — jumping to DP before mastering recursion/backtracking leads to memorization instead of derivation.

```
LEVEL 0 — Absolute Foundations (no prerequisites)
═══════════════════════════════════════════════════
  [Arrays & Hashing]
  [Math — GCD, Modular Arithmetic, Fast Power]
  [Bit Manipulation — basic ops]

       │
       ▼

LEVEL 1 — Core Linear Patterns
════════════════════════════════
  [Arrays & Hashing]
       ├──► [Two Pointers]
       ├──► [Sliding Window]      ← depends on Two Pointers intuition
       ├──► [Prefix Sum]
       └──► [Prefix XOR]          ← depends on Prefix Sum structure

  [Math — GCD/Modular]
       └──► [Binary Search on Answer]   ← needs math intuition for feasibility checks

       │
       ▼

LEVEL 2 — Foundational Data Structures
════════════════════════════════════════
  [Stack]
       ├──► [Monotonic Stack]
       └──► [Queue / Monotonic Queue]

  [Linked Lists]
       └──► [Two Pointers on Lists — Floyd's]

  [Binary Search]
       └──► [BST]

  [Prefix Sum]
       └──► [Segment Tree / BIT]      ← BIT is prefix sum with updates

       │
       ▼

LEVEL 3 — Trees & Heaps
════════════════════════
  [Stack] + [Recursion basics]
       └──► [Trees — DFS / BFS]
               ├──► [BST]
               ├──► [Tree DP]         ← depends on Trees + DP (Level 4)
               └──► [Trie]            ← specialized tree

  [Trees]
       └──► [Heaps / Priority Queues]

  [Sorting concepts] + [Two Pointers]
       └──► [Intervals]

       │
       ▼

LEVEL 4 — Graphs
══════════════════
  [Trees — DFS/BFS]
       └──► [Graph DFS]
               └──► [Topological Sort (DFS variant)]
                        └──► [SCC — Tarjan's/Kosaraju's]

  [Graph DFS] + [Queue]
       └──► [Graph BFS]
               └──► [Multi-Source BFS]
                        └──► [Dijkstra]     ← BFS + heap, weighted
                                └──► [Bellman-Ford]   ← Dijkstra with negatives
                                        └──► [Floyd-Warshall]  ← all pairs

  [Sorting] + [Union-Find]
       └──► [Kruskal's MST]

  [Graph BFS] + [Heap]
       └──► [Prim's MST]

  [Topological Sort] + [BFS / Kahn's]
       └──► [Topological Sort (BFS/Kahn's variant)]

       │
       ▼

LEVEL 5 — Greedy & Backtracking
══════════════════════════════════
  [Sorting] + [Intervals] + [Heaps]
       └──► [Greedy]

  [Recursion] + [Trees DFS]
       └──► [Backtracking]
               └──► [Backtracking + Trie] (Word Search II)

       │
       ▼

LEVEL 6 — Dynamic Programming
══════════════════════════════
  [Recursion] + [Arrays & Hashing] (memoization)
       └──► [Linear DP]
               ├──► [Grid DP]
               ├──► [Sequence DP — LCS/Edit Distance]  ← 2D DP
               ├──► [String DP — Palindromes]
               └──► [Knapsack DP]
                       ├──► [Coin Change Pattern]
                       └──► [Partition DP]

  [Trees] + [Linear DP]
       └──► [Tree DP]

  [Intervals] + [Linear DP]
       └──► [Interval DP]              ← most complex DP shape

  [Bit Manipulation] + [Linear DP]
       └──► [Bitmask DP]               ← state = subset

  [Number Theory / Digit structure]
       └──► [Digit DP]                 ← most specialized DP

       │
       ▼

LEVEL 7 — Advanced Structures & Design
════════════════════════════════════════
  [Prefix Sum] + [Recursion/Trees]
       └──► [Segment Tree]
               └──► [Segment Tree with Lazy Propagation]

  [Prefix Sum] + [Bit Manipulation]
       └──► [Fenwick Tree / BIT]

  [Sparse arrays / Binary lifting]
       └──► [Sparse Table]             ← static RMQ

  [Trees + DFS + Union-Find]
       └──► [Advanced DSU applications]  (offline LCA, dynamic connectivity)

  [HashMap] + [Doubly Linked List]
       └──► [LRU Cache]
               └──► [LFU Cache]        ← LRU + frequency tracking

  [Stack] + [HashMap]
       └──► [Min Stack]
               └──► [Randomized Set]

  [Trees / Stacks]
       └──► [Iterator Design]

  [Prefix XOR] + [Trie]
       └──► [Bit-Trie for Maximum XOR] ← advanced Trie application
```

---

## 29. Recommended Learning Schedule

### Phase 1 — Foundations (Weeks 1–3)
Master: Arrays & Hashing → Two Pointers → Sliding Window → Prefix Sum → Prefix XOR → Binary Search.
Goal: every easy/medium problem in these patterns solved independently, with ability to state the invariant out loud.

### Phase 2 — Core Data Structures (Weeks 4–6)
Master: Stack → Monotonic Stack → Queue/Monotonic Queue → Linked Lists → Trees (DFS/BFS) → BST → Heaps → Intervals.
Goal: can implement each structure from scratch; can identify the pattern from problem description alone.

### Phase 3 — Graphs (Weeks 7–9)
Master: all graph algorithms (DFS, BFS, Multi-source BFS, Topological Sort, Union-Find, Dijkstra, Bellman-Ford, Floyd-Warshall, MST, SCC).
Goal: can model a new problem as a graph, choose the correct algorithm, and implement it without reference.

### Phase 4 — Greedy, Backtracking, Trie, Bit Manipulation, Math (Weeks 10–11)
Master: Greedy (exchange argument proofs) → Backtracking (choose/explore/unchoose template) → Trie → Bit Manipulation → Boyer-Moore, Fast Power, Pigeonhole.
Goal: can articulate *why* the greedy choice is safe; can prune backtracking trees aggressively.

### Phase 5 — Dynamic Programming (Weeks 12–16)
Master: in order: Linear DP → Grid DP → Knapsack/Coin Change → Sequence DP → String DP → Tree DP → Interval DP → Partition DP → Bitmask DP → Digit DP.
Goal: for any DP problem, can derive the state, recurrence, fill order, and space optimization *from scratch*, without having seen that exact problem before.

### Phase 6 — Advanced Structures & Design (Weeks 17–18)
Master: Segment Tree → Fenwick Tree → Sparse Table → Advanced DSU → LRU/LFU Cache → Min Stack → Randomized Set → Iterator Design.
Goal: can design LRU/LFU from requirements alone; can choose between Segment Tree / BIT / Sparse Table based on update/query constraints.

### Phase 7 — Mock Interviews & Integration (Weeks 19–20+)
- Do timed mock interviews (45 minutes per problem — real interview simulation).
- Practice "thinking out loud": articulate pattern recognition, invariant, approach, complexity, and edge cases before writing code.
- Revisit every hard problem from all phases.
- Review patterns you're weakest in using spaced repetition.

---

## 30. Pattern Recognition Cheat Sheet

Use this at the START of every problem to identify the pattern before picking an approach.

| Signal in problem | First pattern to consider |
|---|---|
| "Sorted array" + "find pair" | Two Pointers |
| "Contiguous subarray" + "longest/shortest" | Sliding Window |
| "Range sum" / "subarray sum equals K" | Prefix Sum + HashMap |
| "Subarray XOR" | Prefix XOR |
| "Sorted" + "search" / "minimize maximum" | Binary Search / Binary Search on Answer |
| "Linked list" + "cycle" | Floyd's Fast/Slow Pointers |
| "Balanced / valid parentheses" | Stack |
| "Next greater/smaller element" | Monotonic Stack |
| "Sliding window max/min" | Monotonic Deque |
| "Top K" / "Kth largest" / "median stream" | Heap |
| "Count occurrences" / "frequency" / "anagram" | HashMap / Hashing |
| "All possible combinations/subsets/permutations" | Backtracking |
| "Autocomplete" / "prefix search" | Trie |
| "Connected components" / "union groups" | Union-Find |
| "Dependencies" / "course prerequisite order" | Topological Sort |
| "Shortest path" + unweighted | BFS |
| "Shortest path" + weighted + non-negative | Dijkstra |
| "Shortest path" + negative weights | Bellman-Ford |
| "All-pairs shortest path" + small V | Floyd-Warshall |
| "Minimum cost to connect all" | MST (Kruskal's / Prim's) |
| "Mutually reachable" + directed graph | SCC (Tarjan's / Kosaraju's) |
| "Minimum number / maximum number" + greedy proof | Greedy |
| "Count ways" / "minimum cost" + overlapping subproblems | DP |
| "Range query" + "updates" | Segment Tree or BIT |
| "Static range min/max" + many queries | Sparse Table |
| "O(1) get and O(1) put with eviction" | LRU Cache (HashMap + DLL) |
| "Bitwise" / "XOR" / "count set bits" | Bit Manipulation |
| "n is small (≤20)" + "subset" | Bitmask DP |
| "Count numbers in [L,R] satisfying digit property" | Digit DP |
| "Two sequences" + "longest common" / "edit" | Sequence DP (LCS/Edit Distance) |
| "String intervals" + "split into K parts optimally" | Interval DP / Partition DP |
| "Insert/delete/find-floor/ceiling dynamically" | Ordered Set (TreeSet/SortedList) |

---

## 31. Common Interview Anti-Patterns to Avoid

1. **Jumping to code before stating the approach.** Interviewers want to see your thinking. Always spend the first 3–5 minutes narrating: "I recognize this as X pattern because of Y signal. My approach will be Z. The invariant I'll maintain is W. Complexity will be O(...). Let me check edge cases: empty input, single element, duplicates. Now I'll code."

2. **Memorizing solutions instead of patterns.** If you've "memorized" 200 problems but can't derive the approach for a problem you haven't seen, you'll fail. The goal of this roadmap is that you can derive.

3. **Not stating complexity upfront.** Every solution must be accompanied by time and space complexity analysis. Interviewers *will* ask, and not knowing signals shallow understanding.

4. **Ignoring edge cases.** Always explicitly handle: empty input, single element, all-same elements, negative numbers (for sum/sliding-window problems), integer overflow (for multiplication/exponentiation), disconnected graphs (for graph algorithms expecting full connectivity).

5. **Greedy without proof.** Saying "I'll use greedy" without being able to state *why* the greedy choice is safe (the exchange argument) is a red flag. If you can't prove it, don't claim it — say "I think greedy might work, but let me verify with an exchange argument / counter-example search."

6. **DP by pattern-matching recurrences.** If you're writing `dp[i][j] = dp[i-1][j] + dp[i][j-1]` because it "looks like a 2D DP problem" without defining what `dp[i][j]` *means*, you're memorizing. Always define the state semantics explicitly before writing the recurrence.

7. **Not optimizing space when asked.** If you derive a 2D DP and the interviewer asks "can you reduce the space?", you must know the rolling-array technique for reducing O(n²) → O(n). Practice this as a standard step, not an afterthought.

8. **Confusing BFS (shortest path, unweighted) with Dijkstra (shortest path, weighted).** BFS on a weighted graph gives wrong shortest paths. This is a disqualifying error in a graph interview.

9. **Forgetting the `{0:1}` sentinel in prefix-sum-plus-hashmap problems.** This misses subarrays starting at index 0. It's the single most common prefix-sum implementation bug.

10. **Wrong inner-loop direction in 1D knapsack DP.** Right-to-left for 0/1 knapsack (each item once); left-to-right for unbounded (items reusable). Mixing these up silently produces wrong answers on a subset of test cases.

---

*End of DSA Pattern Mastery Roadmap.*
*Total patterns covered: 31 major patterns, 12 DP sub-patterns, 6 graph algorithm sub-patterns, 5 design patterns, 4 advanced data structures.*
*Estimated problems to solve following this roadmap: ~200–250 carefully chosen problems (quality over quantity).*
*Estimated time to interview-readiness following this schedule: 18–22 weeks at 2–3 hours/day.*

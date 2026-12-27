# Two Pointers · From first principles to interview problems

**16 chapters · C++17 · Worked examples · Practice ladder**

The question to keep asking is **“What can I safely stop considering after this comparison?”** Two pointers are two positions that share a decision. They may move in different directions, at different speeds or one at a time. You do not need parallel execution.

**If you have 10 minutes**, read the table below and chapter 15. **For a first pass**, follow chapters 01–07. **For harder problems**, practice chapters 10–14, then attempt the blind questions in chapter 16 before opening the answers.

## Quick navigation

- [01 Two Sum and the elimination rule](#01-two-sum-and-the-elimination-rule)
- [02 Fast and slow pointers](#02-fast-and-slow-pointers)
- [03 Remove duplicates from sorted arrays](#03-remove-duplicates-from-sorted-arrays)
- [04 Squares of a sorted array](#04-squares-of-a-sorted-array)
- [05 Time complexity and input constraints](#05-time-complexity-and-input-constraints)
- [06 3Sum and 3Sum Closest](#06-3sum-and-3sum-closest)
- [07 3Sum Smaller and Sort Colors](#07-3sum-smaller-and-sort-colors)
- [08 Strings and symmetry](#08-strings-and-symmetry)
- [09 Writing in place and merging](#09-writing-in-place-and-merging)
- [10 Counting pairs and extending k-Sum](#10-counting-pairs-and-extending-k-sum)
- [11 Container and trapped water](#11-container-and-trapped-water)
- [12 Linked lists beyond cycle detection](#12-linked-lists-beyond-cycle-detection)
- [13 Sliding windows and exact counts](#13-sliding-windows-and-exact-counts)
- [14 Advanced combinations](#14-advanced-combinations)
- [15 Choose a method under pressure](#15-choose-a-method-under-pressure)
- [16 Practice ladder and interview revision](#16-practice-ladder-and-interview-revision)

## Choose a starting point

| If the problem asks for… | First idea | What must be true? |
|---|---|---|
| A pair with a target sum | Opposite ends · 01 | Sorted values let you discard an endpoint |
| A loop or midpoint | Different speeds · 02, 12 | Each step follows a predictable next link |
| A stable in-place change | Read and write · 03, 09 | Writing cannot destroy unread data |
| A sorted result from two ordered groups | Merge · 04, 09 | One final output value is known at each step |
| A triplet or quadruplet | Fix values, then scan · 06, 07, 10 | Enough positions remain after each fixed choice |
| Three categories | Partition · 07 | The unknown region shrinks after every decision |
| Mirrored characters or deletions | Inward scan · 08 | Outer characters must match, or a limited edit is available |
| Maximum area or trapped water | Bounding walls · 11 | Width or a known wall gives a safe bound |
| Longest, shortest or count of contiguous ranges | Sliding window · 13 | A discarded start cannot become useful again |
| A kth value among many pairs | Binary search with counting · 14 | The count changes monotonically with the threshold |

**How to use the code** · Read the explanation and trace an input before opening a solution. Examples are independent snippets. Some early examples use a platform-provided ListNode. For chapters 08–14, put the following prelude above the selected snippet and include the Node definition from chapter 12 for linked lists. Compile alternatives separately if they reuse a class name. Array lengths and indices are assumed to fit in int.

```cpp
#include <algorithm>
#include <array>
#include <climits>
#include <cstdlib>
#include <deque>
#include <string>
#include <unordered_map>
#include <utility>
#include <vector>
using namespace std;
```

## 01 Two Sum and the elimination rule

> **30-second revision**  
> On an ascending array, start at opposite ends. If the sum is too small, move **left** forward. If it is too large, move **right** backward. Stop at a match or when the pointers meet.  
> **Cost** · O(n) time and O(1) extra space for the scan.

### 1. How to recognize the pattern

Two pointers are two positions that help you decide what to do next. Think of two people starting at opposite ends of a staircase. At each step, you choose who moves. The speedup comes from ruling out many pairs with one comparison. The pointers can move one at a time.

**Ask yourself this question in an interview** — What can I safely skip after comparing these two elements?

```mermaid
flowchart TD
    A{"What does the problem ask for?"}
    A -->|Pair with a target sum| B{"Already sorted?"}
    B -->|Yes| C["Scan from opposite ends"]
    B -->|No| D{"Can I reorder the input and return values?"}
    D -->|Yes| E["Consider sorting, then scanning"]
    D -->|No| F["Consider a hash map for original indices"]
    A -->|Remove duplicates in sorted data| G["Use read and write positions"]
    A -->|Detect a linked list cycle| H["Use slow and fast pointers"]
    A -->|Contiguous range| I["Check whether a sliding window works"]
```

| Clue | How the pointers move |
|---|---|
| Sorted Two Sum or palindrome check | Start at opposite ends and move inward |
| Merge two sorted arrays | Keep one pointer in each array and take the smaller available value |
| Remove duplicates from a sorted array | Read every value and write each new value once |
| Linked list cycle | Slow moves one node and fast moves two. A meeting after moving means a cycle |
| 3Sum or 4Sum | Sort, fix one or two elements, then solve Two Sum for the remaining target |

**Sliding window** is a related technique. Its pointers bound a contiguous range, and you maintain information about everything inside it. In Two Sum, only the two endpoint values matter.

### 2. Two Sum

Find **one pair of values at distinct indices** whose sum equals the target. Return no pair if none exists.

Before coding, clarify whether the caller wants **values or original indices** and whether you may change the input.

| Approach | Time | Extra space | When to use it |
|---|---|---|---|
| Brute force | O(n²) | O(1) | Small inputs or a simple baseline |
| Hash map | O(n) average | O(n) | Unsorted input with original indices required |
| Two pointers on sorted input | O(n) | O(1) | Input is already sorted |
| Sort, then use two pointers | O(n log n) | Depends on sort | Reordering is allowed and values are enough |

- **Brute force** — For each index `i`, start `j` at `i + 1`. This avoids reusing an element or checking a pair twice. At 100,000 elements, there are 4,999,950,000 possible pairs.
- **Hash map** — For each value `x`, look up `target - x` before storing `x` and its index. This handles duplicates such as `[3, 3]` correctly.
- **Sorting** — In `[8, 2, 5]`, the pair for 10 has original indices `(0, 1)`. After sorting to `[2, 5, 8]`, its positions are `(0, 2)`. To preserve indices, use a map or sort value-index pairs.

### 3. Why each move is safe

Start with `left = 0` and `right = n - 1`. While `left < right`, compare `a[left] + a[right]` with the target.

| Comparison | Action | Why it works |
|---|---|---|
| Sum < target | `++left` | Even the largest remaining partner is too small for the left value. Discard that left position. |
| Sum > target | `--right` | Even the smallest remaining partner is too large for the right value. Discard that right position. |
| Sum = target | Return the pair | The two positions are distinct and their values add up correctly. |

After every move, any possible solution still lies between the pointers. Each unsuccessful comparison removes one position, so there are at most **n − 1 comparisons** for a nonempty array.

### 4. Dry run

**Input** · `[1, 2, 4, 7, 11, 15]`  **Target** · `11`  
Bold values mark the current pointers. Indices start at zero.

| Step | Array | Left | Right | Sum | Decision |
|---|---|---:|---:|---|---|
| 1 | **1**, 2, 4, 7, 11, **15** | 0 | 5 | 16 | Too large. Drop 15 |
| 2 | **1**, 2, 4, 7, **11**, 15 | 0 | 4 | 12 | Too large. Drop 11 |
| 3 | **1**, 2, 4, **7**, 11, 15 | 0 | 3 | 8 | Too small. Drop 1 |
| 4 | 1, **2**, 4, **7**, 11, 15 | 1 | 3 | 9 | Too small. Drop 2 |
| 5 | 1, 2, **4**, **7**, 11, 15 | 2 | 3 | 11 | Return (4, 7) |

**Pause at step 3.** Why keep 7? It is too small with 1, but it can still work with a larger left value. Moving both pointers here would miss the answer.

### 5. C++17 implementation

The first function expects ascending input and leaves it unchanged. The second sorts the caller's array in place.

```cpp
#include <algorithm>
#include <optional>
#include <utility>
#include <vector>

using Pair = std::pair<int, int>;

std::optional<Pair> twoSumSorted(const std::vector<int>& a, long long target) {
    if (a.size() < 2) return std::nullopt;

    std::size_t left = 0, right = a.size() - 1;
    while (left < right) {
        // Promote before adding to avoid overflow with 32-bit int values.
        long long sum = static_cast<long long>(a[left]) + a[right];
        if (sum == target) return Pair{a[left], a[right]};

        if (sum < target) ++left;  // Discard the smallest candidate.
        else --right;              // Discard the largest candidate.
    }
    return std::nullopt;
}

std::optional<Pair> twoSumUnsorted(std::vector<int>& a, long long target) {
    std::sort(a.begin(), a.end());
    return twoSumSorted(a, target);
}
```

**Space reminder** — The scan uses O(1) extra space. Typical C++ `std::sort` implementations use O(log n) stack space. For a strict O(1) auxiliary-space requirement on mutable unsorted input, an iterative in-place heapsort followed by the scan works. Copying the array costs O(n) extra space.

### 6. Edge cases and common mistakes

| Input | Target | Expected | What it checks |
|---|---:|---|---|
| `[]` or `[5]` | 10 | No pair | Guard against fewer than two elements |
| `[3, 3]` | 6 | (3, 3) | Equal values at different indices are valid |
| `[-5, -2, 1, 8]` | 3 | (-5, 8) | Negative values work with sorted input |
| `[1, 2, 4]` | 4 | No pair | Using `left <= right` could incorrectly reuse 2 |
| `[3, 2, 4]` | 6 | (2, 4) | Sort first. A direct scan would discard 4 immediately |

### 7. Interview recall

Try answering aloud before opening each answer.

<details>
<summary>How would you explain your approach in 20 seconds?</summary>

I start with the smallest and largest values. If their sum is too small, the smallest value cannot work with any remaining partner, so I move left forward. If the sum is too large, I move right backward. Each step removes one candidate, so the sorted scan takes linear time and constant extra space.

</details>

<details>
<summary>Does using two pointers always halve the running time?</summary>

No. For sorted Two Sum, each move rules out every remaining pair involving one endpoint. That reduces the worst-case search from quadratic to linear time.

</details>

<details>
<summary>What changes if the interviewer asks for all unique value pairs?</summary>

After recording a match, move both pointers inward and skip repeated copies of the matched values. Count the output storage separately.

</details>


## 02 Fast and slow pointers

> **30-second revision**  
> Start both pointers at the head. Move slow **one link** and fast **two links**. Compare them **after moving**. If they meet at the same node, there is a cycle. If fast reaches the end, there is no cycle.  
> **Time** O(n) · **Extra space** O(1) · **Practice** LeetCode 141

### 1. How to recognize the pattern

Imagine two runners starting together. On a straight track, the faster runner pulls ahead and reaches the finish. On a circular track, the faster runner eventually laps the slower one.

In sorted Two Sum, the pointers start at opposite ends. Here, they start together and follow the **same path at different speeds**.

Ask yourself, **“Does each state have one predictable next state, and could I revisit a state?”** Floyd’s algorithm works when this path eventually ends or repeats.

| Problem | State to track | How to move |
|---|---|---|
| Linked List Cycle | Node identity | Follow the next link |
| Find the Duplicate Number | Array index | Use the value as the next index under the problem’s index constraints |
| Happy Number | Current number | Sum the squares of its digits. Reaching 1 means success |
| Recurring decimal | Remainder | Multiply by 10 and take the remainder after division. Zero means the decimal terminates |

A repeated digit or value alone can mislead you. Compare the **full state** that determines what happens next. In a graph with several outgoing edges, following just one path can miss other cycles.

### 2. Linked List Cycle · LeetCode 141

Given the head of a singly linked list, return whether following the next links ever brings you back to a node you have already visited.

| Approach | Method | Time | Extra space |
|---|---|---|---|
| Visited set | Store each node address. Stop when an address repeats or the list ends | O(n) average | O(n) |
| Floyd’s algorithm | Let the faster pointer catch the slower one | O(n) | O(1) |

Here, n is the number of distinct reachable nodes. A simple walk that only checks for the end can run forever on a cyclic list.

### 3. Algorithm and safety checks

1. Start both pointers at the head.
2. Check that fast exists and has a next node. If either check fails, return false.
3. Move slow one link and fast two links.
4. If both point to the same node, return true. Otherwise, repeat from step 2.

**Why check fast first?** C++ evaluates the left side of `&&` first. When fast is null, it skips the second check. This prevents an invalid access.

**Why check the next node too?** Fast needs to follow two links. The second link may lead to null, which is safe. Trying to read a link from a null pointer is unsafe.

### 4. Dry run

Node 5 links back to node 3. Each label identifies a distinct node.

```mermaid
flowchart LR
    A((1)) --> B((2)) --> C((3)) --> D((4)) --> E((5))
    E --> C
```

| Round | Slow moves one link | Fast moves two links | Result |
|---|---|---|---|
| Start | 1 | 1 | Skip the initial comparison |
| 1 | 1 → 2 | 1 → 2 → 3 | Different nodes |
| 2 | 2 → 3 | 3 → 4 → 5 | Different nodes |
| 3 | 3 → 4 | 5 → 3 → 4 | **Meet at 4. Return true** |

**What if we remove the link from 5 back to 3?** After round 2, fast is at node 5. It has no next node, so the algorithm returns false before round 3.

**Why can’t fast skip over slow forever?** Once both are in a cycle of length k, fast gains exactly one node per round relative to slow. Within k rounds, the gap must reach zero. Reaching the cycle and making at most one more lap together takes O(n) time.

### 5. C++17 implementation

<details>
<summary>Try explaining the steps first, then open the LeetCode solution</summary>

LeetCode supplies the ListNode definition.

```cpp
class Solution {
public:
    bool hasCycle(ListNode* head) {
        ListNode* slow = head;
        ListNode* fast = head;

        while (fast != nullptr && fast->next != nullptr) {
            slow = slow->next;
            fast = fast->next->next;

            // Compare node addresses after moving.
            if (slow == fast) return true;
        }
        return false;
    }
};
```

</details>

### 6. Edge cases and common mistakes

| Input | Expected | What to remember |
|---|---|---|
| Empty list | false | The first check fails safely |
| One node ending at null | false | Starting together proves nothing |
| One node pointing to itself | true | They meet after one round |
| Two separate nodes both holding 7, then null | false | Equal values can belong to different nodes |
| Two nodes pointing to each other | true | A cycle can start at the head |

### 7. Interview recall

<details>
<summary>How would you explain the solution in 20 seconds?</summary>

I start two pointers at the head. One moves one step and the other moves two. If there’s a loop, the faster pointer gains one step each round until they meet. If it reaches the end, there’s no loop. This takes linear time and constant extra space.

</details>

<details>
<summary>Is the first meeting node always the cycle entry?</summary>

No. In our example, they meet at 4, but the cycle starts at 3. To find the entry, reset one pointer to the head and leave the other at 4. Now move both one step at a time. Their positions go from (1, 4) to (2, 5) to (3, 3). Check for equality before each move in this phase.

</details>

<details>
<summary>How can the same speeds find the middle of a list?</summary>

On an acyclic list, slow travels half as far as fast. With both starting at the head and the same loop guard, slow finishes at the middle, or the second middle for an even number of nodes.

</details>


## 03 Remove duplicates from sorted arrays

**LeetCode 26** · Two pointers · Read and write · In-place update

> **30-second revision**  
> Equal values sit together in a sorted array. Keep the first value of each group. The reader checks every element. The writer advances only when a new group starts.  
> **Return** the number of kept values, k. Only the first k positions count.  
> **Time** O(n) · **Extra space** O(1)

### 1. How to recognize the pattern

Look for three clues together. The input is sorted, the task asks you to keep one copy of each value in order, and you must reuse the input array.

| Two-pointer problem | Where the pointers start | What makes them move? |
|---|---|---|
| Sorted Two Sum | Opposite ends | The sum determines which end to discard |
| Linked List Cycle | Both at the head | One follows one link and the other follows two |
| Remove Duplicates | Writer at 0, reader at 1 | Read every value and write only new ones |

**Why sorting matters** — In `[1, 1, 2, 2]`, a change from 1 to 2 starts a new group. In `[1, 2, 1]`, both changes look new, so the same rule would keep 1 twice. Sorting first can help only if changing the order is allowed.

### 2. What does “remove” mean?

Given a nondecreasing array, place each distinct value once at the front in its original order. Return the number of distinct values.

For `[1, 1, 2, 3]`, the algorithm returns **k = 3**.

| Index | 0 | 1 | 2 | 3 |
|---|---:|---:|---:|---:|
| Before | 1 | 1 | 2 | 3 |
| After | **1** | **2** | **3** | 3 |
| Checked? | Yes | Yes | Yes | Ignored |

The last 3 can stay. The caller reads only indices 0 through k − 1. The physical array length stays the same.

### 3. The Chief Minister and Officer analogy

Imagine a row of houses. Residents from the same community live next to each other. The goal is to reserve the front houses for one representative per community.

| Role | Variable | Job |
|---|---|---|
| Chief Minister | `cm` | Inspect each resident, starting at index 1 |
| Officer | `officer` | Mark the last allocated house, starting at index 0 |

The first resident already represents the first group. The **next free house** is always `officer + 1`.

1. If the array is empty, return 0.
2. Keep the first value. Set the Officer at index 0.
3. Starting at index 1, compare each value with its immediate predecessor.
4. If they match, skip the current value. Only the reader advances.
5. If they differ, copy the current value into the next free slot and advance the Officer.
6. Return `officer + 1`. This gives the count directly, so a separate counter is optional.

**Why overwriting is safe** — Before each inspection, the front section through the Officer contains exactly one copy of every group seen so far. The next free slot is either behind the reader or at the reader itself. A write can never destroy an unread value.

### 4. Dry run

**Input** · `[1, 1, 2, 3]`  
Bold values show the section already confirmed. The Officer column shows its position after each action.

| Reader | Comparison | Action | Officer | Array | Count |
|---|---|---|---:|---|---:|
| Start | — | Keep the first 1 | 0 | [**1**, 1, 2, 3] | 1 |
| 1 | 1 = 1 | Skip | 0 | [**1**, 1, 2, 3] | 1 |
| 2 | 2 ≠ 1 | Copy 2 to index 1 | 1 | [**1**, **2**, 2, 3] | 2 |
| 3 | 3 ≠ 2 | Copy 3 to index 2 | 2 | [**1**, **2**, **3**, 3] | 3 |

**Why copy instead of swap?** Try `[1, 1, 2, 2]`. Swapping the first 2 with the second 1 produces `[1, 2, 1, 2]`. The reader then compares the final 2 with the displaced 1 and incorrectly keeps another 2. Copying leaves the previous reader value intact.

### 5. C++17 implementation

<details>
<summary>Try explaining when each pointer moves, then reveal the solution</summary>

```cpp
#include <vector>

class Solution {
public:
    int removeDuplicates(std::vector<int>& nums) {
        if (nums.empty()) return 0;

        int officer = 0;  // Last position in the unique prefix
        for (int cm = 1; cm < static_cast<int>(nums.size()); ++cm) {
            if (nums[cm] == nums[cm - 1]) continue;

            nums[officer + 1] = nums[cm];
            ++officer;
        }
        return officer + 1;
    }
};
```

Another valid comparison is `nums[cm] == nums[officer]`. It checks the current value against the last value kept. Both comparisons work here because the input is sorted and the algorithm copies each new value.

</details>

### 6. Complexity and edge cases

| Approach | Time | Extra space | Main trade-off |
|---|---|---|---|
| Build a separate array, then copy back | O(n) | O(n) worst case | Easy to follow but stores another copy |
| Track seen values in a hash set while scanning | O(n) average | O(n) worst case | Can handle unsorted input while preserving first appearances |
| Read and write in place | O(n) | O(1) | Uses adjacent groups in sorted input |

For a nonempty array, the reader makes exactly **n − 1 comparisons**. O(1) extra space means a fixed number of variables regardless of input size. If sorting is required and permitted, O(n log n) sorting plus O(n) scanning gives O(n log n) overall. Extra space then depends on the sort.

| Input | Return k | First k values |
|---|---:|---|
| `[]` | 0 | `[]` |
| `[7]` | 1 | `[7]` |
| `[4, 4, 4]` | 1 | `[4]` |
| `[1, 2, 3]` | 3 | `[1, 2, 3]` |
| `[-2, -2, 0, 0, 5]` | 3 | `[-2, 0, 5]` |

### 7. Interview recall

<details>
<summary>How would you explain your approach in 20 seconds?</summary>

Since the array is sorted, duplicates are next to each other. I keep the first value and scan from the second one. Whenever the value changes, I copy it into the next free position. I return the number of values kept. It takes one pass and constant extra space.

</details>

<details>
<summary>Why add one to the Officer’s index?</summary>

Indices start at zero. If the last kept value is at index 2, the kept positions are 0, 1 and 2. That makes three values.

</details>

<details>
<summary>Self-test — What changes if each value can appear at most twice?</summary>

Track the count k of values kept so far. Keep the first two values if present. After that, accept a value only if it differs from the kept value at index k − 2. In sorted order, a match means you already kept two copies.

</details>


## 04 Squares of a sorted array

**LeetCode 977** · Two pointers · Merging sorted arrays

> **30-second revision**  
> The number farthest from zero has the largest square. In a sorted array, that number must be at one of the two ends. Compare both squares, put the larger one in the last free slot, and move only the pointer you used.  
> **O(n) time** · **O(1) working space** plus the **O(n) result**

### 1. Why does squaring break the order?

Return a new array containing every square in nondecreasing order. Keep duplicates.

| Stage | Values |
|---|---|
| Sorted input | `[-4, -1, 0, 3, 10]` |
| Square in place, keeping positions | `[16, 1, 0, 9, 100]` |
| Required result | `[0, 1, 9, 16, 100]` |

Although −4 is smaller than 3, it is farther from zero. Its square is 16, which is larger than 9. As you move toward zero from the negative side, squares decrease. Moving away from zero on the nonnegative side, squares increase.

**Baseline** — Square each number in O(n), then sort the squares in O(n log n). Sorting dominates. Can we reuse the order already present in the input?

### 2. The lesson’s approach · Split, reverse and merge

First recall how to merge two sorted arrays. With `[1, 3, 5]` and `[2, 4, 6]`, compare the first unused values. Take 1, then compare 3 with 2 and take 2. Keep advancing only the side you select. When one side runs out, copy the rest of the other side.

Each value is written once, so merging arrays of lengths n and m takes **O(n + m)** time.

#### Find the two sorted groups

| Group | Original | Squared | Ready to merge |
|---|---|---|---|
| Negative | `[-4, -1]` | `[16, 1]` | Reverse to get `[1, 16]` |
| Nonnegative | `[0, 3, 10]` | `[0, 9, 100]` | Keep `[0, 9, 100]` |

#### Dry run · Fill from the front

| Negative side | Nonnegative side | Take | Result so far |
|---:|---:|---:|---|
| 1 | 0 | 0 | `[0]` |
| 1 | 9 | 1 | `[0, 1]` |
| 16 | 9 | 9 | `[0, 1, 9]` |
| 16 | 100 | 16 | `[0, 1, 9, 16]` |
| Empty | 100 | 100 | `[0, 1, 9, 16, 100]` |

If either group starts empty, the leftover step copies the entire other group. No special case is needed.

### 3. A shorter approach · Compare the ends

**Why start with the largest square?** The smallest square might be anywhere near the middle. The largest square is always at an endpoint because every remaining number lies between the two endpoints.

1. Set `left = 0`, `right = n - 1` and `write = n - 1`.
2. While `left <= right`, compare the squares at both ends.
3. Write the larger square at `result[write]`. On a tie, choose either side.
4. Move only the chosen pointer inward and decrease `write` by one.

After each step, all positions to the right of `write` already contain their final values.

#### Dry run · Fill from the back

| Step | Left square | Right square | Choice | Result |
|---|---:|---:|---|---|
| 1 | (−4)² = 16 | 10² = 100 | Right | `[_, _, _, _, 100]` |
| 2 | (−4)² = 16 | 3² = 9 | Left | `[_, _, _, 16, 100]` |
| 3 | (−1)² = 1 | 3² = 9 | Right | `[_, _, 9, 16, 100]` |
| 4 | (−1)² = 1 | 0² = 0 | Left | `[_, 1, 9, 16, 100]` |
| 5 | 0² = 0 | 0² = 0 | Same index | `[0, 1, 9, 16, 100]` |

**Remember the last element.** Sorted Two Sum uses `left < right` because a pair needs two distinct positions. Here, one remaining element still needs to be squared. Use `left <= right`.

### 4. C++17 implementations

<details>
<summary>Split, reverse and merge</summary>

```cpp
#include <algorithm>
#include <vector>

std::vector<int> splitAndMerge(const std::vector<int>& nums) {
    std::vector<int> neg, pos, result;
    for (int x : nums) {
        if (x < 0) neg.push_back(x * x);
        else pos.push_back(x * x);
    }
    std::reverse(neg.begin(), neg.end());
    result.reserve(nums.size());

    std::size_t i = 0, j = 0;
    while (i < neg.size() && j < pos.size()) {
        if (neg[i] <= pos[j]) result.push_back(neg[i++]);
        else result.push_back(pos[j++]);
    }
    while (i < neg.size()) result.push_back(neg[i++]);
    while (j < pos.size()) result.push_back(pos[j++]);
    return result;
}
```

</details>

<details>
<summary>Opposite ends · LeetCode solution</summary>

```cpp
#include <vector>

class Solution {
public:
    std::vector<int> sortedSquares(std::vector<int>& nums) {
        int n = static_cast<int>(nums.size());
        std::vector<int> result(n);
        int left = 0, right = n - 1, write = n - 1;

        while (left <= right) {
            int a = nums[left] * nums[left];
            int b = nums[right] * nums[right];
            if (a > b) {
                result[write] = a;
                ++left;
            } else {
                result[write] = b;
                --right;
            }
            --write;
        }
        return result;
    }
};
```

</details>

Both versions assume the squares fit in an int. For larger 32-bit input values, use `1LL * x * x` to widen the multiplication and store squares in a `long long` result.

### 5. Complexity comparison

All three approaches return a new array of length n. The working space column excludes that result.

| Approach | Time | Working space |
|---|---|---|
| Square and sort the result | O(n log n) | Depends on the sorting algorithm |
| Split, reverse and merge | O(n) | O(n) for the two groups |
| Compare ends and fill backward | O(n) | O(1) for indices and squares |

The last approach writes exactly n values. Any solution that returns all n squares has to write n values, so linear time is optimal.

### 6. Edge cases and common mistakes

| Input | Expected output | What to check |
|---|---|---|
| `[1, 2, 5]` | `[1, 4, 25]` | Nonnegative input keeps its order |
| `[-5, -2, -1]` | `[1, 4, 25]` | Negative input reverses its order |
| `[-3, 3]` | `[9, 9]` | Keep both equal squares |
| `[-2, 0, 0, 1]` | `[0, 0, 1, 4]` | Preserve repeated zeros |
| `[-7]` | `[49]` | Process the final position |

Avoid writing directly into the input when filling from the back. For `[-5, 2, 3]`, writing 25 over 3 would destroy the 3 before you square it.

### 7. Interview recall and quick quiz

**How would you explain this in 20 seconds?**

The input is sorted, so the value farthest from zero must be at one of the ends. I compare the two squares, put the larger one at the back of the result and move that pointer inward. Each step fills one position, so the whole scan takes linear time.

<details>
<summary>1. For [-7, -3, 2, 3, 11], which two squares do you write first?</summary>

121 goes in the last slot. Then compare 49 with 9 and place 49 in the second-last slot. The final array is `[4, 9, 9, 49, 121]`.

</details>

<details>
<summary>2. Why can’t we move both pointers on a tie?</summary>

If you write only one square and move both pointers, you lose a value. For `[-3, 3]`, you need two copies of 9.

</details>

<details>
<summary>3. Can the forward merge avoid copying and reversing the negative group?</summary>

Yes. Find the first nonnegative number. Start one reader immediately to its left and move backward through the negatives. Start the other at the first nonnegative number and move forward. Merge the smaller squares first.

</details>


## 05 Time complexity and input constraints

**DSA foundations** · Input constraints · Loop analysis · Time Limit Exceeded (TLE)

> **30-second revision**  
> Identify what n measures. Count how often the expensive work runs. Add costs for consecutive sections. For nested loops, count all inner iterations. Drop constant factors and lower-order terms. Check the estimate against the largest allowed input and the total across test cases.

### 1. What does Big O tell you?

Big O gives an upper bound on how work grows as input size increases. For coding interviews, aim for a tight bound and say whether you are discussing worst-case or average performance.

**O(1) means a bounded amount of work.** An expression can use n and still take constant time. The important question is whether the amount of work grows with n.

| Operation | Time | Reason |
|---|---|---|
| Assign a value or compute `n + 1` | O(1) | One fixed-width arithmetic operation or assignment |
| Read `a[n - 1]` from a nonempty array | O(1) | Direct access to one position |
| Print a fixed greeting | O(1) relative to n | The amount of text stays fixed |
| Print a string of length n | O(n) | The output grows with n |
| Scan n array elements | O(n) | Each element is visited once |

### 2. Use constraints before choosing an algorithm

**TLE** means the program exceeded the judge’s time allowance. The lesson’s **10⁸ simple operations per second** is a rough planning estimate for cheap operations in fast compiled code. Judges and languages have different timing conditions. Input, output, allocation and memory access can all change the actual runtime.

Use the numbers below to compare growth rates. They are estimates of work, not exact instruction counts or guarantees.

| Maximum n | Compare the work | What to consider |
|---:|---|---|
| 10 | 2¹⁰ = 1,024 subsets and 10! = 3,628,800 permutations | Backtracking may work. Include the cost of processing each result |
| 20 | 2²⁰ = 1,048,576 subsets | Subset enumeration or bitmask DP if each state is cheap |
| 1,000 | n² = 10⁶ and n³ = 10⁹ | A quadratic approach is often reasonable. Reconsider cubic work |
| 100,000 | n log₂ n ≈ 1.66 million and n² = 10 billion | Look for sorting, a linear scan or two pointers |
| 100,000,000 | One full scan visits 10⁸ elements | Even a scan may be costly. Check input size, memory and time |
| 1,000,000,000 | log₂ n ≈ 30 and √n ≈ 31,623 | For a numeric bound, consider binary search, arithmetic or a square-root method |

**Check what the number represents.** An array of 100,000 values, each at most 10⁹, still takes 100,000 visits to scan. The largest allowed value and the array length are different constraints.

**Count all test cases.** If 100 cases each contain 1,000 elements, a full quadratic loop does 100 × 1,000² = 100 million iterations in total. Check whether the problem also caps the sum of all input lengths.

### 3. Simplify with the dominant term

Add the work of sequential sections first. Then keep the fastest-growing term when the costs depend on the same input size.

| Work before simplification | Final bound | Why |
|---|---|---|
| 4 fixed operations | O(1) | Fixed amount of work |
| n − 1 | O(n) | Dropping one iteration does not change growth |
| n + n | O(n) | Two passes give 2n visits |
| n² + n + 100 | O(n²) | The quadratic term dominates |
| 1 + n + n log n | O(n log n) | Sorting dominates the scan |
| n + m | O(n + m) | Keep both independent input lengths |

**Growth order for large n**

O(1) < O(log n) < O(√n) < O(n) < O(n log n) < O(n²) < O(n³) < O(2ⁿ) < O(n!)

A single small input can mislead you. At n = 4, 100n is larger than n². At n = 1,000, n² is larger. Compare how the expressions grow as n increases.

### 4. How to count loops

Assume each visit does constant work and n is positive.

| Pattern | Number of visits | Time |
|---|---:|---|
| Indices 0 through n − 1 inclusive | n | O(n) |
| Indices 1 through n − 1 inclusive | n − 1 | O(n) |
| Visit every second element | ⌈n / 2⌉ | O(n) |
| Start at n and repeatedly halve until zero | ⌊log₂ n⌋ + 1 | O(log n) |
| Two consecutive scans of n items | 2n | O(n) |
| Outer loop n times, inner loop 5 times | 5n | O(n) |
| Outer loop n times, inner loop m times | nm | O(nm) |
| Three nested loops of n visits each | n³ | O(n³) |

#### Worked example A · All distinct pairs

For each index i, start j at i + 1. With n = 5, the inner loop runs 4, 3, 2, 1 and 0 times.

| i | Values of j | Pair count |
|---:|---|---:|
| 0 | 1, 2, 3, 4 | 4 |
| 1 | 2, 3, 4 | 3 |
| 2 | 3, 4 | 2 |
| 3 | 4 | 1 |
| 4 | None | 0 |

Total pairs = n(n − 1) / 2. For five elements that gives 10 pairs. The leading term is n²/2, so the time is **O(n²)**.

#### Worked example B · A nested loop that takes linear time

Imagine a sliding window. The right pointer advances n times. An inner loop moves the left pointer forward whenever the window needs to shrink. The left pointer never resets, so it can advance at most n times across the entire run.

Total pointer advances ≤ 2n. With constant work per move, the time is **O(n)**.

#### Worked example C · Mixed sections

| Section | Work | Time |
|---|---|---|
| Initialize a counter | Fixed | O(1) |
| Scan the array | n visits | O(n) |
| Sort the array | Comparison sort with an n log n bound | O(n log n) |

Total time = O(1 + n + n log n) = **O(n log n)**.

### 5. Connect this to earlier lessons

| Problem | Key observation | Time |
|---|---|---|
| Sorted Two Sum | Each comparison eliminates one endpoint or finds the pair | O(n) |
| Floyd’s cycle detection | After both pointers enter the cycle, they meet within one cycle length | O(n) |
| Remove Duplicates | The reader compares adjacent values n − 1 times for nonempty input | O(n) |
| Sorted Squares | Each comparison fills one output position | O(n) |
| 3Sum | Each fixed index starts a fresh linear search over the remaining suffix | O(n²) |

**Key question** — Does the inner pointer restart for each outer iteration? In 3Sum it does. In the sliding-window example it keeps moving forward. That difference changes the total work.

### 6. Interview recall

Try answering aloud before opening each answer.

<details>
<summary>Why would you avoid checking every pair when n = 100,000?</summary>

There are 4,999,950,000 distinct index pairs. If the problem allows sorting and a two-pointer scan, I can reduce the work to O(n log n). With sorted input, the scan alone takes O(n).

</details>

<details>
<summary>Does a single loop always take O(n)?</summary>

No. A loop that halves the remaining size each time has O(log n) iterations. A loop that copies n items on each of n iterations takes O(n²) time.

</details>

<details>
<summary>What if I sort once and then run binary search for each of n elements?</summary>

The sort takes O(n log n). The n searches together take O(n log n). Adding both sections still gives O(n log n).

</details>

<details>
<summary>Can an O(n) solution still exceed the time limit?</summary>

Yes. Check the total input size, the work per iteration, repeated allocations, input and output costs, and whether every loop makes progress.

</details>

**Before submitting** · Check the maximum input, total across cases, worst-case loop visits, hidden work inside each visit and memory usage.


## 06 3Sum and 3Sum Closest

**LeetCode 15 and 16** · Sorting · Two pointers · Duplicate handling

> **30-second revision**  
> Sort the array. Fix one value and solve sorted Two Sum on the remaining suffix. For 3Sum, record unique matches. For 3Sum Closest, track the best sum at every step.  
> **Time** O(n²) · **Pointer scan space** O(1) beyond sorting and output

### 1. Turn three unknowns into two

**3Sum** asks for all unique value triplets that add up to zero. Use three different indices. Values may repeat if they come from different positions.

If the fixed value is −1, the other two numbers must add up to 1. Both (−1, 2) and (0, 1) work.

$$
a[i] + a[left] + a[right] = 0
$$

$$
a[left] + a[right] = -a[i]
$$

For any target T, the same reasoning gives a pair target of T − a[i].

### 2. Pointer placement and movement

1. Sort in ascending order. Fewer than three elements means no triplets.
2. Fix index i from 0 through n − 3. This leaves two positions available.
3. Skip i if it has the same value as the previous fixed index.
4. Set `left = i + 1` and `right = n - 1`. Keep searching while `left < right`.

| Three-number sum | Action | Reason |
|---|---|---|
| Below zero | Move left forward | Even the largest remaining partner is too small for this left value |
| Above zero | Move right backward | Even the smallest remaining partner is too large for this right value |
| Exactly zero | Save the triplet, move both inward and skip repeated values | The same pair of values would repeat the answer |

**Early stop for zero-sum only** — Once the fixed value is positive, every remaining value is positive. Stop the outer loop. Keep zero as a possible fixed value because `[0, 0, 0]` is valid.

### 3. Dry run · 3Sum

**Input** `[-1, 0, 1, 2, -1, -4]`  
**Sorted** `[-4, -1, -1, 0, 1, 2]`

The table shows values at the pointers. Indices start at zero.

| Fixed index | Fixed value | Left value | Right value | Sum | Decision |
|---:|---:|---:|---:|---:|---|
| 0 | −4 | −1 | 2 | −3 | Advance left |
| 0 | −4 | −1 | 2 | −3 | Advance left again |
| 0 | −4 | 0 | 2 | −2 | Advance left |
| 0 | −4 | 1 | 2 | −1 | Pointers meet after moving left |
| 1 | −1 | −1 | 2 | 0 | Save `[-1, -1, 2]` and move both |
| 1 | −1 | 0 | 1 | 0 | Save `[-1, 0, 1]` and move both |
| 2 | −1 | — | — | — | Skip repeated fixed value |
| 3 | 0 | 1 | 2 | 3 | Move right, ending this search |

**Answer** · `[[-1, -1, 2], [-1, 0, 1]]`

### 4. Where duplicates cause mistakes

**Keep repeated input values.** Removing duplicates before searching would destroy the valid answer `[-1, -1, 2]`.

- **Before each search**, skip a repeated fixed value. The earlier copy already searched a larger suffix.
- **After a match**, move both pointers once. Skip left values equal to the value just used on the left, and do the same on the right. Check that the pointers are still apart before each comparison.

Try `[-2, 0, 0, 2, 2]`. The first match uses the outer 0 and 2. Moving both pointers exposes another 0 and 2. Skipping repeated values prevents a second copy of `[-2, 0, 2]`.

### 5. 3Sum Closest

Return the **sum** of three values closest to the target. Assume at least three elements.

1. Sort and initialize the best sum with the first three values. This guarantees a real candidate.
2. For every triplet examined, compare its absolute distance from the target with the best distance so far.
3. Update the best sum when the distance shrinks. If the sum equals the target, return immediately.
4. Move left forward for a low sum or right backward for a high sum.

**Why the move is safe** — If the sum is below the target, keeping the left value and reducing the right value can only make the sum smaller or equal. You already recorded the best possibility for that left value. The reverse reasoning applies above the target.

#### Dry run · Target = 1

Sorted input `[-4, -1, 1, 2]`. The first three values give an initial best sum of −4.

| Triplet | Sum | Absolute distance | Best sum | Move |
|---|---:|---:|---:|---|
| −4, −1, 2 | −3 | 4 | −3 | Left forward |
| −4, 1, 2 | −1 | 2 | −1 | Left forward |
| −1, 1, 2 | 2 | 1 | 2 | Right backward |

**Return 2.** The distance is 1, but the requested result is the sum.

| Decision | 3Sum | 3Sum Closest |
|---|---|---|
| What to return | All unique zero-sum triplets | One closest sum |
| When to update | On an exact match | Whenever the distance improves |
| Exact match | Record it and continue | Return immediately |
| Duplicate skipping | Needed to keep output unique without a set | Optional for correctness |

### 6. C++17 implementations

<details>
<summary>Reveal both solutions after trying the dry runs</summary>

Both functions sort the input in place. They use 64-bit arithmetic for sums of 32-bit inputs. For equally close sums, the second function keeps the first one found.

```cpp
#include <algorithm>
#include <cstdlib>
#include <vector>
using std::vector;

vector<vector<int>> threeSum(vector<int>& a) {
    std::sort(a.begin(), a.end());
    int n = static_cast<int>(a.size());
    vector<vector<int>> result;
    for (int i = 0; i < n - 2; ++i) {
        if (a[i] > 0) break;
        if (i > 0 && a[i] == a[i - 1]) continue;
        int left = i + 1, right = n - 1;
        while (left < right) {
            long long sum = 0LL + a[i] + a[left] + a[right];
            if (sum < 0) ++left;
            else if (sum > 0) --right;
            else {
                result.push_back({a[i], a[left], a[right]});
                ++left;
                --right;
                while (left < right && a[left] == a[left - 1]) ++left;
                while (left < right && a[right] == a[right + 1]) --right;
            }
        }
    }
    return result;
}

// Requires at least three elements.
long long threeSumClosest(vector<int>& a, int target) {
    std::sort(a.begin(), a.end());
    int n = static_cast<int>(a.size());
    long long best = 0LL + a[0] + a[1] + a[2];
    for (int i = 0; i < n - 2; ++i) {
        int left = i + 1, right = n - 1;
        while (left < right) {
            long long sum = 0LL + a[i] + a[left] + a[right];
            if (std::abs(sum - target) < std::abs(best - target))
                best = sum;
            if (sum == target) return sum;
            if (sum < target) ++left;
            else --right;
        }
    }
    return best;
}
```

</details>

### 7. Complexity and interview recall

Three nested loops check n(n − 1)(n − 2)/6 index combinations, giving O(n³) time before any output deduplication. With sorting, each fixed index starts one linear scan. O(n log n) + O(n²) gives **O(n²)** overall.

The scan uses O(1) extra space. Typical C++ sorting implementations use O(log n) stack space. Returning k triplets takes O(k) output space. Closest returns one number.

<details>
<summary>Why do duplicate-skipping loops not make the solution cubic?</summary>

For each fixed index, the pointers only move inward. Every skipped position counts toward the same linear scan.

</details>

<details>
<summary>What should [0, 0, 0, 0] return for 3Sum?</summary>

Exactly one triplet, `[[0, 0, 0]]`. Multiple index combinations give the same three values.

</details>

<details>
<summary>Can we stop at a positive fixed value for 3Sum Closest?</summary>

No. With `[1, 2, 3, 4]` and target 9, the exact match is `[2, 3, 4]`. The zero-sum shortcut would miss it.

</details>


## 07 3Sum Smaller and Sort Colors

**LeetCode 259 and 75** · Counting triplets · Dutch National Flag · Pattern recognition

> **30-second revision**
>
> - **3Sum Smaller** — Fix one value in a sorted array. If the sum is below the target, add `right - left` and advance left. Otherwise, decrease right.
> - **Sort Colors** — Send 0 to the front, keep 1 in the middle and send 2 to the back. After sending a 2 back, inspect the same position again.

### 1. 3Sum Smaller · Count index triplets

Count the choices of three different indices i < j < k whose values add up to **strictly less than** the target. Return a count. Sorting changes index positions but preserves the number of ways to pick three elements.

| Question | 3Sum from lesson 06 | 3Sum Smaller |
|---|---|---|
| What counts? | Unique value triplets summing to zero | Index triplets below the target |
| What happens on success? | Save one triplet, move both pointers and skip duplicates | Add a group of triplets and advance only left |
| What about repeated values? | Avoid duplicate outputs | Keep every index choice if repeats are allowed |

#### Why add right − left?

Take `[-2, 0, 1, 3]` with target `2`. Fix −2 and point left at 0. Even the largest available third value, 3, works because −2 + 0 + 3 = 1 < 2.

| Third index | Third value | Triplet | Sum |
|---:|---:|---|---:|
| 2 | 1 | `[-2, 0, 1]` | −1 |
| 3 | 3 | `[-2, 0, 3]` | 1 |

The third index can be any position from `left + 1` through `right`. That gives **right − left** choices. Adding one would miss a triplet. Adding an extra one would reuse the left index.

#### Pointer rules

Sort the array. For each fixed index i from 0 through n − 3, start with `left = i + 1` and `right = n - 1`. Continue while `left < right`.

| Current sum | Action | Why it is safe |
|---|---|---|
| Below target | Add `right - left`, then advance left | Every remaining third value works for this left position |
| Equal to or above target | Decrease right | Even the smallest remaining left value cannot make this right position work |

#### Dry run

The pointer columns show **indices**. The sum column uses the values at those indices.

| i | left | right | Sum | Decision | Total |
|---:|---:|---:|---|---|---:|
| 0 | 1 | 3 | −2 + 0 + 3 = 1 | Add 3 − 1 = 2, advance left | 2 |
| 0 | 2 | 3 | −2 + 1 + 3 = 2 | Equal to target, decrease right | 2 |
| 1 | 2 | 3 | 0 + 1 + 3 = 4 | Too large, decrease right | 2 |

**Answer · 2**. Each group takes O(1) to count. The pointers scan a suffix for each fixed index, so the full search takes O(n²).

### 2. Sort Colors · Dutch National Flag

Rearrange an array containing only 0, 1 and 2 in place. Think of a teacher arranging a line into three groups. The teacher inspects the first unclassified person and sends them to the correct group.

#### Four regions, three pointers

Initialize `low = 0`, `mid = 0` and `high = n - 1`. Initially, every position is unexamined.

| Region | Inclusive indices | What we know |
|---|---|---|
| Front | 0 through low − 1 | All 0s |
| Middle | low through mid − 1 | All 1s |
| Unexamined | mid through high | Any of the three values |
| Back | high + 1 through n − 1 | All 2s |

Continue while **mid ≤ high**. Equality means one item still needs inspection.

| Value at mid | Action | Pointer movement |
|---:|---|---|
| 0 | Swap with low | Advance low and mid |
| 1 | Leave it in place | Advance mid |
| 2 | Swap with high | Decrease high only |

**Why can mid advance after a 0?** If low is behind mid, the value coming from low is a known 1. If low equals mid, the 0 swaps with itself. Both cases are settled.

**Why must mid stay after a 2?** The value coming from high was unexamined. Try `[1, 2, 0]`. After the swap, the array is `[1, 0, 2]`. Advancing mid now would skip the 0 and leave the array unsorted.

#### Dry run

Input `[2, 0, 2, 1, 1, 0]`. Each row shows the pointers **after** the action.

| Step | Action | Array | low | mid | high |
|---:|---|---|---:|---:|---:|
| 0 | Initialize | `[2, 0, 2, 1, 1, 0]` | 0 | 0 | 5 |
| 1 | Send 2 back | `[0, 0, 2, 1, 1, 2]` | 0 | 0 | 4 |
| 2 | Inspect the incoming 0 | `[0, 0, 2, 1, 1, 2]` | 1 | 1 | 4 |
| 3 | Keep the next 0 in front | `[0, 0, 2, 1, 1, 2]` | 2 | 2 | 4 |
| 4 | Send 2 back | `[0, 0, 1, 1, 2, 2]` | 2 | 2 | 3 |
| 5 | Inspect the incoming 1 | `[0, 0, 1, 1, 2, 2]` | 2 | 3 | 3 |
| 6 | Inspect the last 1 | `[0, 0, 1, 1, 2, 2]` | 2 | 4 | 3 |

**Why one pass?** Every iteration shrinks the unexamined region by exactly one. Either mid advances or high retreats. Even when mid stays still, the algorithm makes progress.

### 3. Complexity comparison

| Problem and approach | Time | Extra space |
|---|---|---|
| Check every index triplet | O(n³) | O(1) |
| Sort and count groups | O(n²) | O(1) for the scan, plus sorting space |
| Sort Colors with three lists | O(n) | O(n) |
| Count frequencies, then rewrite | O(n), two passes | O(1) |
| Dutch National Flag | O(n), one pass | O(1) |

Typical C++ implementations of std::sort use O(log n) stack space. Both implementations below modify the input.

### 4. C++17 implementations

<details>
<summary>Reveal the solutions after tracing both examples</summary>

```cpp
#include <algorithm>
#include <vector>

long long threeSumSmaller(std::vector<int>& a, int target) {
    std::sort(a.begin(), a.end());
    int n = static_cast<int>(a.size());
    long long count = 0;
    for (int i = 0; i < n - 2; ++i) {
        int left = i + 1, right = n - 1;
        while (left < right) {
            long long sum = 0LL + a[i] + a[left] + a[right];
            if (sum < target) {
                count += right - left;
                ++left;
            } else {
                --right;
            }
        }
    }
    return count;
}

// Input contains only 0, 1 and 2.
void sortColors(std::vector<int>& a) {
    int low = 0, mid = 0, high = static_cast<int>(a.size()) - 1;
    while (mid <= high) {
        if (a[mid] == 0) {
            std::swap(a[low], a[mid]);
            ++low;
            ++mid;
        } else if (a[mid] == 1) {
            ++mid;
        } else {
            std::swap(a[mid], a[high]);
            --high;  // Inspect the incoming value at mid next.
        }
    }
}
```

</details>

### 5. Which pointer strategy fits?

| Problem clue | Strategy | Example |
|---|---|---|
| Sorted values let you rule out an endpoint | Move inward from opposite ends | Sorted Two Sum, 3Sum Smaller |
| Keep selected values in their original order | Move a reader and writer forward | Remove Duplicates, Move Zeroes |
| Repeatedly follow the same next link | Move slow and fast at different speeds | Linked List Cycle |
| Maintain a contiguous range as it grows or shrinks | Sliding window | Longest substring without repeating characters |
| Group three categories in place | Maintain three boundaries | Sort Colors |

Before sorting, check whether you need the original positions or contiguous ranges. Before moving a pointer, explain what that move safely rules out or finishes.

### 6. Quick interview quiz

<details>
<summary>How many triplets in [0, 0, 0, 0] have a sum below 1?</summary>

Four. Each choice of three indices counts. With target 0 the answer becomes zero because the comparison is strict. Fewer than three elements always gives zero.

</details>

<details>
<summary>Why does 3Sum Smaller use left &lt; right while Sort Colors uses mid &lt;= high?</summary>

A triplet needs two distinct positions after the fixed index. In Sort Colors, a single remaining position still needs classification.

</details>

<details>
<summary>What happens when every color is 2?</summary>

Mid stays at 0 while high moves backward each time. After n steps, the unknown region is empty. An empty input takes no steps.

</details>

## 08 Strings and symmetry

**Question to ask** — Which two characters must correspond in a correct answer?

### Reverse, filter or compare

To reverse a character array, swap its outer characters and move inward. To check a palindrome, compare instead of swapping. For a phrase, skip punctuation independently on each side and normalize case. In both tasks, the middle character is already settled. An empty sequence or a single character passes.

For `"A man, a plan, a canal: Panama"`, the first useful pair is A and a. After matching them, skip the space on the left before comparing m and m. Each character is examined a bounded number of times. This gives O(n) time with O(1) working space for ASCII input.

### Valid Palindrome II · At most one deletion

When characters match, keep them. For a range of length at least three, if the suffix after deleting the first character is a palindrome, its interior is also a palindrome, so deleting the character just inside the left endpoint works too.

At the first mismatch, deleting an interior character cannot fix the two endpoints. Try both possibilities **once**. Always skipping the left character fails on `"abcbea"`. Removing e gives `"abcba"` while removing the first b fails.

| Input | First mismatch | Skip left | Skip right | Answer |
|---|---|---|---|---|
| `abca` | b vs c | c | b | true |
| `abcbea` | b vs e | cbe | bcb | true |
| `abc` | a vs c | bc | ab | false |

<details>
<summary>C++17 · Range checks without allocating substrings</summary>

```cpp
bool exactPalindrome(const string& s, int l, int r) {
    while (l < r) {
        if (s[l] != s[r]) return false;
        ++l;
        --r;
    }
    return true;
}

bool oneDeletion(const string& s) {
    int l = 0, r = int(s.size()) - 1;
    while (l < r && s[l] == s[r]) { ++l; --r; }
    return l >= r || exactPalindrome(s, l + 1, r)
                  || exactPalindrome(s, l, r - 1);
}
```

</details>

There are at most two extra linear scans, so time remains O(n) and space O(1). With many deletions the branches can multiply. Consider dynamic programming over substring boundaries.

### Is Subsequence · Different speeds, different strings

Can `"ace"` be obtained by deleting letters from `"abcde"` without reordering? Track the next needed character of the pattern. Scan the text once. Advance the pattern pointer only on a match. Taking the earliest possible match leaves the largest remaining suffix for later characters. A substring would require adjacent matches.

### Backspace String Compare · Read backward

In `"ab#c"` and `"ad#c"`, both erased letters disappear. Reading backward lets you count pending deletions before you see the letters they erase. Each string needs its own cursor. A leftover deletion at the start has no effect.

<details>
<summary>C++17 · Subsequence and backspaces</summary>

```cpp
bool subsequence(const string& pattern, const string& text) {
    size_t i = 0;
    for (char c : text)
        if (i < pattern.size() && c == pattern[i]) ++i;
    return i == pattern.size();
}

int visible(const string& s, int i) {
    int skip = 0;
    while (i >= 0) {
        if (s[i] == '#') ++skip;
        else if (skip > 0) --skip;
        else break;
        --i;
    }
    return i;
}

bool sameAfterEdits(const string& a, const string& b) {
    int i = int(a.size()) - 1, j = int(b.size()) - 1;
    while (true) {
        i = visible(a, i);
        j = visible(b, j);
        if (i < 0 || j < 0) return i == j;
        if (a[i] != b[j]) return false;
        --i;
        --j;
    }
}
```

</details>

Both problems use O(n + m) time and O(1) extra space. Even though `visible` has a loop, each cursor moves only backward across the whole run.

## 09 Writing in place and merging

### One reusable rule for stable filtering

Let `w` be the **next free position**, unlike the Officer in chapter 03 who marks the last occupied position. Before reading index r, positions [0, w) hold exactly the accepted values from [0, r) in their original order. Since w ≤ r, writing is safe.

| Task | Accept a value x when | Finish |
|---|---|---|
| Remove Element | x differs from the banned value | Return w |
| Move Zeroes | x is nonzero | Fill the remaining positions with zeros |
| Keep one copy in sorted data | w is zero or x differs from a[w−1] | Return w |
| Keep at most k copies in sorted data | w < k or x differs from a[w−k], for positive k | Return w |

For `[1,1,1,2,2,3]` and k = 2, the first two 1s are accepted. At the third 1, compare it with the kept value two positions back. They match, so the quota is full. The final prefix is `[1,1,2,2,3]`. Compare against **kept** positions because skipped values may have changed the gap.

<details>
<summary>C++17 · Stable zero movement and a general duplicate limit</summary>

```cpp
void moveZeros(vector<int>& a) {
    int w = 0;
    for (int x : a) if (x != 0) a[w++] = x;
    fill(a.begin() + w, a.end(), 0);
}

int keepAtMost(vector<int>& a, int k) {
    if (k <= 0) return 0;
    int w = 0;
    for (int x : a)
        if (w < k || a[w-k] != x) a[w++] = x;
    return w;
}
```

</details>

Both take O(n) time and O(1) extra space. Swapping zeros with the last element can reverse nonzero values. Try `[0,1,2]`.

### Merge Sorted Array · Fill spare space from behind

Array A already has m valid entries and n spare slots. B has n sorted entries. Writing the smallest value at the front could overwrite unread input. Instead, pick the larger last value and write backward.

| A initially [1,4,7,_,_,_] and B [2,3,6] | Choice | A after writing |
|---|---|---|
| 7 vs 6 | 7 | `[1,4,7,_,_,7]` |
| 4 vs 6 | 6 | `[1,4,7,_,6,7]` |
| 4 vs 3 | 4 | `[1,4,7,4,6,7]` |
| 1 vs 3 | 3 | `[1,4,3,4,6,7]` |
| 1 vs 2 | 2 | `[1,2,3,4,6,7]` |

While B has unread values, the write position lies beyond A’s last unread position. Once B is empty, A’s remaining prefix is already correct. On ties, taking B first from the back preserves A-before-B order.

### Interval List Intersections · Advance the earlier end

Each list contains sorted, disjoint **closed** intervals. The overlap starts at the larger start and ends at the smaller end. Emit it when start ≤ end. Discard the interval that ends first because it cannot overlap the next interval in the other list.

For [1,5] and [5,9], the intersection is [5,5]. For half-open intervals [1,5) and [5,9), use a strict comparison and emit nothing.

<details>
<summary>C++17 · Backward merge and interval intersections</summary>

```cpp
void mergeBack(vector<int>& a, int m, const vector<int>& b) {
    int i = m - 1, j = int(b.size()) - 1, w = m + j;
    while (j >= 0) {
        if (i >= 0 && a[i] > b[j]) a[w--] = a[i--];
        else a[w--] = b[j--];
    }
}

using Interval = pair<int,int>;
vector<Interval> intersections(const vector<Interval>& a,
                               const vector<Interval>& b) {
    size_t i = 0, j = 0;
    vector<Interval> out;
    while (i < a.size() && j < b.size()) {
        int lo = max(a[i].first, b[j].first);
        int hi = min(a[i].second, b[j].second);
        if (lo <= hi) out.push_back({lo, hi});
        if (a[i].second < b[j].second) ++i;
        else ++j;
    }
    return out;
}
```

</details>

Both scans take O(m + n) time and O(1) working space beyond the result. For an intersection of sorted numbers, advance the smaller value. On equality, emit one copy and advance both for a multiset intersection, or skip both runs for unique values.

## 10 Counting pairs and extending k-Sum

### Equal values change what you count

Given `[1,1,1,3,3]` and target 4, there is **one value pair** but **six index pairs**. On a match, count the runs on both sides. Any of the three 1s can pair with either 3. If both ends hold the same value, all m remaining values are equal and contribute m(m−1)/2 pairs.

### Count sums inside a closed range

Define F(t) as the number of pairs with sum ≤ t. For sorted data, when the endpoint sum fits, all r−l partners of the left value fit. Otherwise drop the right value. The count in [L,U] is F(U) − F(L−1) for integer sums. Widen L before subtracting one.

### Count valid triangles

Sort positive side lengths. Fix the **largest** side at k. If a[l] + a[r] > a[k], then every first side from l to r−1 works with r. Add r−l and decrease r. Otherwise increase l. Equality creates a flat triangle and must be rejected. For `[2,2,3,4]`, the answer is 3, including two index choices for (2,3,4).

<details>
<summary>C++17 · Count index pairs, fair pairs and triangles</summary>

```cpp
long long equalPairs(const vector<int>& a, long long target) {
    int l = 0, r = int(a.size()) - 1;
    long long total = 0;
    while (l < r) {
        long long sum = 0LL + a[l] + a[r];
        if (sum < target) ++l;
        else if (sum > target) --r;
        else if (a[l] == a[r]) {
            long long m = r - l + 1;
            return total + m * (m - 1) / 2;
        } else {
            int x = a[l], y = a[r];
            long long p = 0, q = 0;
            while (l <= r && a[l] == x) { ++l; ++p; }
            while (l <= r && a[r] == y) { --r; ++q; }
            total += p * q;
        }
    }
    return total;
}

long long atMostSum(const vector<int>& a, long long t) {
    int l = 0, r = int(a.size()) - 1;
    long long count = 0;
    while (l < r) {
        if (0LL + a[l] + a[r] <= t) {
            count += r - l;
            ++l;
        } else --r;
    }
    return count;
}

long long triangles(vector<int>& a) {
    sort(a.begin(), a.end());
    long long total = 0;
    for (int k = int(a.size()) - 1; k >= 2; --k) {
        int l = 0, r = k - 1;
        while (l < r) {
            if (0LL + a[l] + a[r] > a[k]) {
                total += r - l;
                --r;
            } else ++l;
        }
    }
    return total;
}
```

</details>

The pair functions expect sorted data and take O(n). Triangles takes O(n²). All scans use constant working space. The correct pointer to move depends on **which group you just counted**.

### 4Sum · Skip duplicates at the right depth

Sort, fix i and j, then solve Two Sum on the suffix beginning at j+1. Skip a repeated j only if j > i+1. A global rule that skips every repeated neighbor loses `[2,2,2,2]` for target 8.

For `[1,0,-1,0,-2,2]` and target 0, the three answers are `[-2,-1,1,2]`, `[-2,0,0,2]` and `[-1,0,0,1]`.

<details>
<summary>C++17 · Unique quadruplets</summary>

```cpp
vector<array<int,4>> fourSum(vector<int>& a, long long t) {
    sort(a.begin(), a.end());
    int n = int(a.size());
    vector<array<int,4>> out;
    for (int i = 0; i < n-3; ++i) {
        if (i && a[i] == a[i-1]) continue;
        for (int j = i+1; j < n-2; ++j) {
            if (j > i+1 && a[j] == a[j-1]) continue;
            int l = j+1, r = n-1;
            while (l < r) {
                long long s = 0LL + a[i] + a[j] + a[l] + a[r];
                if (s < t) ++l;
                else if (s > t) --r;
                else {
                    out.push_back({a[i], a[j], a[l], a[r]});
                    int x = a[l], y = a[r];
                    while (l < r && a[l] == x) ++l;
                    while (l < r && a[r] == y) --r;
                }
            }
        }
    }
    return out;
}
```

</details>

**General k-Sum** — Fix a value, subtract it from the target and recurse on the remaining suffix for k−1 values. At k = 2 use the inward scan. Stop if fewer than k positions remain or the target lies outside the sums of the k smallest and k largest available values. For fixed k ≥ 3 the standard enumeration takes O(n^(k−1)) worst-case time, plus O(k) recursion depth and sorting/output space. A four-array zero-sum count is a different task. Storing frequencies of sums from two arrays and matching complements from the other two can trade O(n²) memory for expected O(n²) time.
## 11 Container and trapped water

Both problems preserve horizontal positions. Sorting would destroy the widths or the valleys.

| Question | Container With Most Water | Trapping Rain Water |
|---|---|---|
| What is the answer? | One maximum area | Sum of water over all bars |
| What limits it? | Shorter endpoint and width | Shorter of the best walls on each side |
| What does one move accomplish? | Discard an endpoint that cannot improve the best | Finalize one position’s contribution |

### Container With Most Water · Prove the greedy step

At l and r the area is (r−l) × min(h[l], h[r]). If h[l] ≤ h[r], keeping l while moving r inward decreases width and cannot raise the limiting height above h[l]. After recording this area, discard l. With equal heights either side is safe.

For `[1,8,6,2,5,4,8,3,7]`, the first area is 8 × 1 = 8. Move left to 8. Now the area is 7 × 7 = **49**. Keeping the original short wall and moving only the taller side would never find it. The scan continues to verify the maximum.

### Trapping Rain Water · Finalize one position at a time

For each index, the water above it equals the smaller of the tallest walls on its left and right, minus its height. Include the current bar in both maxima. A direct implementation builds two O(n) arrays. To reduce space, keep a running maximum on each side.

In the version below, l and r bound the unprocessed bars. If the **processed** left maximum is smaller, a wall at least that tall is already guaranteed on the right. A low current bar can fill to the left maximum. A new high bar traps zero there. The symmetric argument holds for the right. Empty boundaries start at zero, and heights are nonnegative.

| Unprocessed indices in [4,2,0,3,2,5] | Maxima before move | Side and height | Added | Total |
|---|---|---|---:|---:|
| 0…5 | 0, 0 | Left 4 | 0 | 0 |
| 1…5 | 4, 0 | Right 5 | 0 | 0 |
| 1…4 | 4, 5 | Left 2 | 2 | 2 |
| 2…4 | 4, 5 | Left 0 | 4 | 6 |
| 3…4 | 4, 5 | Left 3 | 1 | 7 |
| 4…4 | 4, 5 | Left 2 | 2 | **9** |

<details>
<summary>C++17 · Compare the two loops</summary>

```cpp
long long containerArea(const vector<int>& h) {
    int l = 0, r = int(h.size()) - 1;
    long long best = 0;
    while (l < r) {
        best = max(best, 1LL * (r-l) * min(h[l], h[r]));
        if (h[l] <= h[r]) ++l;
        else --r;
    }
    return best;
}

long long trapped(const vector<int>& h) {
    int l = 0, r = int(h.size()) - 1, lm = 0, rm = 0;
    long long water = 0;
    while (l <= r) {
        if (lm <= rm) {
            lm = max(lm, h[l]);
            water += lm - h[l];
            ++l;
        } else {
            rm = max(rm, h[r]);
            water += rm - h[r];
            --r;
        }
    }
    return water;
}
```

</details>

Both use O(n) time and O(1) extra space. On `[3,0,3]`, the container area is 6 and trapped water is 3. A single bar cannot form a container but it can be the last unprocessed valley floor.

## 12 Linked lists beyond cycle detection

Assume acyclic singly linked lists unless detecting a cycle. All linked-list examples use node identity. Keep a reference to anything you will need after changing a link.

### Middle, fixed gap and intersection

| Goal | Initial positions | Stop rule | Meaning |
|---|---|---|---|
| Second middle for even length | Both at head | Fast or its next is null | Slow is at index floor(n/2) |
| First middle for even length | Both at head, nonempty | Fast lacks one or two following links | Slow ends the first half |
| Remove nth node from end | Both at a dummy node, move fast n links ahead | Fast reaches the last node | Slow is immediately before the victim |
| Intersection of two lists | Start at separate heads | Pointers coincide, possibly at null | Switching heads equalizes path lengths |

For `1 → 2 → 3 → 4 → 5`, remove the second node from the end. Start at dummy 0. The (slow, fast) positions after opening the gap are (0,2), (1,3), (2,4), (3,5). Bypass node 4. The dummy also handles removing node 1.

For intersection, one pointer traverses A then B and the other traverses B then A. Once they have covered the two different prefixes in opposite orders, their remaining distances are equal. If the lists are disjoint they eventually meet at null.

### Floyd’s second phase · Find the entry and length

Let μ be the length before the cycle and λ the cycle length. After t rounds, slow has traveled t links and fast 2t. At a meeting the difference t is a multiple of λ. Reset one pointer to the head and keep one at the meeting node. After μ more steps they are at distances μ and t + μ from the head along the original walk. Those positions are the same cycle entry. If μ is zero, compare before moving.

To measure λ, keep one pointer at the meeting node and walk the other around until it returns. Count links, including the final return. A self-loop has length 1.

<details>
<summary>C++17 · Linked-list tools and cycle entry</summary>

```cpp
struct Node {
    int val;
    Node* next = nullptr;
};

Node* secondMiddle(Node* head) {
    Node *s = head, *f = head;
    while (f && f->next) {
        s = s->next;
        f = f->next->next;
    }
    return s;
}

Node* removeFromEnd(Node* head, int n) {
    if (n < 1) return head;
    Node dummy{0, head};
    Node *slow = &dummy, *fast = &dummy;
    for (int i = 0; i < n; ++i) {
        fast = fast->next;
        if (!fast) return head;
    }
    while (fast->next) {
        slow = slow->next;
        fast = fast->next;
    }
    slow->next = slow->next->next;
    return dummy.next;
}

Node* commonNode(Node* a, Node* b) {
    Node *p = a, *q = b;
    while (p != q) {
        p = p ? p->next : b;
        q = q ? q->next : a;
    }
    return p;
}

Node* cycleEntry(Node* head) {
    Node *slow = head, *fast = head;
    while (fast && fast->next) {
        slow = slow->next;
        fast = fast->next->next;
        if (slow == fast) {
            slow = head;
            while (slow != fast) {
                slow = slow->next;
                fast = fast->next;
            }
            return slow;
        }
    }
    return nullptr;
}
```

</details>

These functions take linear time in the total reachable nodes and O(1) extra space. The caller owns the nodes. The removal function unlinks a node without freeing it and leaves the list unchanged for an invalid n.

### Palindrome Linked List · Combine three techniques

Find the first middle, reverse the second half, compare until the shorter half ends, then reverse it back. For `1 → 2 → 3 → 2 → 1`, the reversed suffix is `1 → 2`. Compare exactly two pairs. The center is irrelevant. Restore the list even when a mismatch occurs.

<details>
<summary>C++17 · Reverse and restore</summary>

```cpp
Node* reverseNodes(Node* p) {
    Node* prev = nullptr;
    while (p) {
        Node* next = p->next;
        p->next = prev;
        prev = p;
        p = next;
    }
    return prev;
}

bool listPalindrome(Node* head) {
    if (!head) return true;
    Node *s = head, *f = head;
    while (f->next && f->next->next) {
        s = s->next;
        f = f->next->next;
    }
    Node* tail = reverseNodes(s->next);
    bool ok = true;
    for (Node *a = head, *b = tail; b; a = a->next, b = b->next)
        if (a->val != b->val) { ok = false; break; }
    s->next = reverseNodes(tail);
    return ok;
}
```

</details>

**Transfer to Reorder List** — Split after the first middle, detach the halves, reverse the second half and weave alternately. Save both next links before each splice. Forgetting to detach the halves can create a cycle.

### Find the Duplicate Number · An array as a linked list

Assume n+1 entries, values in 1…n and exactly one distinct repeated value. Interpret index i as a node whose next node is a[i]. Index 0 cannot be revisited. The first cycle node has incoming links from the prefix and the cycle, so its label is a repeated value.

For `[1,3,4,2,2]`, the path is 0 → 1 → 3 → 2 → 4 → 2. The entry is 2. Arbitrary negative values or out-of-range entries break this model.

<details>
<summary>C++17 · Floyd without changing the array</summary>

```cpp
int duplicateNumber(const vector<int>& a) {
    int slow = 0, fast = 0;
    do {
        slow = a[slow];
        fast = a[a[fast]];
    } while (slow != fast);
    slow = 0;
    while (slow != fast) {
        slow = a[slow];
        fast = a[fast];
    }
    return slow;
}
```

</details>

Time O(n), extra space O(1). For Happy Number, replace each next link with the sum of squared digits. Treat 1 as success and any other repeated cycle as failure.

## 13 Sliding windows and exact counts

A window tracks **every element between its boundaries**. The opposite-end Two Sum scan only uses the endpoint values. A variable window needs a reason that a discarded boundary will never be needed again.

| Objective | When to shrink | When to record |
|---|---|---|
| Fixed length k | When length exceeds k | When length equals k |
| Longest valid segment | While invalid | After restoring validity |
| Shortest segment meeting a requirement | While valid | Before each removal |
| Count all segments with at most k distinct values | While more than k distinct | Add r−l+1 after repair |

### Fixed length · Maximum sum of k consecutive values

For `[-4,-2,-8,-1]` and k = 2, successive sums are −6, −10 and −9. Start with the first valid sum, because an initial best of zero would return an impossible result. Add the entering value and subtract the departing value. Require 1 ≤ k ≤ n. Fixed length works even with negatives.

### Longest substring without repeats

For `"abba"`, the second b forces left to index 2. The last a was seen at 0, outside the current window. Keep left at 2. Moving it backward to 1 would incorrectly accept `"bba"`. Use the maximum of the current boundary and the previous position plus one.

### Shortest subarray with sum at least T

Assume nonnegative entries and T > 0. Expanding cannot decrease the sum, and shrinking cannot increase it. On `[2,3,1,2,4,3]` with target 7, the first successful window has length 4. At the last step shrinking exposes `[4,3]`, length 2. A single removal per iteration can miss this result.

<details>
<summary>C++17 · Longest without repeats and shortest nonnegative sum</summary>

```cpp
int longestUnique(const string& s) {
    array<int,256> last;
    last.fill(-1);
    int l = 0, best = 0;
    for (int r = 0; r < int(s.size()); ++r) {
        unsigned char c = s[r];
        l = max(l, last[c] + 1);
        last[c] = r;
        best = max(best, r-l+1);
    }
    return best;
}

int shortestNonnegative(const vector<int>& a, long long target) {
    int n = int(a.size()), best = n+1, l = 0;
    long long sum = 0;
    for (int r = 0; r < n; ++r) {
        sum += a[r];
        while (sum >= target) {
            best = min(best, r-l+1);
            sum -= a[l++];
        }
    }
    return best == n+1 ? 0 : best;
}
```

</details>

Both are O(n) time and O(1) working space with a fixed byte alphabet. The string routines operate on bytes. Unicode characters may require decoding first.

### Exactly k distinct · Count by subtraction

Exactly(k) = AtMost(k) − AtMost(k−1). Every segment counted by the second term is also counted by the first. Once [l,r] is valid for at most k distinct values, all suffixes ending at r are valid, so add r−l+1.

| Array [1,2,1,2,3] | r=0 | r=1 | r=2 | r=3 | r=4 | Total |
|---|---:|---:|---:|---:|---:|---:|
| At most 2 | 1 | 2 | 3 | 4 | 2 | 12 |
| At most 1 | 1 | 1 | 1 | 1 | 1 | 5 |
| Exactly 2 | 0 | 1 | 2 | 3 | 1 | **7** |

<details>
<summary>C++17 · Count nonempty subarrays with exactly k distinct values</summary>

```cpp
long long atMostKinds(const vector<int>& a, int k) {
    if (k <= 0) return 0;
    unordered_map<int,int> freq;
    long long ans = 0;
    int l = 0;
    for (int r = 0; r < int(a.size()); ++r) {
        ++freq[a[r]];
        while (int(freq.size()) > k) {
            int x = a[l++];
            if (--freq[x] == 0) freq.erase(x);
        }
        ans += r-l+1;
    }
    return ans;
}

long long exactlyKinds(const vector<int>& a, int k) {
    if (k <= 0) return 0;
    return atMostKinds(a,k) - atMostKinds(a,k-1);
}
```

</details>

Expected O(n) time with hashing and O(min(n,k+1)) entries for positive k. Use the same subtraction for nonnegative integer sums with a window that counts sums ≤ T. Include leading zeros, since they create extra valid starts.

### Minimum Window Substring · Required multiplicities

Find the shortest substring of s containing every character of t with its required frequency. Track a deficit per character and a total number of missing copies. A negative deficit represents spare copies. Count a newly added character toward the goal only if it was needed before insertion.

For `ADOBECODEBANC` and `ABC`, the first valid window is `ADOBEC`. Removing A breaks coverage. After finding the next A, discard surplus characters while possible. The last C makes `BANC` possible, length 4. For target `AAB`, a window containing just AB is invalid.

<details>
<summary>C++17 · Minimum window</summary>

```cpp
string minimumWindow(const string& s, const string& t) {
    if (t.empty()) return "";
    array<int,256> need{};
    for (unsigned char c : t) ++need[c];
    int missing = int(t.size()), l = 0, start = -1, len = INT_MAX;
    for (int r = 0; r < int(s.size()); ++r) {
        unsigned char c = s[r];
        if (need[c] > 0) --missing;
        --need[c];
        while (missing == 0) {
            if (r-l+1 < len) { len = r-l+1; start = l; }
            unsigned char d = s[l++];
            if (++need[d] > 0) ++missing;
        }
    }
    return start < 0 ? "" : s.substr(start, len);
}
```

</details>

Time O(|s| + |t|), constant working space for byte strings plus output. Save indices during the scan. Copying every candidate substring can add quadratic work.
## 14 Advanced combinations

### Kth smallest pair distance · Binary search the answer

The input has many pairs, but the question asks only for the kth smallest absolute difference. Sorting all pair distances costs quadratic storage. Instead ask, **how many index pairs have distance ≤ d?**

Sort the input. For each r, move l forward until a[r] − a[l] ≤ d. All indices from l through r−1 now form valid pairs with r. Add r−l. The count never decreases as d increases. Binary search for the first d with count ≥ k.

For `[1,1,3]`, distances are 0, 2, 2. At d = 1 there is one valid pair. At d = 2 there are three. For k = 2 the answer is 2 even though the count never equals 2. Search for **at least** k.

<details>
<summary>C++17 · Require 1 ≤ k ≤ n(n−1)/2</summary>

```cpp
long long kthDistance(vector<int>& a, long long k) {
    sort(a.begin(), a.end());
    long long lo = 0, hi = 0LL + a.back() - a.front();
    while (lo < hi) {
        long long d = lo + (hi-lo)/2, count = 0;
        int l = 0;
        for (int r = 0; r < int(a.size()); ++r) {
            while (0LL + a[r] - a[l] > d) ++l;
            count += r-l;
        }
        if (count >= k) hi = d;
        else lo = d+1;
    }
    return lo;
}
```

</details>

For value range D, time is O(n log n + n log(D+1)). The scan uses O(1) working space plus sorting space.

### Shortest sum with negatives · When to switch to a deque

On `[1,-1,5]` and target 5, a standard nonnegative window records length 3, removes 1, drops to 4 and stops. It misses the single 5 because removing −1 would increase the sum.

Define P[0] = 0 and P[j] as the sum of the first j values. A segment [i,j) qualifies when P[j] − P[i] ≥ K. A deque stores promising starts with strictly increasing prefix sums.

1. At the front, remove qualifying starts after recording their lengths. Any later endpoint would only make those segments longer.
2. At the back, discard a start if the new prefix sum is smaller or equal. The new start is later and at least as easy to qualify.
3. Append the current prefix index. Each index enters and leaves at most once.

For the counterexample, prefixes are 0, 1, 0, 5. At the second zero, index 2 dominates indices 0 and 1. At index 3, the difference 5 − 0 qualifies with length 1.

<details>
<summary>C++17 · Shortest nonempty segment, return −1 if absent</summary>

```cpp
int shortestSigned(const vector<int>& a, int k) {
    int n = int(a.size()), ans = n+1;
    vector<long long> p(n+1);
    for (int i = 0; i < n; ++i) p[i+1] = p[i] + a[i];
    deque<int> q;
    for (int j = 0; j <= n; ++j) {
        while (!q.empty() && p[j] - p[q.front()] >= k) {
            ans = min(ans, j-q.front());
            q.pop_front();
        }
        while (!q.empty() && p[q.back()] >= p[j]) q.pop_back();
        q.push_back(j);
    }
    return ans == n+1 ? -1 : ans;
}
```

</details>

O(n) time and O(n) extra space. For **counting** signed subarrays with sum exactly k, use prefix frequencies instead. Start with frequency of zero equal to one. Add the frequency of current prefix minus k **before** inserting the current prefix, so an empty segment is never counted.

### Shortest removal to make an array sorted · Join two runs

For `[1,2,3,10,4,2,3,5]`, the sorted prefix ends at 10 and the sorted suffix starts at the second 2. Removing a middle block is legal if the last kept prefix value is ≤ the first kept suffix value. For each prefix end, find the earliest compatible suffix start. Because prefix values never decrease, the suffix pointer never needs to retreat.

Keeping `[1,2]` and `[2,3,5]` removes three values. Also consider removing the entire prefix or suffix. Handle an already sorted array before trying to join overlapping runs.

<details>
<summary>C++17 · Minimum removal in O(n) time and O(1) space</summary>

```cpp
int shortestRemoval(const vector<int>& a) {
    int n = int(a.size());
    if (n < 2) return 0;
    int j = n-1;
    while (j > 0 && a[j-1] <= a[j]) --j;
    if (j == 0) return 0;
    int best = j;
    for (int i = 0; i < n && (i == 0 || a[i-1] <= a[i]); ++i) {
        while (j < n && a[j] < a[i]) ++j;
        best = min(best, j-i-1);
    }
    return best;
}
```

</details>

## 15 Choose a method under pressure

### What would break the obvious solution?

| First idea | Counterexample or risk | Better direction |
|---|---|---|
| Sort before any pair search | Original indices or relative order matter | Carry indices, use a complement map, or preserve order |
| Sort to solve a contiguous segment | Sorting creates new neighbors | Window, prefix sums or a deque |
| Always advance both ends | Sorted Two Sum on [1,2,4,7] with target 11 | Only discard the endpoint you can rule out |
| Remove all duplicates before 3Sum | [−1,−1,2] needs two copies | Skip repeated choices at the same depth |
| Use a sum window with arbitrary signs | [1,−1,5] and target 5 | Prefix frequencies or an increasing deque |
| Use a product window with any numbers | A zero breaks division, fractions can shrink a growing product | Verify positive integer assumptions or split into cases |
| Use Floyd on every graph | A node can have several next states | DFS with cycle states or topological processing for directed graphs |
| Return every valid triplet in quadratic time | The number of index triplets can be cubic | Ask whether the output is a count or a list |
| Use a min/max scan for a sliding window | The outgoing value might be the current extremum | Maintain a monotonic deque of candidate indices |

### Five questions before submitting

1. **Contract** — Values, original indices, unique answers, a count, a length or a modified prefix?
2. **Invariant** — What is already correct at the top of every iteration?
3. **Safety** — Does the move discard impossible answers, count an entire group, or finalize an output position?
4. **Progress** — Does every branch change a boundary? Can a pointer reset inside another loop?
5. **Cost** — Did you include sorting, copies, recursion, hash tables, substring creation and output size?

### Common off-by-one rules

| Situation | Expression | Reason |
|---|---|---|
| Two different positions | l < r | Never pair an item with itself |
| One remaining item still matters | l ≤ r | Process the final square or unclassified color |
| Inclusive window length | r − l + 1 | Count both endpoints |
| Half-open window [l,r) | r − l | Exclude r |
| Partners after l through r | r − l | Exclude the fixed l |
| Removed positions between i and j | j − i − 1 | Exclude both kept endpoints |
| Last kept index w | w + 1 | Convert a zero-based index to a count |
| Next free slot w | w | Already the count |
| Fixed prefix of a triplet | i < n − 2 | Leave two distinct positions |

**C++ safety** — Cast the length to a signed type before subtracting one on a possibly empty vector. Use a wider type before the first arithmetic operation. For 100,000 elements, the pair count alone can exceed a signed 32-bit integer. Avoid taking the absolute value of the minimum signed integer without widening first. Guard accesses before reading neighbors.

### How to test a new solution

Build a slow checker for very small inputs. Compare the optimized answer with all pairs, triplets or subarrays. For ordering problems, verify both the output order and the frequencies. For a linked-list rewrite, verify the node identities and that traversal terminates. Test empty and singleton inputs when allowed, equal values, opposite signs, already sorted and reversed inputs, exact thresholds and no solutions.

## 16 Practice ladder and interview revision

Use the problem numbers as search keys. The order reflects which skill to practice next. Work through each row without opening its hint. A problem is ready for revision when you can explain the move, implement it from scratch and give a failing example for a tempting wrong move.

### Round 1 · Build reliable pointer habits

| Done | Problem | Skill to explain |
|---|---|---|
| [ ] | 344 Reverse String | When to stop swapping |
| [ ] | 125 Valid Palindrome | Independent skipping |
| [ ] | 392 Is Subsequence | Earliest match |
| [ ] | 167 Two Sum II | Eliminate one endpoint |
| [ ] | 26 Remove Duplicates from Sorted Array | Kept prefix |
| [ ] | 27 Remove Element | Write position |
| [ ] | 283 Move Zeroes | Stable order |
| [ ] | 977 Squares of a Sorted Array | Largest square at an end |
| [ ] | 88 Merge Sorted Array | Protect unread values |
| [ ] | 876 Middle of the Linked List | Even-length convention |
| [ ] | 141 Linked List Cycle | Compare after moving |

### Round 2 · Adapt a familiar pattern

| Done | Problem | Key decision |
|---|---|---|
| [ ] | 680 Valid Palindrome II | Branch once |
| [ ] | 844 Backspace String Compare | Scan backward |
| [ ] | 80 Remove Duplicates II | Compare against kept output |
| [ ] | 75 Sort Colors | Recheck the incoming item |
| [ ] | 15 3Sum | Skip repeated choices |
| [ ] | 16 3Sum Closest | Track distance before moving |
| [ ] | 259 3Sum Smaller | Count a range at once |
| [ ] | 18 4Sum | Duplicate checks at each depth |
| [ ] | 611 Valid Triangle Number | Fix the largest side |
| [ ] | 2563 Count the Number of Fair Pairs | Difference of cumulative counts |
| [ ] | 11 Container With Most Water | Prove why the shorter wall moves |
| [ ] | 986 Interval List Intersections | Discard earlier finish |
| [ ] | 881 Boats to Save People | Can the heaviest share with the lightest? |
| [ ] | 19 Remove Nth Node From End | Dummy node and fixed gap |
| [ ] | 160 Intersection of Two Linked Lists | Equalize path lengths |
| [ ] | 142 Linked List Cycle II | Reset one pointer |
| [ ] | 287 Find the Duplicate Number | Follow indices as links |
| [ ] | 202 Happy Number | Repeated state |
| [ ] | 234 Palindrome Linked List | Restore after comparing |
| [ ] | 143 Reorder List | Split, reverse and weave |
| [ ] | 3 Longest Substring Without Repeating Characters | Never move left backward |
| [ ] | 209 Minimum Size Subarray Sum | Record while valid |
| [ ] | 1004 Max Consecutive Ones III | Budget for zeros |
| [ ] | 713 Subarray Product Less Than K | Positive integers and strict threshold |

### Round 3 · Combine techniques

| Done | Problem | First question |
|---|---|---|
| [ ] | 42 Trapping Rain Water | Which side already has a sufficient opposite wall? |
| [ ] | 76 Minimum Window Substring | Are all required copies present? |
| [ ] | 992 Subarrays with K Different Integers | Can exactly become two at-most counts? |
| [ ] | 719 Find K-th Smallest Pair Distance | Can a scan count all distances under a threshold? |
| [ ] | 1574 Shortest Subarray to be Removed to Make Array Sorted | Which prefix can join which suffix? |
| [ ] | 862 Shortest Subarray with Sum at Least K | Which prefix starts are dominated? |
| [ ] | 239 Sliding Window Maximum | Can an older smaller value ever win again? |
| [ ] | 1498 Number of Subsequences That Satisfy the Given Sum Condition | If min and maximum allowed index are fixed, which interior elements are optional? |
| [ ] | 30 Substring with Concatenation of All Words | Can you scan one word alignment at a time? |

<details>
<summary>Hints for the stretch problems</summary>

- **881** · With at most two people per boat, if the heaviest cannot pair with the lightest, they must travel alone. Otherwise pairing them leaves heavier candidates for later and can be justified by exchanging partners.
- **1004** · Keep the number of zeros ≤ k. Shrink until valid, then update the longest length.
- **713** · For positive integers, return zero when k ≤ 1. Otherwise multiply the incoming value, divide from the left while product ≥ k, and add the number of valid suffixes. Ensure intermediate products fit.
- **239** · Keep indices in decreasing value order. Expire indices outside the window. Before appending a new value, remove smaller or equal candidates at the back. The front gives the maximum.
- **1498** · Sort. If a[l] + a[r] fits, require index l and choose any subset of the r−l later positions through r. Add 2^(r−l) modulo the required modulus, then advance l. Otherwise decrease r. Include the singleton when l = r. Precompute powers.
- **30** · For equal positive word length w, scan offsets 0 through w−1 in steps of w. Reset on an unknown word. Shrink by whole words when a frequency exceeds its quota. Once the word count matches, record the start and allow overlaps.

</details>

### Blind practice · Identify the move before revealing the answer

1. A sorted array has many equal values. Count the pairs with difference at most 4.
2. Each sorted value may appear at most three times. Which kept position should you compare with?
3. You must match a sequence of required tasks in order, with unrelated tasks allowed in between.
4. Find the fewest elements to remove from either end to leave a middle segment of a required sum. Values can be negative.
5. Two sorted schedules must share a slot of length d. Which interval can you discard after a failed comparison?

<details>
<summary>Check your reasoning</summary>

1. For each right endpoint, advance left until the difference fits. Add right − left. Repeated values at different indices count separately.
2. With w as next free slot, accept when w < 3 or the incoming value differs from a[w−3].
3. Use subsequence matching. Taking the earliest matching task preserves the most future choices.
4. Maximize the retained segment length. Store the earliest index for each prefix sum, seed zero at index −1, and look up current prefix minus the required sum. If an empty middle is allowed, include it for target zero. Subtract the best length from n.
5. For intervals measured continuously, compare min(end) − max(start) with d. If insufficient, discard the interval ending earlier.

</details>

### Say it aloud

> I first check what the answer must preserve. Then I define what each pointer represents. I explain why one move safely removes candidates or completes part of the output. Finally, I count total pointer movements and include any sorting or extra storage.

**Revision schedule** · On day 1, trace a small input by hand. On day 3, solve from a blank editor. On day 7, mix similar problems without their topic labels. On day 14, retry the ones where you could write the code but could not yet justify the move.

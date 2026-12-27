# Sliding Window · From first principles to interview problems

**16 chapters · C++17 · Worked examples · Practice ladder**

When a window shifts, **what changes, what stays, and why can the old start be forgotten?** The first two questions help you write the update. The last one tells you whether the algorithm works.

**10-minute revision** · Read the decision table, chapters 04 and 15, then explain the example in chapter 08 aloud.  
**First pass** · Follow chapters 01–08 with a pencil. Predict each boundary move before reading the next row.  
**Advanced practice** · Work through chapters 09–14, then try the unlabeled questions in chapter 16.

## Quick navigation

- [01 Recognize a window](#01-recognize-a-window)
- [02 Boundaries and linear time](#02-boundaries-and-linear-time)
- [03 Fixed size windows](#03-fixed-size-windows)
- [04 Variable size windows](#04-variable-size-windows)
- [05 Longest valid windows](#05-longest-valid-windows)
- [06 Shortest valid windows](#06-shortest-valid-windows)
- [07 Strings and frequency tracking](#07-strings-and-frequency-tracking)
- [08 Minimum Window Substring](#08-minimum-window-substring)
- [09 Counting windows](#09-counting-windows)
- [10 Sums products and budgets](#10-sums-products-and-budgets)
- [11 Monotonic deques](#11-monotonic-deques)
- [12 Signed numbers and prefix sums](#12-signed-numbers-and-prefix-sums)
- [13 Hidden windows and transformations](#13-hidden-windows-and-transformations)
- [14 Hard window combinations](#14-hard-window-combinations)
- [15 Interview revision and debugging](#15-interview-revision-and-debugging)
- [16 Practice ladder and blind drills](#16-practice-ladder-and-blind-drills)

## Choose a starting point

| If the problem says… | Track | Move left when… | Record |
|---|---|---|---|
| Best sum of k consecutive values | Running sum | Length exceeds k | Every complete window |
| Longest with at most k distinct values | Frequencies | Too many kinds | After repair |
| Longest after k flips | Number of zeros | Zeros exceed k | After repair |
| Shortest sum ≥ target, nonnegative input | Running sum | Target is met | Before each removal |
| Smallest substring covering a pattern | Missing copies | Nothing is missing | Before each removal |
| Count windows with at most k kinds | Frequencies | Too many kinds | Add r−l+1 after repair |
| Count exactly k kinds | Two at-most counts | Each budget is exceeded | Subtract the counts |
| Maximum of each k-length window | Decreasing deque | A candidate expires | Front of deque |
| Exact sum with mixed signs | Prefix frequencies | Ordinary sum shrinking may fail | Count prior matching prefixes |

**Code conventions** · Indices are zero-based. Unless stated otherwise, [l,r] includes both ends. Examples use 32-bit input values, lengths that fit comfortably in int, and totals that fit in long long. String routines work on bytes with an 8-bit byte alphabet. Use the following headers once. The solution blocks are functions that can share one C++17 file.

```cpp
#include <algorithm>
#include <array>
#include <climits>
#include <deque>
#include <iterator>
#include <optional>
#include <set>
#include <string>
#include <unordered_map>
#include <utility>
#include <vector>
using namespace std;
```

## 01 Recognize a window

### Three questions from the lesson

1. **What is the sequence?** Often an array or a string. A stream of timestamps or a linked list can also work if you can remember which item leaves.
2. **Must the selected items be consecutive?** In `ABCDE`, `BCD` is a substring. `BDE` is a subsequence because it skips C. Sorting changes adjacency, so preserve the original order unless the problem deliberately works in sorted order.
3. **What is the target?** Look for a fixed length, a budget, required frequencies, an extreme, or a count of qualifying ranges.

Then verify the idea. Can you update the state cheaply when one item enters or leaves? For a variable window, can you prove a discarded start will never be needed again?

```mermaid
flowchart TD
 A{"Consecutive range?"} -->|No| B["Check subsequence, sorting or a complement"]
 A -->|Yes| C{"Fixed length?"}
 C -->|Yes| D["Reuse state as one leaves and one enters"]
 C -->|No| E{"Can a discarded start become useful again?"}
 E -->|Yes or unsure| F["Try a counterexample, prefix sums or a deque"]
 E -->|No| G{"What does a valid window give you?"}
 G -->|Longest| H["Repair violations, then record"]
 G -->|Shortest cover| I["Record while valid, then remove"]
 G -->|Count| J["Find the interval of valid starts"]
```

### The word k has several meanings

| Prompt | Meaning of k | Strategy |
|---|---|---|
| Maximum sum of k elements in a row | Exact length | Fixed |
| Longest substring with at most k distinct characters | Budget | Variable |
| Shortest substring containing k copies of A | Requirement | Variable |
| Number of ranges with exactly k odd numbers | Exact count of a property | Difference of at-most counts |
| Kth largest number in each window of length w | Rank | Fixed length w plus an ordered structure |

**Counterexample to keyword guessing** · Maximum sum of any nonempty contiguous segment with arbitrary signs is usually a Kadane problem. For each position, decide whether to start fresh or extend the previous best ending there. A length or validity boundary is missing.

## 02 Boundaries and linear time

For `[5,8,2,7,4]`, the range from index 1 to 3 contains `[8,2,7]`.

| Convention | Same range | Length | Empty when |
|---|---|---|---|
| Inclusive | [1,3] | r − l + 1 = 3 | l > r |
| Half-open | [1,4) | end − start = 3 | start = end |

The lesson calls the pointers low and high. Here l is low and r is high. A **window invariant** is a sentence that should remain true every time you reach a chosen point in the loop. For example, after repair the stored sum equals the sum of [l,r], and that sum is within budget.

### Why a nested loop can be linear

Suppose r advances through 100,000 positions. In a standard one-way window, l starts at zero, never moves backward and can advance at most 100,000 times in total. One iteration may remove 50,000 values, but those positions are gone for good.

| Cost per insertion or removal | Total for n items |
|---|---|
| Arithmetic or fixed frequency table | O(n) |
| Hash map with expected constant-time updates | O(n) expected |
| Balanced tree of at most k entries | O(n log(k+1)) |
| Rescan all k entries each slide | O(nk) |
| Copy a growing substring on every extension | Up to O(n²) |

Count the work inside the moves. An algorithm with two moving indices can still be slow.

**Memory** · When an array is available, the departing item is a[l]. A stream that cannot be reread may need a queue of the last k items even for a running sum. Report output storage separately.

## 03 Fixed size windows

### Maximum sum and average · LeetCode 643

For length k, there are n−k+1 complete windows when 1 ≤ k ≤ n. A direct solution adds k values for every start, using O((n−k+1)k) work. Neighboring windows share k−1 values.

**New sum = old sum − outgoing value + incoming value.**

Start with low = 0 and high = k−1. Score this first window before sliding. In code, when r is the new right index, r−k is the outgoing index.

| Input [2,1,5,1,3,2], k = 3 | Leaves | Enters | Sum | Best |
|---|---:|---:|---:|---:|
| **[2,1,5]**,1,3,2 | — | — | 8 | 8 |
| 2,**[1,5,1]**,3,2 | 2 | 1 | 7 | 8 |
| 2,1,**[5,1,3]**,2 | 1 | 3 | 9 | 9 |
| 2,1,5,**[1,3,2]** | 5 | 2 | 6 | 9 |

The best sum is 9. The best average is 9/3 = 3. With the same denominator for every candidate, divide the winning sum once.

<details>
<summary>C++17 · Maximum sum with invalid-length handling</summary>

```cpp
optional<long long> maxFixedSum(const vector<int>& a, int k) {
    int n = int(a.size());
    if (k <= 0 || k > n) return nullopt;
    long long sum = 0;
    for (int i = 0; i < k; ++i) sum += a[i];
    long long best = sum;
    for (int r = k; r < n; ++r) {
        sum -= a[r-k];
        sum += a[r];
        best = max(best, sum);
    }
    return best;
}
```

For an average, check the optional and use `double(*answer) / k`. Initialize the best from real data. On `[-4,-2,-8]` with k = 2, the correct answer is −6. Initializing to zero invents an impossible window.

</details>

Time O(n), working space O(1). Negative values are fine because length alone determines which item leaves.

### Reuse the template

| Variation | Add/remove | Record |
|---|---|---|
| Maximum vowels in k letters | 1 for a vowel, 0 otherwise | Largest vowel count |
| Number of averages ≥ t | Window sum | Add one if sum ≥ 1LL × k × t |
| First negative in each window | Queue of negative indices | First unexpired index, or a specified sentinel |
| Best sum of k distinct elements | Sum and frequencies | Score only if distinct count equals k |

**Self-test** · For k = n there is one score. For k = 1 the result is the largest individual value. For k > n ask how an impossible answer should be represented.

## 04 Variable size windows

### Hiring and firing

Treat the right boundary as hiring the next person in a queue. The left boundary releases the person who joined earliest. You can never dismiss someone from the middle because that would break contiguity.

- **Meet a delivery target with the smallest team.** Hire until the target is met. Record the team size while it still works, then release one person. Continue until the team falls short. This model assumes nonnegative contributions.
- **Keep the largest team under a budget.** Hire the next person. If spending exceeds the budget, release people until the budget is respected. Only then measure the team.

### Two reusable templates

| Decision | Longest under a limit | Shortest meeting a requirement |
|---|---|---|
| Example | At most 2 distinct characters | Sum at least 7 |
| After adding the next item | Repair if invalid | Try to improve if valid |
| Shrink condition | While invalid | While valid |
| Answer update | After shrinking | Inside the loop, before removal |
| Why left can advance | Keeping a violating start cannot work after further expansion | This valid start has already achieved its earliest possible end |

```text
LONGEST UNDER A LIMIT
left = 0, best = 0
for each right endpoint:
    add the incoming element
    while the budget is exceeded:
        remove the left element
        advance left
    best = max(best, right - left + 1)
```

```text
SHORTEST COVER
left = 0, best = infinity
for each right endpoint:
    add the incoming element
    while the window is nonempty and meets the requirement:
        best = min(best, right - left + 1)
        remove the left element
        advance left
```

**The inequality alone does not pick the template.** The shortest subarray with sum ≥ T and the number of subarrays with sum ≥ T share a condition but need different answer updates. For each problem, identify the objective and prove that validity changes predictably.

### Why use while instead of if?

In `"aaaaabc"` with at most two distinct letters, the final c creates three kinds. Removing the first a still leaves a, b and c. You need five removals to reach `"bc"`. Some specialized longest-length algorithms deliberately keep an invalid window. Use the fully repaired version until you can prove the alternative.

## 05 Longest valid windows

### At most k distinct characters · LeetCode 340 and 904

For `"eceba"` and k = 2, maintain the number of characters whose frequency is positive. Adding a second e changes its count without introducing another kind.

| r | Add | Remove to repair | Valid window | Best |
|---:|---|---|---|---:|
| 0 | e | — | e | 1 |
| 1 | c | — | ec | 2 |
| 2 | e | — | ece | 3 |
| 3 | b | e then c | eb | 3 |
| 4 | a | e | ba | 3 |

Every removed start already contained too many distinct characters. Extending it cannot reduce that number. After repair the earliest remaining start gives the longest valid window ending at r.

**Fruit Into Baskets** is the same idea with two fruit types. For arbitrary integer labels use a frequency map and erase a key when its count reaches zero.

### Max Consecutive Ones III · LeetCode 1004

With at most k flips, count zeros inside the window. A range is convertible precisely when its zero count is at most k. There is no need to modify the input.

<details>
<summary>C++17 · Distinct characters and a flip budget</summary>

```cpp
int longestKinds(const string& s, int k) {
    if (k <= 0) return 0;
    array<int,256> freq{};
    int l = 0, kinds = 0, best = 0;
    for (int r = 0; r < int(s.size()); ++r) {
        unsigned char c = s[r];
        if (++freq[c] == 1) ++kinds;
        while (kinds > k) {
            unsigned char d = s[l++];
            if (--freq[d] == 0) --kinds;
        }
        best = max(best, r-l+1);
    }
    return best;
}

int longestOnes(const vector<int>& a, int k) {
    if (k < 0) return 0;
    int l = 0, zeros = 0, best = 0;
    for (int r = 0; r < int(a.size()); ++r) {
        zeros += a[r] == 0;
        while (zeros > k) zeros -= (a[l++] == 0);
        best = max(best, r-l+1);
    }
    return best;
}
```

</details>

Both take O(n) time and constant space with the stated alphabet. For LeetCode 1493, **delete exactly one** item. Find the longest window containing at most one zero and subtract one from its length for a nonempty array. Even `[1,1,1]` must lose a 1, so the answer is 2.

### Longest substring with exactly k distinct letters

Repair while kinds > k. Update the longest length **only when kinds equals k**. If fewer kinds remain, shrinking cannot add a missing kind. Counting exactly k ranges requires a different method in chapter 09.

## 06 Shortest valid windows

### Minimum Size Subarray Sum · LeetCode 209

Assume nonnegative values and a positive target. Find the shortest nonempty range with sum at least the target. Return 0 if impossible.

For `[2,3,1,2,4,3]` and target 7, trace every valid candidate before removing its first value.

| r | Sum after adding | Candidates before removal | Remaining sum | Best |
|---:|---:|---|---:|---:|
| 0 | 2 | None | 2 | — |
| 1 | 5 | None | 5 | — |
| 2 | 6 | None | 6 | — |
| 3 | 8 | [2,3,1,2] | 6 | 4 |
| 4 | 10 | [3,1,2,4], [1,2,4] | 6 | 3 |
| 5 | 9 | [2,4,3], [4,3] | 3 | **2** |

At the last step, a single removal would miss [4,3]. Updating only after the loop would measure an invalid window.

<details>
<summary>C++17 · Return the shortest length</summary>

```cpp
int minLength(const vector<int>& a, long long target) {
    int n = int(a.size()), l = 0, best = n+1;
    long long sum = 0;
    for (int r = 0; r < n; ++r) {
        sum += a[r];
        while (l <= r && sum >= target) {
            best = min(best, r-l+1);
            sum -= a[l++];
        }
    }
    return best == n+1 ? 0 : best;
}
```

</details>

**Proof** · Once [l,r] qualifies, no later end can give a shorter range starting at l. Once the sum is too small, further removal of nonnegative terms cannot rescue it. These are separate reasons for advancing left and for stopping. O(n) time, O(1) space.

**Boundary test** · On `[0,0,7]`, all three windows ending at 7 qualify. Shrink past both zeros to get length 1. With negative numbers, use chapter 12.
## 07 Strings and frequency tracking

### Longest Substring Without Repeating Characters · LeetCode 3

Two ways to restore uniqueness are to remove characters until the duplicate disappears or jump directly past its last occurrence. The jump must never move left backward.

| Input abba | Previous index | l after update | Current window | Best |
|---|---:|---:|---|---:|
| a at 0 | −1 | 0 | a | 1 |
| b at 1 | −1 | 0 | ab | 2 |
| b at 2 | 1 | 2 | b | 2 |
| a at 3 | 0 | 2 | ba | 2 |

At the last a, the old a is already outside the window. Setting l to 1 would incorrectly accept `bba`. Use `max(l, last[c] + 1)`.

### Find All Anagrams · LeetCode 438 and 567

An anagram must have exactly the pattern length and the same character counts. Maintain a window of that fixed length. If every required copy fits, the equal lengths guarantee no surplus.

For text `cbaebabacd` and pattern `abc`, the matching windows start at 0 (`cba`) and 6 (`bac`). For `aaaa` and `aa`, keep overlaps at 0, 1 and 2.

<details>
<summary>C++17 · Last positions and fixed-length frequency matching</summary>

```cpp
int longestUnique(const string& s) {
    array<int,256> last;
    last.fill(-1);
    int best = 0, l = 0;
    for (int r = 0; r < int(s.size()); ++r) {
        unsigned char c = s[r];
        l = max(l, last[c]+1);
        last[c] = r;
        best = max(best, r-l+1);
    }
    return best;
}

vector<int> anagramStarts(const string& s, const string& p) {
    vector<int> out;
    int k = int(p.size());
    if (k == 0 || k > int(s.size())) return out;
    array<int,256> need{}, have{};
    for (unsigned char c : p) ++need[c];
    for (int r = 0; r < int(s.size()); ++r) {
        ++have[(unsigned char)s[r]];
        if (r >= k) --have[(unsigned char)s[r-k]];
        if (r+1 >= k && have == need) out.push_back(r-k+1);
    }
    return out;
}
```

</details>

The first algorithm takes O(n). Comparing 256 counters per complete window costs O(256n + m) for text length n and pattern length m. With a fixed alphabet this simplifies to O(n + m). Both use fixed working space. For permutation existence, stop at the first match. Chapter 08 gives a faster update for a large alphabet.

### Longest Repeating Character Replacement · LeetCode 424

Choose a single letter to keep and change all other letters in the window. Keeping the most frequent letter minimizes edits.

**Replacements needed = window length − highest current frequency.**

For `AABABBA` and k = 1, `AABA` needs one change. `AABAB` needs two. Shrink until the exact cost fits again.

<details>
<summary>C++17 · Exact validity for uppercase English letters</summary>

```cpp
int replacement(const string& s, int k) {
    if (k < 0) return 0;
    array<int,26> f{};
    int l = 0, best = 0;
    for (int r = 0; r < int(s.size()); ++r) {
        ++f[s[r]-'A'];
        while (r-l+1 - *max_element(f.begin(), f.end()) > k)
            --f[s[l++]-'A'];
        best = max(best, r-l+1);
    }
    return best;
}
```

</details>

Scanning 26 counters after each change takes O(26n) time and O(26) space. You may see a historical maximum that never decreases. That length-only optimization can leave an invalid current window. For example, after moving from `AABA` to `ABAB` the old maximum of 3 hides the fact that the latter needs two changes. Recompute the true maximum when you need a valid current range or an explanation of the edits.

## 08 Minimum Window Substring

**LeetCode 76 · Hard** · Return the shortest substring of s containing every required copy of every character in t, in any order. The result may contain extra characters. Return an empty string when no cover exists. We also return an empty string for an empty target.

### First build the lesson’s validation helper

Let need contain the target counts and have contain the window counts. A window is valid if **every** have[c] ≥ need[c]. Equality of the entire arrays would reject useful windows with extra letters. Testing only whether each distinct letter occurs fails on a target such as `AAB`.

```cpp
bool covers(const array<int,256>& have, const array<int,256>& need) {
    for (int c = 0; c < 256; ++c)
        if (have[c] < need[c]) return false;
    return true;
}
```

Add s[r] to have. While `covers(have,need)` is true, record the best candidate and remove s[l]. Guard the empty-target case first. There is at most one failed test per expansion and one successful test per removal. The bound is O(m + 256n) with two fixed tables.

### Replace repeated checks with a missing-copy count

Define deficit[c] = need[c] − have[c]. The missing count is the sum of the **positive** deficits. A negative entry means a spare copy. With target `AAB`, missing starts at 3.

| Change | Deficit A | Deficit B | Missing | Meaning |
|---|---:|---:|---:|---|
| Start | 2 | 1 | 3 | Need all three copies |
| Add A | 1 | 1 | 2 | Need one more A |
| Add A | 0 | 1 | 1 | A is satisfied |
| Add A | −1 | 1 | 1 | One spare A |
| Add B | −1 | 0 | 0 | Valid |
| Remove A | 0 | 0 | 0 | Still valid |
| Remove A | 1 | 0 | 1 | A now missing |

**Order matters.** On entry, check if the deficit is positive **before** decreasing it. On exit, increase the deficit **before** checking if it became positive.

### Full dry run · ADOBECODEBANC and ABC

| r | Character | What the shrink loop does | l afterward | Best so far |
|---:|---|---|---:|---|
| 0–4 | ADOBE | Still missing C | 0 | — |
| 5 | C | Record ADOBEC, remove A | 1 | ADOBEC |
| 6–9 | ODEB | Still missing A, now have a spare B | 1 | ADOBEC |
| 10 | A | Remove D, O, spare B, E, then required C | 6 | ADOBEC |
| 11 | N | Missing C | 6 | ADOBEC |
| 12 | C | Test ODEBANC, DEBANC, EBANC and BANC. Removing B breaks coverage | 10 | **BANC** |

At index 10, `CODEBA` ties the earlier length of six. A strict improvement test keeps the earlier answer. At index 12, the answer starts at 9 and has length 4.

<details>
<summary>C++17 · O(n + m) with constant-time updates</summary>

```cpp
string minimumWindow(const string& s, const string& t) {
    if (t.empty() || t.size() > s.size()) return "";
    array<int,256> deficit{};
    for (unsigned char c : t) ++deficit[c];
    int missing = int(t.size());
    int l = 0, start = -1, best = INT_MAX;
    for (int r = 0; r < int(s.size()); ++r) {
        unsigned char in = s[r];
        if (deficit[in] > 0) --missing;
        --deficit[in];
        while (missing == 0) {
            if (r-l+1 < best) {
                start = l;
                best = r-l+1;
            }
            unsigned char out = s[l++];
            ++deficit[out];
            if (deficit[out] > 0) ++missing;
        }
    }
    return start < 0 ? "" : s.substr(start, best);
}
```

</details>

**Why the shortest answer survives** · Each discarded start already gave a valid window ending as early as possible for that start. Advancing right cannot shorten it. Each successful shrink considers its candidate before losing it. Every character enters once and leaves at most once.

The table uses O(1) working space for a fixed byte alphabet. The returned substring uses space proportional to its length. Save the start and length during scanning, then copy once at the end.

**Check yourself** · `AAAB` with target `AAB` must return `AAB`. `AB` with target `AAB` must return the empty string. With target `ABC`, a source `CBA` is valid because order is irrelevant. Minimum Window **Subsequence** would instead require A, B, C in that order.

## 09 Counting windows

The answer might be much larger than the number of iterations. For n = 100,000, there are 5,000,050,000 nonempty subarrays. Use a 64-bit accumulator.

### Count at most k

Suppose [l,r] is the longest valid suffix ending at r. If removing any prefix keeps it valid, all starts l through r work. There are **r−l+1** such starts. Every range has one right endpoint, so no double counting occurs.

### Count exactly k · LeetCode 992

For an integer-valued property, exactly(k) = atMost(k) − atMost(k−1). This identity always holds for integer scores. A sliding implementation of each term still needs predictable validity.

| Array [1,2,1,2,3] | r=0 | r=1 | r=2 | r=3 | r=4 | Total |
|---|---:|---:|---:|---:|---:|---:|
| At most 2 kinds | 1 | 2 | 3 | 4 | 2 | 12 |
| At most 1 kind | 1 | 1 | 1 | 1 | 1 | 5 |
| Exactly 2 kinds | 0 | 1 | 2 | 3 | 1 | **7** |

For r = 3, the three valid exact-two suffixes are [1,2,1,2], [2,1,2] and [1,2]. The singleton [2] contributes only to the at-most counts.

<details>
<summary>C++17 · Exactly k distinct integers</summary>

```cpp
long long atMostKinds(const vector<int>& a, int k) {
    if (k <= 0) return 0;
    unordered_map<int,int> freq;
    long long total = 0;
    int l = 0;
    for (int r = 0; r < int(a.size()); ++r) {
        ++freq[a[r]];
        while (int(freq.size()) > k) {
            int x = a[l++];
            if (--freq[x] == 0) freq.erase(x);
        }
        total += r-l+1;
    }
    return total;
}

long long exactlyKinds(const vector<int>& a, int k) {
    if (k <= 0) return 0;
    return atMostKinds(a,k) - atMostKinds(a,k-1);
}
```

</details>

Expected O(n) time and O(min(n,k+1)) map entries for positive k. Zero-frequency keys must be erased if map size represents distinct count.

### Count at least a requirement · LeetCode 1358

For a string over a, b and c, count substrings containing all three letters. Shrink while all are present. For every valid starting position that you remove at r, the same start works through all future ends r…n−1. Add **n−r** before removing it.

Equivalently, after fully shrinking until invalid, add **l** for this right endpoint. The starts 0 through l−1 all work. Pick one counting method. Combining them would double count.

<details>
<summary>C++17 · Count substrings containing a, b and c</summary>

```cpp
long long allThree(const string& s) {
    int f[3]{}, l = 0, n = int(s.size());
    long long ans = 0;
    for (int r = 0; r < n; ++r) {
        ++f[s[r]-'a'];
        while (f[0] && f[1] && f[2]) {
            ans += n-r;
            --f[s[l++]-'a'];
        }
    }
    return ans;
}
```

</details>

For `abcabc`, add 4, 3, 2 and 1 to get 10. Time O(n), space O(1). A different alphabet needs a larger table or a guard for irrelevant letters.

## 10 Sums products and budgets

### Binary sums and odd counts · LeetCode 930 and 1248

To count exact sums with nonnegative integers, subtract two at-most sums. For exactly k odd numbers, translate each element into 1 if odd and 0 otherwise. This works even when the original values are negative because the translated costs are nonnegative.

On `[0,0,1]` with goal 1, all three starts ending at the final 1 work. A method that adds only one per matching end undercounts. For `[0,0,0]` with goal zero, all six nonempty subarrays qualify. Here atMost(0) is **not zero**. Only a negative sum budget is impossible.

<details>
<summary>C++17 · Count nonnegative sums</summary>

```cpp
long long atMostSum(const vector<int>& a, long long budget) {
    if (budget < 0) return 0;
    long long sum = 0, ans = 0;
    int l = 0;
    for (int r = 0; r < int(a.size()); ++r) {
        sum += a[r];
        while (sum > budget) sum -= a[l++];
        ans += r-l+1;
    }
    return ans;
}

long long exactNonnegative(const vector<int>& a, long long goal) {
    if (goal < 0) return 0;
    return atMostSum(a, goal) - atMostSum(a, goal-1);
}
```

</details>

### Product strictly less than k · LeetCode 713

Require positive integers. Every extra factor is at least one, so extending cannot lower the product. Shrink on **product ≥ k**. For `[10,5,2,6]` and k = 100, the numbers of valid suffixes are 1, 2, 2, 3. The answer is 8. Product 100 itself is excluded.

<details>
<summary>C++17 · Positive integer array and 32-bit k</summary>

```cpp
long long productBelow(const vector<int>& a, int k) {
    if (k <= 1) return 0;
    long long product = 1, ans = 0;
    int l = 0;
    for (int r = 0; r < int(a.size()); ++r) {
        product *= a[r];
        while (product >= k) product /= a[l++];
        ans += r-l+1;
    }
    return ans;
}
```

</details>

Both scans take O(n) time and O(1) space. Before each multiplication the product is below the 32-bit k, so multiplying by another positive 32-bit value fits in signed 64 bits. For larger bounds, check overflow explicitly.

**If zeros are allowed** · For nonnegative integers and k > 0, count all zero-containing subarrays by subtracting the number of entirely positive subarrays from n(n+1)/2. A positive run of length m contributes m(m+1)/2 entirely positive subarrays. Add the valid positive-only counts from each run. For k ≤ 0 the nonnegative answer is zero. This avoids division by zero.

### Translate the condition into a budget

| Problem | Cost of a position | Budget |
|---|---|---|
| Flip at most k zeros | 1 for zero, 0 for one | k |
| Make two aligned strings equal within cost | Absolute character-code difference | Maximum cost |
| Longest range with at most k odd values | 1 for odd, 0 for even | k |
| Keep at most k distinct values | Charge 1 when a kind first appears, refund on last removal | k |
## 11 Monotonic deques

### Sliding Window Maximum · LeetCode 239

A sum has an easy inverse. A maximum does not. If 9 leaves [9,2,7], the old maximum alone cannot tell you that 7 becomes the next candidate.

Keep a deque of **indices** with increasing positions and decreasing values. The front holds the largest surviving candidate.

1. Expire front indices ≤ r−k.
2. Remove back indices whose values are ≤ the incoming value. The new item is at least as large and expires later.
3. Append r. Once a complete window exists, return the value at the front.

| Input [1,3,−1,−3,5,3,6,7], k = 3 | Candidate indices | Candidate values | Output |
|---:|---|---|---:|
| r = 0 | 0 | 1 | — |
| r = 1 | 1 | 3 | — |
| r = 2 | 1,2 | 3,−1 | 3 |
| r = 3 | 1,2,3 | 3,−1,−3 | 3 |
| r = 4 | 4 | 5 | 5 |
| r = 5 | 4,5 | 5,3 | 5 |
| r = 6 | 6 | 6 | 6 |
| r = 7 | 7 | 7 | 7 |

At r = 4, index 1 expires and 5 dominates both negative values. A removed smaller index can never win a future window because every future window containing it will also contain the newer larger value.

<details>
<summary>C++17 · Maximum of each fixed window</summary>

```cpp
vector<int> slidingMax(const vector<int>& a, int k) {
    if (k < 1 || k > int(a.size())) return {};
    deque<int> q;
    vector<int> ans;
    for (int r = 0; r < int(a.size()); ++r) {
        while (!q.empty() && q.front() <= r-k) q.pop_front();
        while (!q.empty() && a[q.back()] <= a[r]) q.pop_back();
        q.push_back(r);
        if (r+1 >= k) ans.push_back(a[q.front()]);
    }
    return ans;
}
```

</details>

Each index enters once and leaves at most once. O(n) time, O(k) working space. Reverse the comparison for minima. If the earliest index of a tied maximum is required, remove only strictly smaller values.

### Longest segment with max − min ≤ limit · LeetCode 1438

Use one decreasing deque for maxima and one increasing deque for minima. When the difference exceeds the limit, both extreme positions currently lie inside the window. Shrink until one or more expired extremes restore validity.

For `[8,2,4,7]`, limit 4, [8,2] fails. [2,4] works. [2,4,7] fails and becomes [4,7]. The answer is 2.

<details>
<summary>C++17 · Two deques in a variable window</summary>

```cpp
int boundedRange(const vector<int>& a, int limit) {
    if (limit < 0) return 0;
    deque<int> hi, lo;
    int l = 0, best = 0;
    for (int r = 0; r < int(a.size()); ++r) {
        while (!hi.empty() && a[hi.back()] <= a[r]) hi.pop_back();
        while (!lo.empty() && a[lo.back()] >= a[r]) lo.pop_back();
        hi.push_back(r);
        lo.push_back(r);
        while (0LL + a[hi.front()] - a[lo.front()] > limit) {
            if (hi.front() == l) hi.pop_front();
            if (lo.front() == l) lo.pop_front();
            ++l;
        }
        best = max(best, r-l+1);
    }
    return best;
}
```

</details>

Time O(n) and worst-case O(n) working space. A singleton always qualifies for a nonnegative limit, so the current right endpoint remains in both queues during repair.

## 12 Signed numbers and prefix sums

### Spot the broken assumption

For `[1,-1,5]` and target 5, the positive-only shortest-window routine sees sum 5, records length 3, removes 1 and stops at 4. Removing the next −1 would raise the sum back to 5. The actual answer is the singleton [5].

A negative value breaks the simple sum-shrink proof. It does not prevent a fixed-size sum, a frequency window or a range bounded by max−min.

Define P[0] = 0 and P[j] as the sum of the first j elements. Then the half-open segment [i,j) sums to P[j] − P[i].

### Count exact sums · LeetCode 560

A valid start must have prefix sum P[j] − target. Count how many earlier prefixes match. Seed frequency[0] = 1 for a range starting at zero. Query before inserting the new prefix to avoid counting an empty range when target is zero.

<details>
<summary>C++17 · Mixed signs and exact sums</summary>

```cpp
long long exactSigned(const vector<int>& a, int target) {
    unordered_map<long long,long long> freq{{0,1}};
    long long prefix = 0, ans = 0;
    for (int x : a) {
        prefix += x;
        auto it = freq.find(prefix - target);
        if (it != freq.end()) ans += it->second;
        ++freq[prefix];
    }
    return ans;
}
```

</details>

Expected O(n) time and O(n) space. For the longest exact-sum segment, store the earliest index for each prefix. For the shortest nonempty exact-sum segment, store the latest earlier index. In both cases query before updating.

### Shortest Subarray with Sum at Least K · LeetCode 862

Keep candidate start indices in increasing order of prefix sum. For each end j, apply two independent rules.

- **Front** · If P[j] − P[i] ≥ K, record j−i and discard i. Any later end would be longer for this start.
- **Back** · If the new P[j] ≤ P[i], the new start is later and its prefix is no larger. For any future end, it gives at least as much sum in fewer positions. Discard i.

| [1,−1,5], K = 5 | Prefix | Action | Candidate indices |
|---|---:|---|---|
| j = 0 | 0 | Add empty prefix | [0] |
| j = 1 | 1 | Add index 1 | [0,1] |
| j = 2 | 0 | Remove 1 and 0 from back | [2] |
| j = 3 | 5 | Record 3−2 = 1, remove 2 and add 3 | [3] |

<details>
<summary>C++17 · Prefix sums and an increasing deque</summary>

```cpp
int shortestSigned(const vector<int>& a, int k) {
    int n = int(a.size()), best = n+1;
    vector<long long> p(n+1);
    for (int i = 0; i < n; ++i) p[i+1] = p[i]+a[i];
    deque<int> q;
    for (int j = 0; j <= n; ++j) {
        while (!q.empty() && p[j]-p[q.front()] >= k) {
            best = min(best, j-q.front());
            q.pop_front();
        }
        while (!q.empty() && p[q.back()] >= p[j]) q.pop_back();
        q.push_back(j);
    }
    return best == n+1 ? -1 : best;
}
```

</details>

Time O(n), space O(n). This version returns −1 when no nonempty answer exists. Chapter 06 follows the different convention of returning 0.

## 13 Hidden windows and transformations

### Pick k cards from either end · LeetCode 1423

If you remove x cards from the left and k−x from the right, the remaining cards form one middle segment of length n−k. Every such segment corresponds to one split of the k picks.

**Best score = total score − minimum sum of a length n−k segment.**

For `[1,2,3,4,5,6,1]` and k = 3, total = 22. The four possible remaining sums are 10, 14, 18 and 16. The answer is 22−10 = 12. If k = n, take the total immediately.

An alternative scans only the k+1 splits. Start with k left picks, then exchange the rightmost left pick for one more card from the right.

<details>
<summary>C++17 · O(k) time, O(1) working space, assume 0 ≤ k ≤ n</summary>

```cpp
long long cardScore(const vector<int>& a, int k) {
    int n = int(a.size());
    long long score = 0;
    for (int i = 0; i < k; ++i) score += a[i];
    long long best = score;
    for (int take = 1; take <= k; ++take) {
        score -= a[k-take];
        score += a[n-take];
        best = max(best, score);
    }
    return best;
}
```

</details>

### Circular sequences

A circular array allows the end to wrap around to the start. For a fixed window of length k with 1 ≤ k ≤ n, there are n starting positions. Initialize the first sum. For starts 1 through n−1, remove a[start−1] and add a[(start+k−1) mod n]. No second array is needed.

For `[5,1,2,8]`, k = 2, the sums are 6, 3, 10 and **13**. A normal linear scan misses [8,5]. For variable circular ranges, cap the length at n to avoid reusing positions. Avoid counting duplicate starting positions on the second lap.

### Sorted windows · Frequency of the Most Frequent Element, LeetCode 1838

You may increment numbers using at most k unit increments. The original positions do not matter. After sorting, making a block equal to its largest value a[r] costs

**cost = a[r] × (r−l+1) − windowSum.**

For a fixed target a[r], the closest smaller values cost the least to raise. This explains why a contiguous sorted block suffices. For `[1,2,4]` and k = 5, the cost is 4 × 3 − 7 = 5, so all three can become 4.

<details>
<summary>C++17 · Sort first, then repair the budget</summary>

```cpp
int maxFrequency(vector<int>& a, long long k) {
    if (k < 0) return 0;
    sort(a.begin(), a.end());
    int l = 0, best = 0;
    long long sum = 0;
    for (int r = 0; r < int(a.size()); ++r) {
        sum += a[r];
        while (1LL*a[r]*(r-l+1)-sum > k) sum -= a[l++];
        best = max(best, r-l+1);
    }
    return best;
}
```

</details>

O(n log n) overall. The scan uses O(1) working space beyond the sort, which typically uses O(log n) stack space in C++. This function changes input order.

### Time-based windows · Recent calls

For nondecreasing timestamps, enqueue the new time t. Remove old times strictly below t−3000 to count requests in [t−3000,t]. At t = 3001, a request at 1 remains. At 3002 it expires. Each item enters and exits at most once. The queue needs space proportional to the active requests. Out-of-order arrivals invalidate simple front expiry.

## 14 Hard window combinations

### Sliding Window Median · LeetCode 480

A deque can forget values dominated by a new maximum candidate. A median needs the middle ranks, so even a small value may matter later. Use two multisets.

- The lower half holds the same number of elements as the upper half or one more.
- Every lower value is ≤ every upper value.
- For odd length, return the largest lower value. For even length, average it with the smallest upper value.

For `[1,3,-1,-3,5,3,6,7]` with k = 3, the first sorted group is [−1,1,3]. Its median is 1. Remove one 1, insert −3 and rebalance. The next sorted group is [−3,−1,3], with median −1. Full result is `[1,-1,-1,3,5,6]`.

<details>
<summary>C++17 · Remove one occurrence and rebalance</summary>

```cpp
vector<double> medians(const vector<int>& a, int k) {
    if (k < 1 || k > int(a.size())) return {};
    multiset<int> lower, upper;
    vector<double> ans;
    auto balance = [&]() {
        while (lower.size() > upper.size()+1) {
            auto it = prev(lower.end());
            upper.insert(*it);
            lower.erase(it);
        }
        while (lower.size() < upper.size()) {
            auto it = upper.begin();
            lower.insert(*it);
            upper.erase(it);
        }
    };
    for (int r = 0; r < int(a.size()); ++r) {
        if (lower.empty() || a[r] <= *lower.rbegin()) lower.insert(a[r]);
        else upper.insert(a[r]);
        if (r >= k) {
            int x = a[r-k];
            auto it = lower.find(x);
            if (it != lower.end()) lower.erase(it);
            else upper.erase(upper.find(x));
        }
        balance();
        if (r+1 < k) continue;
        if (k%2) ans.push_back(*lower.rbegin());
        else ans.push_back((0LL + *lower.rbegin() + *upper.begin())/2.0);
    }
    return ans;
}
```

</details>

Time O(n log(k+1)), space O(k) plus output. Erasing by key from a multiset removes all equal values. Erase by iterator to remove one copy. Widen the sum before averaging.

### Substring with Concatenation of All Words · LeetCode 30

All words have the same positive length w. Find starts of substrings made of the required words with their exact multiplicities in any order. Treat each word as a token. For each offset from 0 to w−1, move in steps of w. Otherwise you may miss an answer starting between alignment boundaries.

1. Count required copies per word.
2. When an unknown word appears, clear the window and restart after it.
3. When the newly entered word exceeds its quota, remove whole words until its count fits.
4. When the number of words equals the required total, every quota is satisfied. Record the start and remove one word so overlaps remain possible.

For `barfoofoobarthefoobarman` and words `[bar,foo,the]`, the second foo forces removal of bar and the first foo. The next two tokens `bar` and `the` complete the first answer at index 6. Further overlapping answers start at 9 and 12.

<details>
<summary>C++17 · Word-aligned frequency windows</summary>

```cpp
vector<int> wordStarts(const string& s, const vector<string>& words) {
    if (words.empty() || words[0].empty()) return {};
    int n = int(s.size()), w = int(words[0].size()), m = int(words.size());
    if (m > n/w) return {};
    unordered_map<string,int> need;
    for (const auto& x : words) {
        if (int(x.size()) != w) return {};
        ++need[x];
    }
    vector<int> ans;
    for (int off = 0; off < w; ++off) {
        unordered_map<string,int> have;
        int l = off, used = 0;
        for (int r = off; r <= n-w; r += w) {
            string x = s.substr(r,w);
            if (!need.count(x)) {
                while (used > 0) {
                    --have[s.substr(l,w)];
                    l += w;
                    --used;
                }
                l = r+w;
                continue;
            }
            ++have[x];
            ++used;
            while (have[x] > need[x]) {
                --have[s.substr(l,w)];
                l += w;
                --used;
            }
            if (used == m) {
                ans.push_back(l);
                --have[s.substr(l,w)];
                l += w;
                --used;
            }
        }
    }
    return ans;
}
```

</details>

Across all offsets there are O(n) token positions. Copying and hashing a token costs O(w). For D distinct words, the maps store O(Dw) characters. The expected time is O((n+m)w). Even on a reset, each active token is removed at most once. Results are grouped by offset. Sort them only if required.
## 15 Interview revision and debugging

### One-minute reference

| Remember | Formula or decision |
|---|---|
| Complete fixed windows | n−k+1 for 1 ≤ k ≤ n |
| First complete right index | k−1 |
| Outgoing index when r enters | r−k |
| Longest within budget | Add, repair while invalid, then maximize |
| Shortest cover | Add, record while valid, then remove on each iteration |
| Valid suffixes for at-most count | r−l+1 |
| Future ends for a newly valid start | n−r |
| Exactly k integer score | atMost(k) − atMost(k−1) |
| Minimum edits to unify letters | Length − highest frequency |
| Cover with duplicate requirements | Missing copies must be zero |
| Maximum per window | Decreasing deque of indices |
| Exact sum with any signs | Prefix sum frequencies |

### Counterexamples to memorize

| Bug | Small test | Correct result |
|---|---|---|
| Initialize maximum to zero | [−5,−2], k = 1 | −2 |
| Forget to record the first fixed window | [8,1,1], k = 2 | 9 |
| Move left backward on repeated characters | abba | 2 |
| Record a maximum before repair | ab, at most 1 kind | 1 |
| Remove only once in a minimum loop | [1,1,7], target 7 | 1 |
| Test distinct presence without multiplicities | AB, target AAB | Empty |
| Treat atMostSum(0) as zero | [0,0], goal 0 | 3 |
| Accept equality in a strict product problem | [10], k = 10 | 0 |
| Use a nonnegative sum proof with signed values | [1,−1,5], target 5 | 1 |
| Use the previous maximum after it expires | [9,2,7], k = 2 | [9,7] |
| Remove every equal multiset entry | [2,2,3], k = 2 | Medians [2,2.5] |

### How to explain the solution aloud

**Why sliding window?**

> The answer must be a consecutive range. Neighboring candidates share most of their elements, so I can update a running state when one element enters or leaves. I first check that moving the left boundary cannot discard a better future answer.

**Why is the nested loop linear?**

> The right pointer adds each element once. The left pointer never resets, so it removes each element at most once. My updates take constant time, which gives linear time overall.

**Why do maximum and minimum updates occur in different places?**

> For a longest valid range I need to repair the violation before measuring. For a shortest cover I measure every valid range before shrinking, because the next removal might break coverage.

**How would you test it?**

> I would compare the result with a slow implementation that enumerates every start and end on short inputs. I would include duplicate characters, zeros, all-negative fixed sums, exact thresholds, a single valid answer and no answer.

### Write this before coding

- **Window** · What does [l,r] represent?
- **State** · Which sum, count, deficit, index or candidate structure is enough?
- **Enter and leave** · What exactly changes on each side?
- **Move** · Why is it safe to forget this start?
- **Record** · Before removal, after repair, or once per complete window?
- **Return** · What happens on a tie, an empty input or no solution?
- **Cost** · Include lookup, copies, output, sorting and any buffering.

## 16 Practice ladder and blind drills

The problem numbers are search keys. Pick one problem at a time. Write the window invariant and one counterexample before opening a solution. The groups describe the learning order.

### Round 1 · Establish the mechanics

| Done | Problem | Focus |
|---|---|---|
| [ ] | 643 Maximum Average Subarray I | Score the first window |
| [ ] | 1456 Maximum Number of Vowels in a Substring of Given Length | Binary contributions |
| [ ] | 1343 Number of Sub-arrays of Size K and Average Greater than or Equal to Threshold | Compare integer sums |
| [ ] | 2379 Minimum Recolors to Get K Consecutive Black Blocks | Count whites |
| [ ] | 1876 Substrings of Size Three with Distinct Characters | Fixed frequencies |
| [ ] | 219 Contains Duplicate II | Recent positions |
| [ ] | 933 Number of Recent Calls | Timestamp expiry |
| [ ] | 209 Minimum Size Subarray Sum | Shrink while valid |
| [ ] | 3 Longest Substring Without Repeating Characters | Last occurrence |
| [ ] | 1004 Max Consecutive Ones III | Count zeros |

### Round 2 · Select the right state

| Done | Problem | Focus |
|---|---|---|
| [ ] | 340 Longest Substring with At Most K Distinct Characters | Frequency transitions |
| [ ] | 904 Fruit Into Baskets | At most two kinds |
| [ ] | 438 Find All Anagrams in a String | Exact counts |
| [ ] | 567 Permutation in String | Stop at first match |
| [ ] | 424 Longest Repeating Character Replacement | Edit budget |
| [ ] | 1208 Get Equal Substrings Within Budget | Aligned cost |
| [ ] | 1493 Longest Subarray of 1s After Deleting One Element | Mandatory deletion |
| [ ] | 713 Subarray Product Less Than K | Strict product |
| [ ] | 930 Binary Subarrays With Sum | Leading zeros |
| [ ] | 1248 Count Number of Nice Subarrays | Odd count |
| [ ] | 1358 Number of Substrings Containing All Three Characters | Count future ends |
| [ ] | 2461 Maximum Sum of Distinct Subarrays With Length K | Two conditions |
| [ ] | 1423 Maximum Points You Can Obtain from Cards | Complement |
| [ ] | 1658 Minimum Operations to Reduce X to Zero | Longest retained middle |
| [ ] | 2134 Minimum Swaps to Group All 1s Together II | Circular window |
| [ ] | 1838 Frequency of the Most Frequent Element | Sorted budget |
| [ ] | 1052 Grumpy Bookstore Owner | Baseline plus gain |
| [ ] | 1695 Maximum Erasure Value | Sum with uniqueness |
| [ ] | 2024 Maximize the Confusion of an Exam | Try each target letter |
| [ ] | 2958 Length of Longest Subarray With at Most K Frequency | Cap each value separately |

### Round 3 · Combine methods and recognize exceptions

| Done | Problem | First question |
|---|---|---|
| [ ] | 76 Minimum Window Substring | How many required copies are missing? |
| [ ] | 992 Subarrays with K Different Integers | Which two counts can I subtract? |
| [ ] | 239 Sliding Window Maximum | Which candidates are dominated? |
| [ ] | 1438 Longest Continuous Subarray With Absolute Diff Less Than or Equal to Limit | Can I track both extremes? |
| [ ] | 2762 Continuous Subarrays | Can I count suffixes with range at most 2? |
| [ ] | 480 Sliding Window Median | How do I erase one occurrence? |
| [ ] | 30 Substring with Concatenation of All Words | Which offsets must I scan? |
| [ ] | 560 Subarray Sum Equals K | Do signs break the ordinary window? |
| [ ] | 862 Shortest Subarray with Sum at Least K | Which prefix starts are dominated? |
| [ ] | 395 Longest Substring with At Least K Repeating Characters | Can I fix the number of distinct letters? |
| [ ] | 2302 Count Subarrays With Score Less Than K | Is sum times length monotone? |
| [ ] | 2537 Count the Number of Good Subarrays | How many equal pairs does one copy add? |
| [ ] | 2444 Count Subarrays With Fixed Bounds | Which last positions constrain the valid starts? |
| [ ] | 2398 Maximum Number of Robots Within Budget | Can I combine a maximum deque and running sum? |

<details>
<summary>Stretch hints · Read only after attempting the problem</summary>

- **1658** · Keep a middle segment with sum total−x. Maximize its length. Consider an empty middle if the target is zero. For signed inputs use earliest prefix indices.
- **2134** · Count all ones. A circular block of that length needs one swap per zero inside it. Zero ones requires zero swaps.
- **1052** · Add the always-satisfied customers once. Optimize only extra recoverable customers within the intervention window.
- **395** · For lowercase input, try each possible distinct count from 1 to 26. Limit the window to that many kinds and track how many have reached k occurrences.
- **2302** · With positive values, removing an item lowers both sum and length. Shrink while their product is at least k. Use wide arithmetic.
- **2537** · Adding a value with old frequency f creates f new equal pairs. Removing a value destroys its new frequency in pairs. For positive k, count future ends while valid.
- **2444** · Track the most recent out-of-range position and the most recent occurrences of both bounds. Each end contributes max(0, min(lastMin,lastMax) − lastBad).
- **2398** · Maintain the maximum charge time in a decreasing deque and the sum of running costs. Check maxCharge + length × runningSum against the budget.

</details>

### Blind drills

1. A sensor can report negative values. Find the best total over exactly five readings.
2. Return the number of contiguous parts with exactly three different IDs.
3. Find the shortest segment with total at least 12. A reading may be negative.
4. A message must contain two As, one B and one C in any order. Extra letters are allowed. Return the shortest message excerpt.
5. Choose a contiguous segment where the highest and lowest temperatures differ by at most 4. Count all qualifying segments.
6. A pattern must appear in sequence, but you may skip letters. Does a frequency table prove the match?
7. An event log must be monitored over the previous 60 seconds. Events may arrive out of chronological order. Can you always expire events from the front of an arrival queue?

<details>
<summary>Answer key</summary>

1. Fixed running sum, initialized from the first five readings.
2. Count at most three IDs minus at most two.
3. Prefix sums with an increasing deque. Negative terms break the simple sum threshold rule.
4. Minimum cover with four missing copies initially. Record before removing.
5. Two deques. After repair, add r−l+1.
6. No. Frequencies lose order. Use subsequence matching for existence. A shortest ordered cover needs additional logic.
7. No. Establish event-time order or use a suitable ordered index and define how late events affect past answers.

</details>

### Two-week revision plan

| Days | Assignment | Check before moving on |
|---|---|---|
| 1–2 | Chapters 01–04 and three fixed problems | Derive the outgoing index without looking |
| 3–4 | Chapters 05–06 and four variable problems | Explain when the answer is recorded |
| 5–6 | Chapters 07–08 | Trace duplicate requirements from memory |
| 7 | Redo two failed problems | Explain the failing input aloud |
| 8–9 | Chapters 09–10 | Derive the correct count per endpoint |
| 10–11 | Chapters 11–12 | Explain why a candidate may be removed forever |
| 12–13 | Chapters 13–14 | State the full time and space cost |
| 14 | Attempt the blind drills and two mixed problems | Choose the method before writing code |

**Final recall** · What enters? What leaves? What makes the range valid? When do I score it? Why can the left boundary stay moved?

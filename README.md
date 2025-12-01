# 🧩 Maximize the Number of Partitions After Operations

**LeetCode 3003 — Hard | String + Greedy + Bitmask + Partitioning**

### 📌 Problem Summary

Given a string **s** and an integer **k**, we are allowed to **change at most one character** in the string. After the change, we repeatedly remove the **longest prefix containing ≤ k distinct characters**, each removal counting as one partition. The goal is to determine the **maximum number of partitions possible** after choosing the best character to change.

### 🔥 Why This Problem Was Challenging

The main difficulty lies in evaluating *every* possible single-character modification efficiently. A brute-force approach would require recomputing partitions for each index, leading to **O(n²)–O(n³)** time — not feasible for n up to **10⁴**. The problem requires a solution that simulates the effect of a character change **without recomputing from scratch**, while still maximizing partitions.

---

### 🧠 Approach & Key Insight

I pre-computed two arrays:

| Array      | Purpose                                              |
| ---------- | ---------------------------------------------------- |
| `left[i]`  | Number of partitions + distinct mask up to index *i* |
| `right[i]` | Same, but calculated from the end towards index *i*  |

Using **bitmasks**, I tracked distinct characters efficiently, and for each index I simulated:

* **What if I modify this character?**
* **How many segments would the merge of left + right create?**

This allows partition evaluation in **O(1)** for every index, resulting in an overall **O(n)** / **O(26n)** complexity.

---

### 🏁 Final Solution Code

```java
public class Solution {
    public int maxPartitionsAfterOperations(String s, int k) {
        int n = s.length();
        int[][] left = new int[n][3];
        int[][] right = new int[n][3];

        int num = 0, mask = 0, count = 0;
        for (int i = 0; i < n - 1; i++) {
            int binary = 1 << (s.charAt(i) - 'a');
            if ((mask & binary) == 0) {
                count++;
                if (count <= k) mask |= binary;
                else { num++; mask = binary; count = 1; }
            }
            left[i + 1] = new int[]{num, mask, count};
        }

        num = mask = count = 0;
        for (int i = n - 1; i > 0; i--) {
            int binary = 1 << (s.charAt(i) - 'a');
            if ((mask & binary) == 0) {
                count++;
                if (count <= k) mask |= binary;
                else { num++; mask = binary; count = 1; }
            }
            right[i - 1] = new int[]{num, mask, count};
        }

        int maxVal = 0;
        for (int i = 0; i < n; i++) {
            int seg = left[i][0] + right[i][0] + 2;
            int totMask = left[i][1] | right[i][1];
            int totCount = Integer.bitCount(totMask);
            if (left[i][2] == k && right[i][2] == k && totCount < 26) seg++;
            else if (totCount + 1 <= k) seg--;
            maxVal = Math.max(maxVal, seg);
        }
        return maxVal;
    }
}
```

---

### 📈 Time & Space Complexity

| Complexity | Value                                   |
| ---------- | --------------------------------------- |
| Time       | **O(n × 26)** → practically linear      |
| Space      | **O(n)** for prefix + suffix structures |

---

### 🌟 Result

With preprocessing and bitmask-based distinct count tracking, I successfully built a solution that scales up to maximum constraints and passes all test cases efficiently.

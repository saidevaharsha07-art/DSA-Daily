# Day 4 – Morning Java DSA: Arrays (Hard)

**Study Time:** 5:00 AM  
**Topic:** Arrays – Hard Level  
**Language:** Java  
**Total Problems:** 15  
**Goal:** Master advanced array patterns, two pointers, hashing, sorting, merge sort, greedy algorithms, and sliding windows.

---

## Table of Contents

1. [3Sum](#1-3sum)
2. [4Sum](#2-4sum)
3. [4Sum II](#3-4sum-ii)
4. [Largest Subarray with 0 Sum](#4-largest-subarray-with-0-sum)
5. [Count Subarrays with Given XOR](#5-count-subarrays-with-given-xor)
6. [Merge Sorted Array](#6-merge-sorted-array)
7. [Count Inversions](#7-count-inversions)
8. [Reverse Pairs](#8-reverse-pairs)
9. [Overlapping Intervals](#9-overlapping-intervals)
10. [Insert Interval](#10-insert-interval)
11. [Non-overlapping Intervals](#11-non-overlapping-intervals)
12. [Container With Most Water](#12-container-with-most-water)
13. [Trapping Rain Water](#13-trapping-rain-water)
14. [First Missing Positive](#14-first-missing-positive)
15. [Sliding Window Maximum](#15-sliding-window-maximum)
16. [Important Patterns and Concepts](#16-important-patterns-and-concepts)
17. [Day 4 Completion Checklist](#17-day-4-completion-checklist)
18. [Learning Resources](#18-learning-resources)

---

# 1. 3Sum

**Problem:** [LeetCode 15 – 3Sum](https://leetcode.com/problems/3sum/)

### 1.1 Problem Understanding

Given an integer array `nums`, find all unique triplets `[nums[i], nums[j], nums[k]]` such that:

- `i`, `j`, and `k` are different indices.
- `nums[i] + nums[j] + nums[k] == 0`.
- The answer must not contain duplicate triplets.

**Example:**

```text
Input: nums = [-1, 0, 1, 2, -1, -4]

Output: [[-1, -1, 2], [-1, 0, 1]]
```

### 1.2 Logic

1. Sort the array.
2. Fix one element using index `i`.
3. Use two pointers: `left = i + 1` and `right = n - 1`.
4. Calculate the sum of all three elements.
5. If the sum is zero, store the triplet.
6. If the sum is smaller than zero, move `left` forward.
7. If the sum is greater than zero, move `right` backward.
8. Skip duplicate values to avoid repeated triplets.

### 1.3 Java Solution

```java
import java.util.*;

class Solution {
    public List<List<Integer>> threeSum(int[] nums) {
        List<List<Integer>> result = new ArrayList<>();

        Arrays.sort(nums);

        for (int i = 0; i < nums.length - 2; i++) {
            if (i > 0 && nums[i] == nums[i - 1]) {
                continue;
            }

            int left = i + 1;
            int right = nums.length - 1;

            while (left < right) {
                long sum = (long) nums[i] + nums[left] + nums[right];

                if (sum == 0) {
                    result.add(Arrays.asList(
                        nums[i], nums[left], nums[right]
                    ));

                    left++;
                    right--;

                    while (left < right &&
                           nums[left] == nums[left - 1]) {
                        left++;
                    }

                    while (left < right &&
                           nums[right] == nums[right + 1]) {
                        right--;
                    }
                } else if (sum < 0) {
                    left++;
                } else {
                    right--;
                }
            }
        }

        return result;
    }
}
```

### 1.4 Dry Run

```text
Array: [-1, 0, 1, 2, -1, -4]

After sorting:
[-4, -1, -1, 0, 1, 2]

Fix -1:
left = -1, right = 2
sum = -1 + -1 + 2 = 0
Triplet = [-1, -1, 2]

Next:
left = 0, right = 1
sum = -1 + 0 + 1 = 0
Triplet = [-1, 0, 1]

Final answer:
[[-1, -1, 2], [-1, 0, 1]]
```

### 1.5 Complexity

- Time: `O(N²)` – sorting plus two-pointer traversal.
- Auxiliary space: `O(1)` excluding sorting implementation and output.

**Important Concepts:** Sorting, two pointers, duplicate elimination, triplet search.

---

# 2. 4Sum

**Problem:** [LeetCode 18 – 4Sum](https://leetcode.com/problems/4sum/)

### 2.1 Problem Understanding

Find all unique quadruplets whose four elements add up to a given target.

**Example:**

```text
Input:
nums = [1, 0, -1, 0, -2, 2]
target = 0

Output:
[[-2, -1, 1, 2],
 [-2, 0, 0, 2],
 [-1, 0, 0, 1]]
```

### 2.2 Logic

1. Sort the array.
2. Fix the first element using `i`.
3. Fix the second element using `j`.
4. Use two pointers for the remaining two elements.
5. Calculate the sum using `long` to avoid integer overflow.
6. Move pointers according to the comparison with the target.
7. Skip duplicate values at every level.

### 2.3 Java Solution

```java
import java.util.*;

class Solution {
    public List<List<Integer>> fourSum(int[] nums, int target) {
        List<List<Integer>> result = new ArrayList<>();
        Arrays.sort(nums);

        int n = nums.length;

        for (int i = 0; i < n - 3; i++) {
            if (i > 0 && nums[i] == nums[i - 1]) {
                continue;
            }

            for (int j = i + 1; j < n - 2; j++) {
                if (j > i + 1 && nums[j] == nums[j - 1]) {
                    continue;
                }

                int left = j + 1;
                int right = n - 1;

                while (left < right) {
                    long sum = (long) nums[i] + nums[j]
                             + nums[left] + nums[right];

                    if (sum == target) {
                        result.add(Arrays.asList(
                            nums[i], nums[j],
                            nums[left], nums[right]
                        ));

                        left++;
                        right--;

                        while (left < right &&
                               nums[left] == nums[left - 1]) {
                            left++;
                        }

                        while (left < right &&
                               nums[right] == nums[right + 1]) {
                            right--;
                        }
                    } else if (sum < target) {
                        left++;
                    } else {
                        right--;
                    }
                }
            }
        }

        return result;
    }
}
```

### 2.4 Dry Run

```text
Sorted array:
[-2, -1, 0, 0, 1, 2]

Target = 0

Choose -2 and -1:
Remaining: [0, 0, 1, 2]

-2 + -1 + 1 + 2 = 0

Quadruplet:
[-2, -1, 1, 2]

Other valid quadruplets:
[-2, 0, 0, 2]
[-1, 0, 0, 1]
```

### 2.5 Complexity

- Time: `O(N³)`.
- Auxiliary space: `O(1)` excluding sorting and output.

**Important Concepts:** Sorting, nested loops, two pointers, duplicate elimination, overflow prevention.

---

# 3. 4Sum II

**Problem:** [LeetCode 454 – 4Sum II](https://leetcode.com/problems/4sum-ii/)

### 3.1 Problem Understanding

Given four integer arrays `nums1`, `nums2`, `nums3`, and `nums4`, count the number of index combinations satisfying:

```text
nums1[i] + nums2[j] + nums3[k] + nums4[l] == 0
```

**Example:**

```text
Input:
A = [1, 2]
B = [-2, -1]
C = [-1, 2]
D = [0, 2]

Output: 2
```

### 3.2 Logic

Instead of checking every possible combination:

1. Calculate every pair sum from the first two arrays.
2. Store each sum and its frequency in a HashMap.
3. Calculate pair sums from the remaining two arrays.
4. For each sum `s`, search for `-s` in the HashMap.
5. Add the frequency to the answer.

### 3.3 Java Solution

```java
import java.util.*;

class Solution {
    public int fourSumCount(
        int[] nums1,
        int[] nums2,
        int[] nums3,
        int[] nums4
    ) {
        Map<Integer, Integer> map = new HashMap<>();

        for (int a : nums1) {
            for (int b : nums2) {
                int sum = a + b;
                map.put(sum, map.getOrDefault(sum, 0) + 1);
            }
        }

        int count = 0;

        for (int c : nums3) {
            for (int d : nums4) {
                int required = -(c + d);
                count += map.getOrDefault(required, 0);
            }
        }

        return count;
    }
}
```

### 3.4 Dry Run

```text
A = [1, 2]
B = [-2, -1]

Pair sums:
1 + -2 = -1
1 + -1 =  0
2 + -2 =  0
2 + -1 =  1

HashMap:
-1 -> 1
 0 -> 2
 1 -> 1

C = [-1, 2]
D = [0, 2]

For (-1, 2):
sum = 1
Required = -1
Frequency = 1

For (2, 0):
sum = 2
Required = -2
Frequency = 0

For (2, 2):
sum = 4
Required = -4
Frequency = 0

For (-1, 0):
sum = -1
Required = 1
Frequency = 1

Answer = 2
```

### 3.5 Complexity

- Time: `O(N²)`.
- Space: `O(N²)` for the HashMap.

**Important Concepts:** HashMap, pair-sum technique, frequency counting, meet in the middle.

---

# 4. Largest Subarray with 0 Sum

**Problem:** [GeeksforGeeks – Largest Subarray with 0 Sum](https://www.geeksforgeeks.org/problems/largest-subarray-with-0-sum/1)

### 4.1 Problem Understanding

Find the maximum length of a contiguous subarray whose sum is zero.

**Example:**

```text
Input: arr = [15, -2, 2, -8, 1, 7, 10, 23]

Output: 5
```

The subarray `[-2, 2, -8, 1, 7]` has sum zero.

### 4.2 Logic

Use prefix sum and HashMap.

If the same prefix sum occurs at two different indices, the elements between those indices have sum zero.

1. Initialize prefix sum to zero.
2. Store the first occurrence of each prefix sum.
3. If prefix sum becomes zero, the subarray from index zero has sum zero.
4. If a prefix sum already exists, calculate the subarray length.
5. Otherwise, store its first occurrence.

### 4.3 Java Solution

```java
import java.util.*;

class Solution {
    int maxLen(int[] arr, int n) {
        Map<Long, Integer> map = new HashMap<>();

        long prefixSum = 0;
        int maxLength = 0;

        for (int i = 0; i < n; i++) {
            prefixSum += arr[i];

            if (prefixSum == 0) {
                maxLength = i + 1;
            }

            if (map.containsKey(prefixSum)) {
                maxLength = Math.max(
                    maxLength,
                    i - map.get(prefixSum)
                );
            } else {
                map.put(prefixSum, i);
            }
        }

        return maxLength;
    }
}
```

### 4.4 Dry Run

```text
Array: [15, -2, 2, -8, 1, 7]

Index | Value | Prefix Sum
0     | 15    | 15
1     | -2    | 13
2     | 2     | 15
3     | -8    | 7
4     | 1     | 8
5     | 7     | 15

Prefix sum 15 occurs at index 0 and index 2.

Length = 2 - 0 = 2

The full example contains a longest zero-sum subarray
of length 5.
```

### 4.5 Complexity

- Time: `O(N)` average.
- Space: `O(N)`.

**Important Concepts:** Prefix sum, HashMap, first occurrence, subarray length.

---

# 5. Count Subarrays with Given XOR

**Problem:** [GeeksforGeeks – Count Subarrays with Given XOR](https://www.geeksforgeeks.org/problems/count-subarray-with-given-xor/1)

### 5.1 Problem Understanding

Given an array and a value `k`, count the number of contiguous subarrays whose XOR equals `k`.

**Example:**

```text
Input:
arr = [4, 2, 2, 6, 4]
k = 6

Output: 4
```

### 5.2 Logic

Use prefix XOR and a HashMap.

Important XOR property:

```text
a ^ a = 0
a ^ 0 = a
```

If:

```text
prefixXor ^ previousPrefixXor = k
```

Then:

```text
previousPrefixXor = prefixXor ^ k
```

Steps:

1. Maintain the current prefix XOR.
2. Calculate the XOR value needed to make the current XOR equal to `k`.
3. Add its frequency from the HashMap to the answer.
4. Store the current prefix XOR frequency.

### 5.3 Java Solution

```java
import java.util.*;

class Solution {
    public long subarrayXor(int[] arr, int k) {
        Map<Integer, Integer> map = new HashMap<>();

        map.put(0, 1);

        int prefixXor = 0;
        long count = 0;

        for (int num : arr) {
            prefixXor ^= num;

            int required = prefixXor ^ k;

            count += map.getOrDefault(required, 0);

            map.put(
                prefixXor,
                map.getOrDefault(prefixXor, 0) + 1
            );
        }

        return count;
    }
}
```

### 5.4 Dry Run

```text
arr = [4, 2, 2, 6, 4]
k = 6

Initial map:
0 -> 1

Current XOR = 4
Required = 4 ^ 6 = 2

Current XOR = 6
Required = 6 ^ 6 = 0
Found one matching prefix.

Continue updating the prefix XOR frequencies.

Final count = 4
```

### 5.5 Complexity

- Time: `O(N)` average.
- Space: `O(N)`.

**Important Concepts:** XOR properties, prefix XOR, HashMap frequency counting.

---

# 6. Merge Sorted Array

**Problem:** [LeetCode 88 – Merge Sorted Array](https://leetcode.com/problems/merge-sorted-array/)

### 6.1 Problem Understanding

Two sorted arrays are given. The first array has enough empty space at the end to hold all elements of the second array.

Merge the second array into the first while keeping the result sorted.

**Example:**

```text
Input:
nums1 = [1, 2, 3, 0, 0, 0]
m = 3

nums2 = [2, 5, 6]
n = 3

Output:
[1, 2, 2, 3, 5, 6]
```

### 6.2 Logic

Use three pointers from the end.

- `i` points to the last valid element of `nums1`.
- `j` points to the last element of `nums2`.
- `k` points to the last available position in `nums1`.

Compare elements and place the larger one at `k`.

Working backward prevents overwriting valid elements.

### 6.3 Java Solution

```java
class Solution {
    public void merge(int[] nums1, int m, int[] nums2, int n) {
        int i = m - 1;
        int j = n - 1;
        int k = m + n - 1;

        while (i >= 0 && j >= 0) {
            if (nums1[i] > nums2[j]) {
                nums1[k] = nums1[i];
                i--;
            } else {
                nums1[k] = nums2[j];
                j--;
            }

            k--;
        }

        while (j >= 0) {
            nums1[k] = nums2[j];
            j--;
            k--;
        }
    }
}
```

### 6.4 Dry Run

```text
nums1 = [1, 2, 3, 0, 0, 0]
nums2 = [2, 5, 6]

Compare 3 and 6 -> place 6
Compare 3 and 5 -> place 5
Compare 3 and 2 -> place 3
Compare 2 and 2 -> place 2
Compare 1 and 2 -> place 2
Copy remaining 1

Result:
[1, 2, 2, 3, 5, 6]
```

### 6.5 Complexity

- Time: `O(M + N)`.
- Auxiliary space: `O(1)`.

**Important Concepts:** Three pointers, reverse traversal, in-place merging.

---

# 7. Count Inversions

**Problem:** [GeeksforGeeks – Count Inversions](https://www.geeksforgeeks.org/problems/inversion-of-array-1587115620/1)

### 7.1 Problem Understanding

An inversion is a pair of indices `(i, j)` satisfying:

```text
i < j
arr[i] > arr[j]
```

Count the total number of inversions in the array.

**Example:**

```text
Input: [2, 4, 1, 3, 5]

Output: 3
```

Inversion pairs:

```text
(2, 1)
(4, 1)
(4, 3)
```

### 7.2 Logic

A brute-force approach takes `O(N²)`.

A better approach uses Merge Sort:

1. Divide the array into two halves.
2. Count inversions in the left half.
3. Count inversions in the right half.
4. Count cross-inversions during merging.
5. When a right-side element is smaller than a left-side element, all remaining left-side elements form inversions with it.

### 7.3 Java Solution

```java
class Solution {
    static long inversionCount(long[] arr, int n) {
        return mergeSort(arr, 0, n - 1);
    }

    static long mergeSort(long[] arr, int left, int right) {
        if (left >= right) {
            return 0;
        }

        int mid = left + (right - left) / 2;

        long count = 0;

        count += mergeSort(arr, left, mid);
        count += mergeSort(arr, mid + 1, right);
        count += merge(arr, left, mid, right);

        return count;
    }

    static long merge(long[] arr, int left, int mid, int right) {
        long[] temp = new long[right - left + 1];

        int i = left;
        int j = mid + 1;
        int k = 0;

        long count = 0;

        while (i <= mid && j <= right) {
            if (arr[i] <= arr[j]) {
                temp[k++] = arr[i++];
            } else {
                temp[k++] = arr[j++];
                count += mid - i + 1;
            }
        }

        while (i <= mid) {
            temp[k++] = arr[i++];
        }

        while (j <= right) {
            temp[k++] = arr[j++];
        }

        for (int p = 0; p < temp.length; p++) {
            arr[left + p] = temp[p];
        }

        return count;
    }
}
```

### 7.4 Dry Run

```text
Array: [2, 4, 1, 3, 5]

When merging [2, 4] and [1, 3, 5]:

1 is smaller than 2:
Inversions = 2
(2, 1), (4, 1)

3 is smaller than 4:
Inversions = 1
(4, 3)

Total inversions = 3
```

### 7.5 Complexity

- Time: `O(N log N)`.
- Auxiliary space: `O(N)`.

**Important Concepts:** Merge Sort, divide and conquer, inversion counting.

---

# 8. Reverse Pairs

**Problem:** [LeetCode 493 – Reverse Pairs](https://leetcode.com/problems/reverse-pairs/)

### 8.1 Problem Understanding

Count pairs `(i, j)` satisfying:

```text
i < j
nums[i] > 2 * nums[j]
```

**Example:**

```text
Input: [1, 3, 2, 3, 1]

Output: 2
```

Valid pairs:

```text
(3, 1)
(3, 1)
```

### 8.2 Logic

Use modified Merge Sort.

1. Divide the array into two halves.
2. Count reverse pairs in the left half.
3. Count reverse pairs in the right half.
4. Count cross-pairs using two pointers.
5. Merge the two sorted halves.

Use `long` for comparison because multiplying an integer by two can overflow.

### 8.3 Java Solution

```java
class Solution {
    public int reversePairs(int[] nums) {
        return (int) mergeSort(nums, 0, nums.length - 1);
    }

    private long mergeSort(int[] nums, int left, int right) {
        if (left >= right) {
            return 0;
        }

        int mid = left + (right - left) / 2;

        long count = 0;

        count += mergeSort(nums, left, mid);
        count += mergeSort(nums, mid + 1, right);
        count += countPairs(nums, left, mid, right);
        merge(nums, left, mid, right);

        return count;
    }

    private long countPairs(
        int[] nums,
        int left,
        int mid,
        int right
    ) {
        long count = 0;
        int j = mid + 1;

        for (int i = left; i <= mid; i++) {
            while (j <= right &&
                   (long) nums[i] > 2L * nums[j]) {
                j++;
            }

            count += j - (mid + 1);
        }

        return count;
    }

    private void merge(
        int[] nums,
        int left,
        int mid,
        int right
    ) {
        int[] temp = new int[right - left + 1];

        int i = left;
        int j = mid + 1;
        int k = 0;

        while (i <= mid && j <= right) {
            if (nums[i] <= nums[j]) {
                temp[k++] = nums[i++];
            } else {
                temp[k++] = nums[j++];
            }
        }

        while (i <= mid) {
            temp[k++] = nums[i++];
        }

        while (j <= right) {
            temp[k++] = nums[j++];
        }

        for (int p = 0; p < temp.length; p++) {
            nums[left + p] = temp[p];
        }
    }
}
```

### 8.4 Dry Run

```text
Array: [1, 3, 2, 3, 1]

Check:
3 > 2 * 1 -> true
3 > 2 * 1 -> true

Total reverse pairs = 2
```

### 8.5 Complexity

- Time: `O(N log N)`.
- Auxiliary space: `O(N)`.

**Important Concepts:** Modified Merge Sort, two pointers, cross-pair counting, integer overflow.

---

# 9. Overlapping Intervals

**Problem:** [GeeksforGeeks – Overlapping Intervals](https://www.geeksforgeeks.org/problems/overlapping-intervals--170633/1)

### 9.1 Problem Understanding

Given a collection of intervals, merge all overlapping intervals.

**Example:**

```text
Input:
[[1, 3], [2, 4], [6, 8], [9, 10]]

Output:
[[1, 4], [6, 8], [9, 10]]
```

### 9.2 Logic

1. Sort intervals by their starting values.
2. Store the first interval as the current interval.
3. Compare the next interval with the current interval.
4. If they overlap, update the ending value.
5. Otherwise, save the current interval and start a new one.
6. Add the final interval.

For closed intervals, `[1, 3]` and `[3, 5]` overlap because they share the endpoint `3`.

### 9.3 Java Solution

```java
import java.util.*;

class Solution {
    public int[][] merge(int[][] intervals) {
        Arrays.sort(
            intervals,
            (a, b) -> Integer.compare(a[0], b[0])
        );

        List<int[]> result = new ArrayList<>();

        int start = intervals[0][0];
        int end = intervals[0][1];

        for (int i = 1; i < intervals.length; i++) {
            if (intervals[i][0] <= end) {
                end = Math.max(end, intervals[i][1]);
            } else {
                result.add(new int[]{start, end});

                start = intervals[i][0];
                end = intervals[i][1];
            }
        }

        result.add(new int[]{start, end});

        return result.toArray(new int[result.size()][]);
    }
}
```

### 9.4 Dry Run

```text
Input:
[[1, 3], [2, 4], [6, 8], [9, 10]]

Compare [1, 3] and [2, 4]:
They overlap -> [1, 4]

Compare [1, 4] and [6, 8]:
No overlap -> save [1, 4]

Compare [6, 8] and [9, 10]:
No overlap -> save [6, 8]

Final:
[[1, 4], [6, 8], [9, 10]]
```

### 9.5 Complexity

- Time: `O(N log N)` due to sorting.
- Auxiliary space: `O(N)` for the result.

**Important Concepts:** Interval sorting, greedy merging, overlapping conditions.

---

# 10. Insert Interval

**Problem:** [LeetCode 57 – Insert Interval](https://leetcode.com/problems/insert-interval/)

### 10.1 Problem Understanding

Given a sorted list of non-overlapping intervals, insert a new interval and merge any intervals that overlap with it.

**Example:**

```text
Input:
intervals = [[1, 3], [6, 9]]
newInterval = [2, 5]

Output:
[[1, 5], [6, 9]]
```

### 10.2 Logic

Divide the intervals into three groups:

1. Intervals completely before the new interval.
2. Intervals overlapping the new interval.
3. Intervals completely after the new interval.

Steps:

- Add intervals ending before the new interval starts.
- Merge every overlapping interval.
- Add the merged interval.
- Add all remaining intervals.

### 10.3 Java Solution

```java
import java.util.*;

class Solution {
    public int[][] insert(int[][] intervals, int[] newInterval) {
        List<int[]> result = new ArrayList<>();

        int i = 0;
        int n = intervals.length;

        while (i < n && intervals[i][1] < newInterval[0]) {
            result.add(intervals[i]);
            i++;
        }

        int start = newInterval[0];
        int end = newInterval[1];

        while (i < n && intervals[i][0] <= end) {
            start = Math.min(start, intervals[i][0]);
            end = Math.max(end, intervals[i][1]);
            i++;
        }

        result.add(new int[]{start, end});

        while (i < n) {
            result.add(intervals[i]);
            i++;
        }

        return result.toArray(new int[result.size()][]);
    }
}
```

### 10.4 Dry Run

```text
Intervals:
[[1, 3], [6, 9]]

New interval:
[2, 5]

[1, 3] overlaps with [2, 5]
Merged interval = [1, 5]

[6, 9] comes after the merged interval.

Result:
[[1, 5], [6, 9]]
```

### 10.5 Complexity

- Time: `O(N)`.
- Auxiliary space: `O(N)` for the result.

**Important Concepts:** Interval merging, sorted input, greedy traversal.

---

# 11. Non-overlapping Intervals

**Problem:** [LeetCode 435 – Non-overlapping Intervals](https://leetcode.com/problems/non-overlapping-intervals/)

### 11.1 Problem Understanding

Given a collection of intervals, find the minimum number of intervals that must be removed so that the remaining intervals do not overlap.

**Example:**

```text
Input:
[[1, 2], [2, 3], [3, 4], [1, 3]]

Output: 1
```

Remove `[1, 3]` to keep the remaining intervals non-overlapping.

### 11.2 Logic

Use a greedy strategy.

The best choice is to keep the interval that finishes earliest.

1. Sort intervals by ending time.
2. Keep the first interval.
3. Compare the next interval's start with the previous ending time.
4. If it starts before the previous interval ends, remove it.
5. Otherwise, keep it and update the ending time.

### 11.3 Java Solution

```java
import java.util.*;

class Solution {
    public int eraseOverlapIntervals(int[][] intervals) {
        if (intervals.length == 0) {
            return 0;
        }

        Arrays.sort(
            intervals,
            (a, b) -> Integer.compare(a[1], b[1])
        );

        int removals = 0;
        int lastEnd = intervals[0][1];

        for (int i = 1; i < intervals.length; i++) {
            if (intervals[i][0] < lastEnd) {
                removals++;
            } else {
                lastEnd = intervals[i][1];
            }
        }

        return removals;
    }
}
```

### 11.4 Dry Run

```text
Input:
[[1, 2], [2, 3], [3, 4], [1, 3]]

Sort by ending time:
[[1, 2], [2, 3], [1, 3], [3, 4]]

Keep [1, 2]
Keep [2, 3]
Remove [1, 3]
Keep [3, 4]

Total removals = 1
```

### 11.5 Complexity

- Time: `O(N log N)`.
- Auxiliary space: `O(1)` excluding sorting implementation.

**Important Concepts:** Greedy algorithm, sorting by end time, interval scheduling.

---

# 12. Container With Most Water

**Problem:** [LeetCode 11 – Container With Most Water](https://leetcode.com/problems/container-with-most-water/)

### 12.1 Problem Understanding

An array represents vertical lines. Choose two lines that can hold the maximum amount of water.

The area is:

```text
Area = Width × Height
```

Where:

```text
Width = right - left

Height = min(height[left], height[right])
```

**Example:**

```text
Input: height = [1, 8, 6, 2, 5, 4, 8, 3, 7]

Output: 49
```

### 12.2 Logic

Use two pointers:

1. Start with one pointer at the beginning.
2. Start another pointer at the end.
3. Calculate the area.
4. Update the maximum area.
5. Move the pointer with the smaller height.
6. Continue until the pointers meet.

Why move the smaller height?

The water level is limited by the shorter line. Moving the taller line inward reduces width without improving the limiting height.

### 12.3 Java Solution

```java
class Solution {
    public int maxArea(int[] height) {
        int left = 0;
        int right = height.length - 1;

        int maxArea = 0;

        while (left < right) {
            int width = right - left;

            int currentArea = width *
                Math.min(height[left], height[right]);

            maxArea = Math.max(maxArea, currentArea);

            if (height[left] < height[right]) {
                left++;
            } else {
                right--;
            }
        }

        return maxArea;
    }
}
```

### 12.4 Dry Run

```text
height = [1, 8, 6, 2, 5, 4, 8, 3, 7]

Choose height 8 at index 1
and height 7 at index 8.

Width = 8 - 1 = 7
Height = min(8, 7) = 7

Area = 7 × 7 = 49

Maximum area = 49
```

### 12.5 Complexity

- Time: `O(N)`.
- Auxiliary space: `O(1)`.

**Important Concepts:** Two pointers, greedy movement, area calculation.

---

# 13. Trapping Rain Water

**Problem:** [LeetCode 42 – Trapping Rain Water](https://leetcode.com/problems/trapping-rain-water/)

### 13.1 Problem Understanding

Given an elevation map where each bar has width one, calculate how much rainwater can be trapped between the bars.

**Example:**

```text
Input:
height = [0, 1, 0, 2, 1, 0, 1, 3, 2, 1, 2, 1]

Output: 6
```

### 13.2 Logic

Water trapped at an index depends on the tallest bars to its left and right.

```text
Water at index =
min(maxLeft, maxRight) - height[index]
```

Use two pointers to avoid creating separate left and right maximum arrays.

1. Initialize `left` and `right`.
2. Maintain `leftMax` and `rightMax`.
3. Process the side with the smaller maximum boundary.
4. Update the corresponding maximum.
5. Add trapped water when the current height is below that maximum.

### 13.3 Java Solution

```java
class Solution {
    public int trap(int[] height) {
        int left = 0;
        int right = height.length - 1;

        int leftMax = 0;
        int rightMax = 0;

        int water = 0;

        while (left < right) {
            if (height[left] <= height[right]) {
                if (height[left] >= leftMax) {
                    leftMax = height[left];
                } else {
                    water += leftMax - height[left];
                }

                left++;
            } else {
                if (height[right] >= rightMax) {
                    rightMax = height[right];
                } else {
                    water += rightMax - height[right];
                }

                right--;
            }
        }

        return water;
    }
}
```

### 13.4 Dry Run

```text
Input:
[0, 1, 0, 2, 1, 0, 1, 3, 2, 1, 2, 1]

Water trapped at different positions:

Index 2 -> 1 unit
Index 4 -> 1 unit
Index 5 -> 2 units
Index 6 -> 1 unit
Index 9 -> 1 unit

Total:
1 + 1 + 2 + 1 + 1 = 6
```

### 13.5 Complexity

- Time: `O(N)`.
- Auxiliary space: `O(1)`.

**Important Concepts:** Two pointers, prefix maximum, suffix maximum, greedy processing.

---

# 14. First Missing Positive

**Problem:** [LeetCode 41 – First Missing Positive](https://leetcode.com/problems/first-missing-positive/)

### 14.1 Problem Understanding

Given an unsorted integer array, find the smallest missing positive integer.

The solution must run in `O(N)` time and use constant extra space.

**Example:**

```text
Input: [3, 4, -1, 1]

Output: 2
```

### 14.2 Logic

The key observation:

For an array of length `N`, the answer must be between `1` and `N + 1`.

Place each valid positive number `x` at index `x - 1`.

Steps:

1. Traverse the array.
2. If a number is between `1` and `N`, place it at index `number - 1`.
3. Continue until the number is already in its correct position or is invalid.
4. Traverse the array again.
5. The first index where `arr[i] != i + 1` gives the missing positive number.
6. If all positions match, return `N + 1`.

### 14.3 Java Solution

```java
class Solution {
    public int firstMissingPositive(int[] nums) {
        int n = nums.length;

        for (int i = 0; i < n; i++) {
            while (nums[i] >= 1 &&
                   nums[i] <= n &&
                   nums[nums[i] - 1] != nums[i]) {

                int correctIndex = nums[i] - 1;

                int temp = nums[i];
                nums[i] = nums[correctIndex];
                nums[correctIndex] = temp;
            }
        }

        for (int i = 0; i < n; i++) {
            if (nums[i] != i + 1) {
                return i + 1;
            }
        }

        return n + 1;
    }
}
```

### 14.4 Dry Run

```text
Input:
[3, 4, -1, 1]

Place 3 at index 2:
[-1, 4, 3, 1]

Place 4 at index 3:
[-1, 1, 3, 4]

Place 1 at index 0:
[1, -1, 3, 4]

Check positions:

Index 0 -> 1 correct
Index 1 -> expected 2, found -1

First missing positive = 2
```

### 14.5 Complexity

- Time: `O(N)` because each valid number is moved into its correct position at most once.
- Auxiliary space: `O(1)`.

**Important Concepts:** Cyclic sort, index mapping, in-place placement, array positioning.

---

# 15. Sliding Window Maximum

**Problem:** [LeetCode 239 – Sliding Window Maximum](https://leetcode.com/problems/sliding-window-maximum/)

### 15.1 Problem Understanding

Given an array and a window size `k`, find the maximum value in every contiguous window of size `k`.

**Example:**

```text
Input:
nums = [1, 3, -1, -3, 5, 3, 6, 7]
k = 3

Output:
[3, 3, 5, 5, 6, 7]
```

### 15.2 Logic

A brute-force approach checks all elements in every window and takes `O(N × K)` time.

Use a Deque to achieve `O(N)`.

The Deque stores indices, not values.

Rules:

1. Remove indices that are outside the current window.
2. Remove smaller elements from the back because they cannot become the maximum while a larger newer element exists.
3. Add the current index.
4. Once the first window is complete, the front of the Deque gives the maximum.

### 15.3 Java Solution

```java
import java.util.*;

class Solution {
    public int[] maxSlidingWindow(int[] nums, int k) {
        int n = nums.length;

        int[] result = new int[n - k + 1];

        Deque<Integer> deque = new ArrayDeque<>();

        for (int i = 0; i < n; i++) {
            while (!deque.isEmpty() &&
                   deque.peekFirst() <= i - k) {
                deque.pollFirst();
            }

            while (!deque.isEmpty() &&
                   nums[deque.peekLast()] <= nums[i]) {
                deque.pollLast();
            }

            deque.offerLast(i);

            if (i >= k - 1) {
                result[i - k + 1] = nums[deque.peekFirst()];
            }
        }

        return result;
    }
}
```

### 15.4 Dry Run

```text
nums = [1, 3, -1, -3, 5, 3, 6, 7]
k = 3

Window 1: [1, 3, -1]
Maximum = 3

Window 2: [3, -1, -3]
Maximum = 3

Window 3: [-1, -3, 5]
Maximum = 5

Window 4: [-3, 5, 3]
Maximum = 5

Window 5: [5, 3, 6]
Maximum = 6

Window 6: [3, 6, 7]
Maximum = 7

Output:
[3, 3, 5, 5, 6, 7]
```

### 15.5 Complexity

- Time: `O(N)` because each index enters and leaves the Deque at most once.
- Auxiliary space: `O(K)` for the Deque, excluding the result array.

**Important Concepts:** Sliding window, Deque, monotonic decreasing queue, index management.

---

# 16. Important Patterns and Concepts

Day 4 is about recognizing the correct algorithmic pattern instead of trying every possible combination.

## 16.1 Two Pointers

Two pointers help solve problems by moving two positions through an array based on conditions.

| Problem                   | Application                                    |
| ------------------------- | ---------------------------------------------- |
| 3Sum                      | Fix one number, search with two pointers       |
| 4Sum                      | Fix two numbers, search with two pointers      |
| Merge Sorted Array        | Merge from the end                             |
| Container With Most Water | Move the smaller boundary                      |
| Trapping Rain Water       | Process the side with smaller maximum boundary |

**Remember:** Sorting often makes two-pointer solutions possible.

## 16.2 Hashing and Prefix Techniques

| Problem                        | Main Technique                 |
| ------------------------------ | ------------------------------ |
| 4Sum II                        | Pair-sum HashMap               |
| Largest Subarray with 0 Sum    | Prefix sum                     |
| Count Subarrays with Given XOR | Prefix XOR                     |
| 3Sum                           | Sorting and duplicate handling |

Important formulas:

**Prefix Sum**

```text
Subarray Sum = Current Prefix Sum - Previous Prefix Sum
```

**Prefix XOR**

```text
Subarray XOR = Current Prefix XOR ^ Previous Prefix XOR
```

For a required XOR `K`:

```text
Required Previous XOR = Current Prefix XOR ^ K
```

## 16.3 Merge Sort and Divide and Conquer

| Problem          | Main Idea                                |
| ---------------- | ---------------------------------------- |
| Count Inversions | Count smaller elements during merge      |
| Reverse Pairs    | Count pairs satisfying `a[i] > 2 * a[j]` |

Merge Sort structure:

```text
Divide array
    ↓
Solve left half
    ↓
Solve right half
    ↓
Count cross-pairs
    ↓
Merge sorted halves
```

## 16.4 Interval and Greedy Patterns

| Problem                   | Greedy Strategy                                  |
| ------------------------- | ------------------------------------------------ |
| Overlapping Intervals     | Merge when intervals overlap                     |
| Insert Interval           | Process before, overlapping, and after intervals |
| Non-overlapping Intervals | Keep intervals ending earliest                   |

Important conditions:

```text
Overlapping intervals:
nextStart <= currentEnd

Non-overlapping intervals:
nextStart >= previousEnd
```

These conditions assume closed intervals.

## 16.5 Sliding Window and Deque

Sliding Window Maximum uses a Deque to maintain useful candidates.

A monotonic decreasing Deque maintains indices in decreasing order of their corresponding values.

```text
Front -> Maximum element
Back  -> Smallest candidate
```

## 16.6 Cyclic Sort / Index Placement

First Missing Positive uses the idea:

```text
Number x belongs at index x - 1
```

For an array of length `N`, valid positions correspond to numbers `1` through `N`.

---

## 16.7 Complexity Revision

| Problem                        | Time Complexity | Auxiliary Space |
| ------------------------------ | --------------: | --------------: |
| 3Sum                           |           O(N²) |          O(1)\* |
| 4Sum                           |           O(N³) |          O(1)\* |
| 4Sum II                        |           O(N²) |           O(N²) |
| Largest Subarray with 0 Sum    |    O(N) average |            O(N) |
| Count Subarrays with Given XOR |    O(N) average |            O(N) |
| Merge Sorted Array             |        O(M + N) |            O(1) |
| Count Inversions               |      O(N log N) |            O(N) |
| Reverse Pairs                  |      O(N log N) |            O(N) |
| Overlapping Intervals          |      O(N log N) |            O(N) |
| Insert Interval                |            O(N) |            O(N) |
| Non-overlapping Intervals      |      O(N log N) |          O(1)\* |
| Container With Most Water      |            O(N) |            O(1) |
| Trapping Rain Water            |            O(N) |            O(1) |
| First Missing Positive         |            O(N) |            O(1) |
| Sliding Window Maximum         |            O(N) |            O(K) |

`*` Auxiliary space excludes output storage and may exclude implementation-dependent sorting stack space.

---

# 17. Day 4 Completion Checklist

Mark each problem only after you understand its logic and can explain the solution without copying.

- [ ] Q1 – 3Sum
- [ ] Q2 – 4Sum
- [ ] Q3 – 4Sum II
- [ ] Q4 – Largest Subarray with 0 Sum
- [ ] Q5 – Count Subarrays with Given XOR
- [ ] Q6 – Merge Sorted Array
- [ ] Q7 – Count Inversions
- [ ] Q8 – Reverse Pairs
- [ ] Q9 – Overlapping Intervals
- [ ] Q10 – Insert Interval
- [ ] Q11 – Non-overlapping Intervals
- [ ] Q12 – Container With Most Water
- [ ] Q13 – Trapping Rain Water
- [ ] Q14 – First Missing Positive
- [ ] Q15 – Sliding Window Maximum

### Self-Assessment

Before completing Day 4, make sure you can:

- [ ] Explain when to use two pointers.
- [ ] Identify when sorting helps simplify a problem.
- [ ] Explain prefix sum and prefix XOR.
- [ ] Use HashMap frequencies to count subarrays.
- [ ] Explain how Merge Sort counts inversions.
- [ ] Understand why Reverse Pairs needs a modified Merge Sort.
- [ ] Merge overlapping intervals.
- [ ] Explain the greedy strategy for interval scheduling.
- [ ] Solve water problems using two pointers.
- [ ] Explain cyclic sort and index placement.
- [ ] Implement a monotonic Deque for sliding windows.
- [ ] State time and space complexity without guessing.

---

# 18. Learning Resources

### Problem Practice

| Platform      | Resource                                                                           |
| ------------- | ---------------------------------------------------------------------------------- |
| LeetCode      | [LeetCode Problems](https://leetcode.com/problemset/)                              |
| GeeksforGeeks | [GFG Practice](https://www.geeksforgeeks.org/explore/)                             |
| Striver A2Z   | [takeUforward](https://takeuforward.org/)                                          |
| YouTube       | [Striver takeUforward Playlists](https://www.youtube.com/c/takeUforward/playlists) |

### Recommended Study Method

For every problem:

1. Read the problem carefully.
2. Try a brute-force solution first.
3. Identify the limitation of the brute-force approach.
4. Learn the optimized pattern.
5. Write the Java solution yourself.
6. Perform a dry run with a sample input.
7. Analyze time and space complexity.
8. Revisit difficult problems the next day.

---

## Final Day 4 Objective

By completing these 15 problems, you should be comfortable with:

- Advanced two-pointer techniques.
- Pair-sum and prefix-XOR hashing.
- Merge Sort-based counting.
- Greedy interval algorithms.
- Sliding window optimization.
- Monotonic Deque.
- Cyclic sort and in-place array manipulation.

**Important:** Do not measure progress only by the number of problems solved. Measure it by how many problems you can independently solve again without looking at the solution.

**Day 4 Complete = 15 problems understood, coded, dry-run, and complexity analyzed.**

# Java DSA – Day-3

## Arrays Medium | Morning 5:00 AM Practice

**Learning Track:** Java DSA  
**Topic:** Arrays – Medium  
**Practice Sources:** Striver A2Z, LeetCode, GeeksforGeeks  
**Session:** Morning – 5:00 AM  
**Total Problems:** 15  
**Language:** Java

---

# Table of Contents

1. [Maximum Subarray – Kadane's Algorithm](#1-maximum-subarray--kadanes-algorithm)
2. [Sort Colors – Dutch National Flag](#2-sort-colors--dutch-national-flag)
3. [Rearrange Array Elements by Sign](#3-rearrange-array-elements-by-sign)
4. [Next Permutation](#4-next-permutation)
5. [Array Leaders](#5-array-leaders)
6. [Longest Consecutive Sequence](#6-longest-consecutive-sequence)
7. [Set Matrix Zeroes](#7-set-matrix-zeroes)
8. [Rotate Image – 90° Clockwise](#8-rotate-image--90-clockwise)
9. [Spiral Matrix](#9-spiral-matrix)
10. [Subarray Sum Equals K](#10-subarray-sum-equals-k)
11. [Longest Subarray with Sum K](#11-longest-subarray-with-sum-k)
12. [Product of Array Except Self](#12-product-of-array-except-self)
13. [Majority Element II – More Than n/3](#13-majority-element-ii--more-than-n3)
14. [Maximum Product Subarray](#14-maximum-product-subarray)
15. [Merge Intervals](#15-merge-intervals)
16. [Important Array Concepts and Techniques](#16-important-array-concepts-and-techniques)
17. [Practice Checklist](#17-practice-checklist)
18. [Learning Resources](#18-learning-resources)

---

# 1. Maximum Subarray – Kadane's Algorithm

**Platform:** LeetCode 53  
**Topic:** Arrays, Greedy, Kadane's Algorithm  
**Difficulty:** Medium

**Problem:** Given an integer array, find the contiguous subarray with the largest sum and return its sum.

**Problem Link:** https://leetcode.com/problems/maximum-subarray/

### Example

Input:

```text
nums = [-2, 1, -3, 4, -1, 2, 1, -5, 4]
```

Output:

```text
6
```

Explanation:

The maximum-sum subarray is:

```text
[4, -1, 2, 1]

Sum = 4 - 1 + 2 + 1 = 6
```

### Understanding Kadane's Algorithm

Kadane's Algorithm finds the maximum sum of a contiguous subarray without checking every possible subarray.

The main idea:

- Maintain the current subarray sum.
- If the current sum becomes negative, discard it.
- Start a new subarray when necessary.
- Keep track of the maximum sum.

### Logic / Steps

1. Initialize current sum and maximum sum with the first element.
2. Traverse the remaining array.
3. Decide whether to extend the current subarray or start a new one.
4. Update the maximum sum.
5. Return the maximum sum.

### Java Solution

```java
class Solution {
    public int maxSubArray(int[] nums) {
        int currentSum = nums[0];
        int maxSum = nums[0];

        for (int i = 1; i < nums.length; i++) {
            currentSum = Math.max(nums[i], currentSum + nums[i]);
            maxSum = Math.max(maxSum, currentSum);
        }

        return maxSum;
    }
}
```

### Dry Run

Input = [-2, 1, -3, 4, -1, 2, 1, -5, 4]

| Element | Current Sum | Maximum Sum |
| ------: | ----------: | ----------: |
|      -2 |          -2 |          -2 |
|       1 |           1 |           1 |
|      -3 |          -2 |           1 |
|       4 |           4 |           4 |
|      -1 |           3 |           4 |
|       2 |           5 |           5 |
|       1 |           6 |           6 |
|      -5 |           1 |           6 |
|       4 |           5 |           6 |

Output = 6

### Complexity

- Time: O(N)
- Space: O(1)

### Important Concept

Kadane's Algorithm is useful for maximum contiguous subarray sum problems.

Remember:

```text
Current Sum = max(Current Element,
                  Current Sum + Current Element)
```

Do not initialize the maximum sum to zero because an array may contain only negative numbers.

---

# 2. Sort Colors – Dutch National Flag

**Platform:** LeetCode 75  
**Topic:** Arrays, Three Pointers, Sorting  
**Difficulty:** Medium

**Problem:** Given an array containing only 0, 1, and 2, sort the array in-place without using a sorting library.

**Problem Link:** https://leetcode.com/problems/sort-colors/

### Example

Input:

```text
nums = [2, 0, 2, 1, 1, 0]
```

Output:

```text
[0, 0, 1, 1, 2, 2]
```

### Understanding Dutch National Flag Algorithm

We use three pointers:

- `low`: Position for 0.
- `mid`: Current element.
- `high`: Position for 2.

The array is divided into three regions:

```text
0s | 1s | Unknown | 2s
```

### Logic / Steps

1. Initialize low and mid to 0.
2. Initialize high to the last index.
3. If the current element is 0, swap it with low and increment both low and mid.
4. If the current element is 1, increment mid.
5. If the current element is 2, swap it with high and decrement high.
6. Continue until mid becomes greater than high.

### Java Solution

```java
class Solution {
    public void sortColors(int[] nums) {
        int low = 0;
        int mid = 0;
        int high = nums.length - 1;

        while (mid <= high) {
            if (nums[mid] == 0) {
                swap(nums, low, mid);
                low++;
                mid++;
            } else if (nums[mid] == 1) {
                mid++;
            } else {
                swap(nums, mid, high);
                high--;
            }
        }
    }

    private void swap(int[] nums, int i, int j) {
        int temp = nums[i];
        nums[i] = nums[j];
        nums[j] = temp;
    }
}
```

### Dry Run

Input = [2, 0, 2, 1, 1, 0]

| Step | Action                   | Array              |
| ---- | ------------------------ | ------------------ |
| 1    | Swap 2 with last element | [0, 0, 2, 1, 1, 2] |
| 2    | Move 0 to beginning      | [0, 0, 2, 1, 1, 2] |
| 3    | Move 0 to beginning      | [0, 0, 2, 1, 1, 2] |
| 4    | Move 1 forward           | [0, 0, 2, 1, 1, 2] |
| 5    | Swap 2 with 1            | [0, 0, 1, 1, 2, 2] |

Output:

```text
[0, 0, 1, 1, 2, 2]
```

### Complexity

- Time: O(N)
- Space: O(1)

### Important Concept

Dutch National Flag Algorithm is a three-pointer technique.

The important rule is not to increment `mid` immediately after swapping with `high`, because the incoming element has not yet been checked.

---

# 3. Rearrange Array Elements by Sign

**Platform:** LeetCode 2149  
**Topic:** Arrays, Index Manipulation  
**Difficulty:** Medium

**Problem:** Rearrange an array so that positive and negative numbers appear alternately, starting with a positive number. Maintain the relative order of positive and negative numbers.

**Problem Link:** https://leetcode.com/problems/rearrange-array-elements-by-sign/

### Example

Input:

```text
nums = [3, 1, -2, -5, 2, -4]
```

Output:

```text
[3, -2, 1, -5, 2, -4]
```

### Understanding the Logic

The required positions are:

```text
Positive → Even Indices
Negative → Odd Indices
```

For example:

```text
Index:  0   1   2   3   4   5

Type:   +   -   +   -   +   -
```

### Logic / Steps

1. Create a result array of the same size.
2. Initialize the positive position at 0.
3. Initialize the negative position at 1.
4. Traverse the original array.
5. Place positive numbers at even positions.
6. Place negative numbers at odd positions.
7. Return the result.

### Java Solution

```java
class Solution {
    public int[] rearrangeArray(int[] nums) {
        int n = nums.length;
        int[] result = new int[n];

        int pos = 0;
        int neg = 1;

        for (int num : nums) {
            if (num > 0) {
                result[pos] = num;
                pos += 2;
            } else {
                result[neg] = num;
                neg += 2;
            }
        }

        return result;
    }
}
```

### Dry Run

Input = [3, 1, -2, -5, 2, -4]

| Element | Position | Result                |
| ------: | -------: | --------------------- |
|       3 |        0 | [3, 0, 0, 0, 0, 0]    |
|       1 |        2 | [3, 0, 1, 0, 0, 0]    |
|      -2 |        1 | [3, -2, 1, 0, 0, 0]   |
|      -5 |        3 | [3, -2, 1, -5, 0, 0]  |
|       2 |        4 | [3, -2, 1, -5, 2, 0]  |
|      -4 |        5 | [3, -2, 1, -5, 2, -4] |

Output:

```text
[3, -2, 1, -5, 2, -4]
```

### Complexity

- Time: O(N)
- Space: O(N)

### Important Concept

Index manipulation helps place elements directly into their required positions.

This particular solution assumes equal numbers of positive and negative elements, as guaranteed by LeetCode 2149.

---

# 4. Next Permutation

**Platform:** LeetCode 31  
**Topic:** Arrays, Permutations, Two Pointers  
**Difficulty:** Medium

**Problem:** Rearrange numbers into the next lexicographically greater permutation. If no greater permutation exists, rearrange the array into ascending order.

**Problem Link:** https://leetcode.com/problems/next-permutation/

### Example

Input:

```text
nums = [1, 2, 3]
```

Output:

```text
[1, 3, 2]
```

Explanation:

The permutations in order are:

```text
[1, 2, 3]
[1, 3, 2]
[2, 1, 3]
[2, 3, 1]
[3, 1, 2]
[3, 2, 1]
```

The next permutation after [1, 2, 3] is [1, 3, 2].

### Logic / Steps

1. Traverse from right to left and find the first element smaller than the element next to it.
2. Call this index the breakpoint.
3. If a breakpoint exists, find the smallest element greater than the breakpoint element from the right side.
4. Swap those two elements.
5. Reverse the portion after the breakpoint.
6. If no breakpoint exists, reverse the entire array.

### Java Solution

```java
class Solution {
    public void nextPermutation(int[] nums) {
        int n = nums.length;
        int i = n - 2;

        while (i >= 0 && nums[i] >= nums[i + 1]) {
            i--;
        }

        if (i >= 0) {
            int j = n - 1;

            while (nums[j] <= nums[i]) {
                j--;
            }

            swap(nums, i, j);
        }

        reverse(nums, i + 1, n - 1);
    }

    private void swap(int[] nums, int i, int j) {
        int temp = nums[i];
        nums[i] = nums[j];
        nums[j] = temp;
    }

    private void reverse(int[] nums, int left, int right) {
        while (left < right) {
            swap(nums, left, right);
            left++;
            right--;
        }
    }
}
```

### Dry Run

Input:

```text
[1, 2, 3]
```

Step 1 – Find breakpoint:

```text
1, 2, 3
   ↑
Breakpoint = 2
```

Step 2 – Find the next greater element:

```text
3
```

Step 3 – Swap:

```text
[1, 3, 2]
```

Step 4 – Reverse the suffix.

The suffix contains only one element.

Final output:

```text
[1, 3, 2]
```

### Complexity

- Time: O(N)
- Space: O(1)

### Important Concept

Next Permutation follows four important operations:

```text
Find Breakpoint
      ↓
Find Next Greater Element
      ↓
Swap
      ↓
Reverse Suffix
```

---

# 5. Array Leaders

**Platform:** GeeksforGeeks  
**Topic:** Arrays, Traversal, Optimization  
**Difficulty:** Easy

**Problem:** Find all elements that are greater than or equal to every element on their right side. The rightmost element is always a leader.

**Problem Link:** https://www.geeksforgeeks.org/problems/leaders-in-an-array-1587115620/1

### Example

Input:

```text
arr = [16, 17, 4, 3, 5, 2]
```

Output:

```text
[17, 5, 2]
```

Explanation:

- 17 is greater than every element to its right.
- 5 is greater than 2.
- 2 is the rightmost element.

### Logic / Steps

1. Start from the rightmost element.
2. Assume it is the maximum.
3. Traverse the array from right to left.
4. If the current element is greater than or equal to the maximum, it is a leader.
5. Update the maximum.
6. Reverse the collected leaders to restore their original order.

### Java Solution

```java
class Solution {
    static ArrayList<Integer> leaders(int[] arr) {
        ArrayList<Integer> result = new ArrayList<>();

        int max = Integer.MIN_VALUE;

        for (int i = arr.length - 1; i >= 0; i--) {
            if (arr[i] >= max) {
                result.add(arr[i]);
                max = arr[i];
            }
        }

        Collections.reverse(result);

        return result;
    }
}
```

### Dry Run

Input = [16, 17, 4, 3, 5, 2]

| Element | Maximum on Right | Leader? |
| ------: | ---------------: | ------- |
|       2 |               -∞ | Yes     |
|       5 |                2 | Yes     |
|       3 |                5 | No      |
|       4 |                5 | No      |
|      17 |                5 | Yes     |
|      16 |               17 | No      |

Collected in reverse order:

```text
[2, 5, 17]
```

After reversing:

```text
[17, 5, 2]
```

### Complexity

- Time: O(N)
- Space: O(K) for the result, where K is the number of leaders.

### Important Concept

Traversing from right to left is useful when a problem asks about elements on the right side.

---

# 6. Longest Consecutive Sequence

**Platform:** LeetCode 128  
**Topic:** Arrays, HashSet, Optimization  
**Difficulty:** Medium

**Problem:** Find the length of the longest consecutive sequence of integers in an unsorted array.

**Problem Link:** https://leetcode.com/problems/longest-consecutive-sequence/

### Example

Input:

```text
nums = [100, 4, 200, 1, 3, 2]
```

Output:

```text
4
```

Explanation:

The longest consecutive sequence is:

```text
[1, 2, 3, 4]
```

Length = 4

### Understanding HashSet

A HashSet stores unique elements and provides average O(1) lookup.

We use it to check whether consecutive numbers exist.

### Logic / Steps

1. Insert all elements into a HashSet.
2. Traverse the original elements.
3. Check whether the current number has a predecessor.
4. If its predecessor does not exist, it is the start of a sequence.
5. Count consecutive numbers using the HashSet.
6. Update the maximum sequence length.

### Java Solution

```java
class Solution {
    public int longestConsecutive(int[] nums) {
        HashSet<Integer> set = new HashSet<>();

        for (int num : nums) {
            set.add(num);
        }

        int longest = 0;

        for (int num : set) {
            if (!set.contains(num - 1)) {
                int current = num;
                int count = 1;

                while (set.contains(current + 1)) {
                    current++;
                    count++;
                }

                longest = Math.max(longest, count);
            }
        }

        return longest;
    }
}
```

### Dry Run

Input = [100, 4, 200, 1, 3, 2]

HashSet:

```text
{100, 4, 200, 1, 3, 2}
```

| Starting Number | Sequence                             |      Length |
| --------------: | ------------------------------------ | ----------: |
|             100 | 100                                  |           1 |
|               4 | 1, 2, 3, 4                           |           4 |
|             200 | 200                                  |           1 |
|               1 | Already part of an existing sequence | Not started |
|               3 | Already part of an existing sequence | Not started |
|               2 | Already part of an existing sequence | Not started |

Output = 4

### Complexity

- Time: O(N) average
- Space: O(N)

### Important Concept

Only start counting when:

```java
!set.contains(num - 1)
```

This avoids repeatedly counting the same sequence.

For strict worst-case analysis, HashSet operations are not guaranteed O(1), but the expected solution complexity is O(N).

---

# 7. Set Matrix Zeroes

**Platform:** LeetCode 73  
**Topic:** Arrays, Matrices, In-place Modification  
**Difficulty:** Medium

**Problem:** If an element in a matrix is zero, set its entire row and column to zero. Perform the operation in-place.

**Problem Link:** https://leetcode.com/problems/set-matrix-zeroes/

### Example

Input:

```text
matrix = [
  [1, 1, 1],
  [1, 0, 1],
  [1, 1, 1]
]
```

Output:

```text
[
  [1, 0, 1],
  [0, 0, 0],
  [1, 0, 1]
]
```

### Understanding the Logic

If matrix[1][1] is zero:

- Row 1 becomes zero.
- Column 1 becomes zero.

An optimized solution uses the first row and first column as markers.

### Logic / Steps

1. Check whether the first row originally contains zero.
2. Check whether the first column originally contains zero.
3. Traverse the remaining matrix.
4. If an element is zero, mark its row and column in the first row and column.
5. Traverse again and update elements based on the markers.
6. Finally, update the first row and first column if required.

### Java Solution

```java
class Solution {
    public void setZeroes(int[][] matrix) {
        int m = matrix.length;
        int n = matrix[0].length;

        boolean firstRow = false;
        boolean firstCol = false;

        for (int j = 0; j < n; j++) {
            if (matrix[0][j] == 0) {
                firstRow = true;
            }
        }

        for (int i = 0; i < m; i++) {
            if (matrix[i][0] == 0) {
                firstCol = true;
            }
        }

        for (int i = 1; i < m; i++) {
            for (int j = 1; j < n; j++) {
                if (matrix[i][j] == 0) {
                    matrix[i][0] = 0;
                    matrix[0][j] = 0;
                }
            }
        }

        for (int i = 1; i < m; i++) {
            for (int j = 1; j < n; j++) {
                if (matrix[i][0] == 0 ||
                    matrix[0][j] == 0) {
                    matrix[i][j] = 0;
                }
            }
        }

        if (firstRow) {
            for (int j = 0; j < n; j++) {
                matrix[0][j] = 0;
            }
        }

        if (firstCol) {
            for (int i = 0; i < m; i++) {
                matrix[i][0] = 0;
            }
        }
    }
}
```

### Dry Run

Input:

```text
1 1 1
1 0 1
1 1 1
```

Step 1 – Detect zero:

```text
Position = (1, 1)
```

Step 2 – Mark row and column:

```text
First row marker:    Column 1
First column marker: Row 1
```

Step 3 – Update matrix:

```text
1 0 1
0 0 0
1 0 1
```

### Complexity

- Time: O(M × N)
- Space: O(1) auxiliary space

### Important Concept

Using the first row and first column as markers avoids creating separate row and column arrays.

---

# 8. Rotate Image – 90° Clockwise

**Platform:** LeetCode 48  
**Topic:** Matrices, Transpose, Reversal  
**Difficulty:** Medium

**Problem:** Rotate an N × N matrix 90 degrees clockwise in-place.

**Problem Link:** https://leetcode.com/problems/rotate-image/

### Example

Input:

```text
1 2 3
4 5 6
7 8 9
```

Output:

```text
7 4 1
8 5 2
9 6 3
```

### Understanding the Logic

A 90-degree clockwise rotation can be achieved through:

1. Transposing the matrix.
2. Reversing every row.

### What Is Transpose?

Transpose converts rows into columns.

Original:

```text
1 2 3
4 5 6
7 8 9
```

Transpose:

```text
1 4 7
2 5 8
3 6 9
```

Reverse every row:

```text
7 4 1
8 5 2
9 6 3
```

### Java Solution

```java
class Solution {
    public void rotate(int[][] matrix) {
        int n = matrix.length;

        for (int i = 0; i < n; i++) {
            for (int j = i + 1; j < n; j++) {
                int temp = matrix[i][j];
                matrix[i][j] = matrix[j][i];
                matrix[j][i] = temp;
            }
        }

        for (int i = 0; i < n; i++) {
            int left = 0;
            int right = n - 1;

            while (left < right) {
                int temp = matrix[i][left];
                matrix[i][left] = matrix[i][right];
                matrix[i][right] = temp;

                left++;
                right--;
            }
        }
    }
}
```

### Dry Run

Original:

```text
1 2 3
4 5 6
7 8 9
```

After transpose:

```text
1 4 7
2 5 8
3 6 9
```

After reversing each row:

```text
7 4 1
8 5 2
9 6 3
```

### Complexity

- Time: O(N²)
- Space: O(1)

### Important Concept

Remember:

```text
90° Clockwise = Transpose + Reverse Each Row
```

This solution applies to square matrices.

---

# 9. Spiral Matrix

**Platform:** LeetCode 54  
**Topic:** Matrix Traversal, Boundary Manipulation  
**Difficulty:** Medium

**Problem:** Return all elements of a matrix in spiral order.

**Problem Link:** https://leetcode.com/problems/spiral-matrix/

### Example

Input:

```text
matrix = [
  [1, 2, 3],
  [4, 5, 6],
  [7, 8, 9]
]
```

Output:

```text
[1, 2, 3, 6, 9, 8, 7, 4, 5]
```

### Understanding Spiral Traversal

Traverse in four directions:

1. Left to Right
2. Top to Bottom
3. Right to Left
4. Bottom to Top

Maintain four boundaries:

- Top
- Bottom
- Left
- Right

### Logic / Steps

1. Initialize all four boundaries.
2. Traverse the top row.
3. Move the top boundary downward.
4. Traverse the right column.
5. Move the right boundary leftward.
6. If rows remain, traverse the bottom row in reverse.
7. Move the bottom boundary upward.
8. If columns remain, traverse the left column upward.
9. Move the left boundary rightward.
10. Repeat until the boundaries cross.

### Java Solution

```java
class Solution {
    public List<Integer> spiralOrder(int[][] matrix) {
        List<Integer> result = new ArrayList<>();

        int top = 0;
        int bottom = matrix.length - 1;
        int left = 0;
        int right = matrix[0].length - 1;

        while (top <= bottom && left <= right) {

            for (int j = left; j <= right; j++) {
                result.add(matrix[top][j]);
            }
            top++;

            for (int i = top; i <= bottom; i++) {
                result.add(matrix[i][right]);
            }
            right--;

            if (top <= bottom) {
                for (int j = right; j >= left; j--) {
                    result.add(matrix[bottom][j]);
                }
                bottom--;
            }

            if (left <= right) {
                for (int i = bottom; i >= top; i--) {
                    result.add(matrix[i][left]);
                }
                left++;
            }
        }

        return result;
    }
}
```

### Dry Run

Input:

```text
1 2 3
4 5 6
7 8 9
```

Traversal:

```text
1 → 2 → 3
          ↓
4 ← 5   6
↑       ↓
7 ← 8 ← 9
```

Output:

```text
[1, 2, 3, 6, 9, 8, 7, 4, 5]
```

### Complexity

- Time: O(M × N)
- Space: O(1) auxiliary space, excluding the result list.

### Important Concept

Boundary management is the key to solving matrix traversal problems.

---

# 10. Subarray Sum Equals K

**Platform:** LeetCode 560  
**Topic:** Arrays, Prefix Sum, HashMap  
**Difficulty:** Medium

**Problem:** Count the number of continuous subarrays whose sum equals k.

**Problem Link:** https://leetcode.com/problems/subarray-sum-equals-k/

### Example

Input:

```text
nums = [1, 1, 1]
k = 2
```

Output:

```text
2
```

Explanation:

The valid subarrays are:

```text
[1, 1]
[1, 1]
```

### Understanding Prefix Sum

Prefix sum is the cumulative sum of elements from the beginning of the array.

If:

```text
Current Prefix Sum = P
```

We need a previous prefix sum equal to:

```text
P - K
```

Because:

```text
Current Prefix - Previous Prefix = K
```

### Logic / Steps

1. Create a HashMap to store prefix sum frequencies.
2. Initially store prefix sum 0 with frequency 1.
3. Traverse the array.
4. Add the current element to prefix sum.
5. Check whether prefix sum minus k exists in the map.
6. Add its frequency to the answer.
7. Update the frequency of the current prefix sum.
8. Return the answer.

### Java Solution

```java
class Solution {
    public int subarraySum(int[] nums, int k) {
        HashMap<Integer, Integer> map = new HashMap<>();

        map.put(0, 1);

        int prefixSum = 0;
        int count = 0;

        for (int num : nums) {
            prefixSum += num;

            count += map.getOrDefault(prefixSum - k, 0);

            map.put(
                prefixSum,
                map.getOrDefault(prefixSum, 0) + 1
            );
        }

        return count;
    }
}
```

### Dry Run

Input:

```text
nums = [1, 1, 1]
k = 2
```

| Element | Prefix Sum | Required Prefix | Count |
| ------: | ---------: | --------------: | ----: |
|       1 |          1 |              -1 |     0 |
|       1 |          2 |               0 |     1 |
|       1 |          3 |               1 |     2 |

Output = 2

### Complexity

- Time: O(N) average
- Space: O(N)

### Important Concept

The initial HashMap entry is important:

```java
map.put(0, 1);
```

It handles subarrays that start from index 0.

Unlike a simple sliding window, the prefix-sum HashMap approach also works when negative numbers are present.

---

# 11. Longest Subarray with Sum K

**Platform:** GeeksforGeeks  
**Topic:** Arrays, Prefix Sum, HashMap  
**Difficulty:** Medium

**Problem:** Find the length of the longest contiguous subarray whose sum equals K.

**Problem Link:** https://www.geeksforgeeks.org/problems/longest-sub-array-with-sum-k0809/1

### Example

Input:

```text
arr = [10, 5, 2, 7, 1, -10]
k = 15
```

Output:

```text
6
```

Explanation:

The entire array sums to:

```text
10 + 5 + 2 + 7 + 1 - 10 = 15
```

Length = 6

### Understanding the Logic

Use prefix sum and HashMap.

For every current prefix sum:

```text
Required Previous Prefix = Current Prefix - K
```

If this previous prefix exists, the difference between the two indices gives a valid subarray length.

### Logic / Steps

1. Create a HashMap to store prefix sums and their earliest indices.
2. Initialize prefix sum to zero.
3. Traverse the array.
4. Update the prefix sum.
5. If prefix sum equals k, update the maximum length.
6. Check whether prefix sum minus k exists in the map.
7. Calculate the subarray length.
8. Store the prefix sum only if it is not already present.
9. Return the maximum length.

### Java Solution

```java
class Solution {
    public int longestSubarray(int[] arr, int k) {
        HashMap<Long, Integer> map = new HashMap<>();

        long prefixSum = 0;
        int maxLength = 0;

        for (int i = 0; i < arr.length; i++) {
            prefixSum += arr[i];

            if (prefixSum == k) {
                maxLength = i + 1;
            }

            long required = prefixSum - k;

            if (map.containsKey(required)) {
                maxLength = Math.max(
                    maxLength,
                    i - map.get(required)
                );
            }

            map.putIfAbsent(prefixSum, i);
        }

        return maxLength;
    }
}
```

### Dry Run

Input:

```text
arr = [10, 5, 2, 7, 1, -10]
k = 15
```

| Index | Element | Prefix Sum | Longest Length |
| ----: | ------: | ---------: | -------------: |
|     0 |      10 |         10 |              0 |
|     1 |       5 |         15 |              2 |
|     2 |       2 |         17 |              2 |
|     3 |       7 |         24 |              4 |
|     4 |       1 |         25 |              4 |
|     5 |     -10 |         15 |              6 |

Output = 6

### Complexity

- Time: O(N) average
- Space: O(N)

### Important Concept

For longest subarray problems, store the earliest index of each prefix sum.

For counting subarrays, store the frequency of each prefix sum.

This distinction is important.

---

# 12. Product of Array Except Self

**Platform:** LeetCode 238  
**Topic:** Arrays, Prefix Product, Suffix Product  
**Difficulty:** Medium

**Problem:** Return an array where each position contains the product of every other element except the element at that index.

Do not use division.

**Problem Link:** https://leetcode.com/problems/product-of-array-except-self/

### Example

Input:

```text
nums = [1, 2, 3, 4]
```

Output:

```text
[24, 12, 8, 6]
```

Explanation:

```text
Index 0: 2 × 3 × 4 = 24

Index 1: 1 × 3 × 4 = 12

Index 2: 1 × 2 × 4 = 8

Index 3: 1 × 2 × 3 = 6
```

### Understanding the Logic

For every index:

```text
Answer[i] = Product of Left Elements
          × Product of Right Elements
```

We can calculate this using prefix and suffix products.

### Logic / Steps

1. Create an answer array.
2. Initialize the first element to 1.
3. Traverse from left to right and store prefix products.
4. Maintain a suffix product while traversing from right to left.
5. Multiply each prefix product by its corresponding suffix product.
6. Return the answer.

### Java Solution

```java
class Solution {
    public int[] productExceptSelf(int[] nums) {
        int n = nums.length;
        int[] result = new int[n];

        result[0] = 1;

        for (int i = 1; i < n; i++) {
            result[i] = result[i - 1] * nums[i - 1];
        }

        int suffix = 1;

        for (int i = n - 1; i >= 0; i--) {
            result[i] *= suffix;
            suffix *= nums[i];
        }

        return result;
    }
}
```

### Dry Run

Input = [1, 2, 3, 4]

After calculating prefix products:

```text
[1, 1, 2, 6]
```

Now calculate suffix products from right to left.

| Index | Prefix | Suffix | Result |
| ----: | -----: | -----: | -----: |
|     3 |      6 |      1 |      6 |
|     2 |      2 |      4 |      8 |
|     1 |      1 |     12 |     12 |
|     0 |      1 |     24 |     24 |

Final output:

```text
[24, 12, 8, 6]
```

### Complexity

- Time: O(N)
- Space: O(1) auxiliary space, excluding the output array.

### Important Concept

Prefix and suffix techniques help solve problems involving all elements before and after a particular index.

This approach also handles zeroes without special cases.

---

# 13. Majority Element II – More Than n/3

**Platform:** LeetCode 229  
**Topic:** Arrays, Boyer-Moore Voting Algorithm  
**Difficulty:** Medium

**Problem:** Find all elements that appear more than n/3 times in an array.

**Problem Link:** https://leetcode.com/problems/majority-element-ii/

### Example

Input:

```text
nums = [3, 2, 3]
```

Output:

```text
[3]
```

Explanation:

3 appears twice.

```text
2 > 3 / 3
```

Therefore, 3 is a majority element.

### Understanding the Logic

There can be at most two elements appearing more than n/3 times.

Why?

Three different elements each appearing more than n/3 times would require more than n total positions, which is impossible.

Use an extended Boyer-Moore Voting Algorithm with two candidates.

### Logic / Steps

1. Maintain two candidates and two counters.
2. If the current number matches the first candidate, increment its count.
3. Otherwise, if it matches the second candidate, increment its count.
4. If the first count is zero, assign the current number as the first candidate.
5. Otherwise, if the second count is zero, assign it as the second candidate.
6. Otherwise, decrease both counters.
7. Verify both candidates by counting their actual occurrences.
8. Return candidates that occur more than n/3 times.

### Java Solution

```java
class Solution {
    public List<Integer> majorityElement(int[] nums) {
        int candidate1 = 0;
        int candidate2 = 1;

        int count1 = 0;
        int count2 = 0;

        for (int num : nums) {
            if (num == candidate1) {
                count1++;
            } else if (num == candidate2) {
                count2++;
            } else if (count1 == 0) {
                candidate1 = num;
                count1 = 1;
            } else if (count2 == 0) {
                candidate2 = num;
                count2 = 1;
            } else {
                count1--;
                count2--;
            }
        }

        count1 = 0;
        count2 = 0;

        for (int num : nums) {
            if (num == candidate1) {
                count1++;
            } else if (num == candidate2) {
                count2++;
            }
        }

        List<Integer> result = new ArrayList<>();

        if (count1 > nums.length / 3) {
            result.add(candidate1);
        }

        if (count2 > nums.length / 3) {
            result.add(candidate2);
        }

        return result;
    }
}
```

### Dry Run

Input = [3, 2, 3]

| Element | Candidate 1 | Count 1 | Candidate 2 | Count 2 |
| ------: | ----------: | ------: | ----------: | ------: |
|       3 |           3 |       1 |           - |       0 |
|       2 |           3 |       1 |           2 |       1 |
|       3 |           3 |       2 |           2 |       1 |

Verification:

```text
3 appears 2 times.
2 appears 1 time.

2 > 3 / 3
```

Output:

```text
[3]
```

### Complexity

- Time: O(N)
- Space: O(1) auxiliary space, excluding the result list.

### Important Concept

For majority greater than n/2, there can be at most one candidate.

For majority greater than n/3, there can be at most two candidates.

Always perform the verification pass when the problem does not guarantee that valid majority elements exist.

---

# 14. Maximum Product Subarray

**Platform:** LeetCode 152  
**Topic:** Arrays, Dynamic Programming, Greedy  
**Difficulty:** Medium

**Problem:** Find the contiguous subarray that has the largest product and return the product.

**Problem Link:** https://leetcode.com/problems/maximum-product-subarray/

### Example

Input:

```text
nums = [2, 3, -2, 4]
```

Output:

```text
6
```

Explanation:

The subarray [2, 3] produces:

```text
2 × 3 = 6
```

### Understanding the Logic

Unlike maximum subarray sum, negative numbers can change the result of multiplication.

Important observations:

- Positive × Positive = Positive
- Positive × Negative = Negative
- Negative × Negative = Positive
- Multiplying by zero resets the product.

Therefore, maintain:

- Maximum product ending at the current position.
- Minimum product ending at the current position.

The minimum is important because a negative minimum multiplied by another negative number can become a large positive value.

### Logic / Steps

1. Initialize maximum product, minimum product, and answer with the first element.
2. Traverse the remaining elements.
3. If the current element is negative, swap maximum and minimum products.
4. Calculate the new maximum product.
5. Calculate the new minimum product.
6. Update the overall maximum answer.
7. Return the answer.

### Java Solution

```java
class Solution {
    public int maxProduct(int[] nums) {
        int maxProduct = nums[0];
        int minProduct = nums[0];
        int result = nums[0];

        for (int i = 1; i < nums.length; i++) {
            int num = nums[i];

            if (num < 0) {
                int temp = maxProduct;
                maxProduct = minProduct;
                minProduct = temp;
            }

            maxProduct = Math.max(num, maxProduct * num);
            minProduct = Math.min(num, minProduct * num);

            result = Math.max(result, maxProduct);
        }

        return result;
    }
}
```

### Dry Run

Input = [2, 3, -2, 4]

| Element | Maximum Product | Minimum Product | Answer |
| ------: | --------------: | --------------: | -----: |
|       2 |               2 |               2 |      2 |
|       3 |               6 |               3 |      6 |
|      -2 |              -2 |             -12 |      6 |
|       4 |               4 |             -48 |      6 |

Output = 6

### Complexity

- Time: O(N)
- Space: O(1)

### Important Concept

For maximum product subarray problems, track both maximum and minimum products.

This is different from Kadane's maximum-sum approach.

---

# 15. Merge Intervals

**Platform:** LeetCode 56  
**Topic:** Arrays, Sorting, Intervals  
**Difficulty:** Medium

**Problem:** Given a collection of intervals, merge all overlapping intervals and return the non-overlapping intervals.

**Problem Link:** https://leetcode.com/problems/merge-intervals/

### Example

Input:

```text
intervals = [
  [1, 3],
  [2, 6],
  [8, 10],
  [15, 18]
]
```

Output:

```text
[
  [1, 6],
  [8, 10],
  [15, 18]
]
```

Explanation:

The intervals [1, 3] and [2, 6] overlap.

Therefore, they merge into:

```text
[1, 6]
```

### Understanding the Logic

Two intervals overlap when:

```text
Current Start <= Previous End
```

If they overlap, update the ending point to the maximum of both ending points.

Otherwise, add a new interval.

### Logic / Steps

1. Sort intervals by their starting values.
2. Create a result list.
3. Traverse the sorted intervals.
4. If the result is empty, add the current interval.
5. Compare the current interval with the last inserted interval.
6. If they overlap, merge them by updating the ending point.
7. Otherwise, add the current interval.
8. Convert the result into a 2D array.

### Java Solution

```java
class Solution {
    public int[][] merge(int[][] intervals) {
        Arrays.sort(intervals,
            (a, b) -> Integer.compare(a[0], b[0]));

        List<int[]> result = new ArrayList<>();

        for (int[] interval : intervals) {
            if (result.isEmpty() ||
                result.get(result.size() - 1)[1] < interval[0]) {

                result.add(interval);

            } else {
                int[] last = result.get(result.size() - 1);

                last[1] = Math.max(last[1], interval[1]);
            }
        }

        return result.toArray(new int[result.size()][]);
    }
}
```

### Dry Run

Input:

```text
[1, 3]
[2, 6]
[8, 10]
[15, 18]
```

| Current Interval | Action | Result                    |
| ---------------- | ------ | ------------------------- |
| [1, 3]           | Add    | [1, 3]                    |
| [2, 6]           | Merge  | [1, 6]                    |
| [8, 10]          | Add    | [1, 6], [8, 10]           |
| [15, 18]         | Add    | [1, 6], [8, 10], [15, 18] |

Output:

```text
[
  [1, 6],
  [8, 10],
  [15, 18]
]
```

### Complexity

- Time: O(N log N), because of sorting.
- Space: O(N) for the result.

### Important Concept

Sorting first makes interval merging much easier.

Remember:

```text
If Current Start <= Previous End:
    Merge

Otherwise:
    Add New Interval
```

For this problem, intervals that touch at an endpoint are considered overlapping.

---

# 16. Important Array Concepts and Techniques

## A. Kadane's Algorithm

Used for maximum subarray sum.

```java
currentSum = Math.max(num, currentSum + num);
maxSum = Math.max(maxSum, currentSum);
```

Problem:

- Maximum Subarray

## B. Dutch National Flag

Three-pointer technique:

```text
low | mid | high
```

Used for:

- Sorting 0s, 1s and 2s.
- In-place partitioning.

## C. Two Pointers

Used for:

- Next Permutation
- Sorting
- Array rearrangement
- Reversing sections of an array.

## D. HashSet

Stores unique elements.

```java
HashSet<Integer> set = new HashSet<>();

set.add(10);
set.contains(10);
set.remove(10);
```

Used for:

- Longest Consecutive Sequence
- Duplicate detection.

## E. Prefix Sum + HashMap

Formula:

```text
Required Prefix = Current Prefix - K
```

Used for:

- Subarray Sum Equals K
- Longest Subarray with Sum K

## F. Prefix and Suffix Products

Formula:

```text
Answer[i] = Left Product × Right Product
```

Used for:

- Product of Array Except Self.

## G. Boyer-Moore Voting Algorithm

Used for majority element problems.

| Condition     | Maximum Candidates |
| ------------- | -----------------: |
| More than n/2 |                  1 |
| More than n/3 |                  2 |

## H. Matrix Operations

| Operation        | Meaning                         |
| ---------------- | ------------------------------- |
| Transpose        | Convert rows into columns       |
| Reverse Row      | Reverse elements in every row   |
| Spiral Traversal | Traverse matrix in spiral order |
| Matrix Marking   | Use rows and columns as markers |

## I. Interval Operations

Important operations:

- Sorting intervals.
- Detecting overlap.
- Merging intervals.
- Updating interval boundaries.

## J. Complexity Revision

| Algorithm           | Time Complexity | Auxiliary Space       |
| ------------------- | --------------- | --------------------- |
| Kadane's Algorithm  | O(N)            | O(1)                  |
| Dutch National Flag | O(N)            | O(1)                  |
| Rearrange by Sign   | O(N)            | O(N)                  |
| Next Permutation    | O(N)            | O(1)                  |
| Array Leaders       | O(N)            | O(K)                  |
| Longest Consecutive | O(N) average    | O(N)                  |
| Set Matrix Zeroes   | O(M × N)        | O(1)                  |
| Rotate Image        | O(N²)           | O(1)                  |
| Spiral Matrix       | O(M × N)        | O(1) excluding output |
| Subarray Sum K      | O(N) average    | O(N)                  |
| Longest Subarray K  | O(N) average    | O(N)                  |
| Product Except Self | O(N)            | O(1) excluding output |
| Majority Element II | O(N)            | O(1)                  |
| Maximum Product     | O(N)            | O(1)                  |
| Merge Intervals     | O(N log N)      | O(N)                  |

---

# 17. Practice Checklist

Mark a problem complete only after understanding the logic and independently implementing the solution.

## Day-3 Morning – 5:00 AM

- [ ] Q1. Maximum Subarray – Kadane's Algorithm
- [ ] Q2. Sort Colors – Dutch National Flag
- [ ] Q3. Rearrange Array Elements by Sign
- [ ] Q4. Next Permutation
- [ ] Q5. Array Leaders
- [ ] Q6. Longest Consecutive Sequence
- [ ] Q7. Set Matrix Zeroes
- [ ] Q8. Rotate Image – 90° Clockwise
- [ ] Q9. Spiral Matrix
- [ ] Q10. Subarray Sum Equals K
- [ ] Q11. Longest Subarray with Sum K
- [ ] Q12. Product of Array Except Self
- [ ] Q13. Majority Element II – More Than n/3
- [ ] Q14. Maximum Product Subarray
- [ ] Q15. Merge Intervals

## Self-Assessment

After completing each question, ask yourself:

1. Can I explain the problem in my own words?
2. Can I identify the correct algorithm or pattern?
3. Can I write the Java solution without copying?
4. Can I perform a dry run?
5. Can I calculate time and space complexity?
6. Have I tested negative numbers, duplicates and edge cases?
7. Can I explain why the optimized approach works?
8. Can I solve a similar problem independently?

---

# 18. Learning Resources

## Striver – takeUforward

**YouTube Playlists:**

https://www.youtube.com/c/takeUforward/playlists

## Problem-Solving Platforms

- Striver A2Z: https://takeuforward.org/strivers-a2z-dsa-course/strivers-a2z-dsa-course-sheet-2/
- LeetCode: https://leetcode.com/
- GeeksforGeeks: https://www.geeksforgeeks.org/

---

# Final Learning Objective

After completing these 15 problems, you should understand:

- Kadane's Algorithm
- Dutch National Flag Algorithm
- Three-pointer techniques
- Array rearrangement
- Next Permutation
- Right-to-left traversal
- HashSet optimization
- Matrix manipulation
- Transpose and rotation
- Spiral matrix traversal
- Prefix Sum + HashMap
- Longest subarray techniques
- Prefix and suffix products
- Extended Boyer-Moore Voting Algorithm
- Maximum Product Subarray
- Sorting and interval merging

**Golden Rule:**

Do not memorize the code. Understand why the algorithm works and when to apply it.

**Understand → Identify Pattern → Implement → Dry Run → Analyze → Optimize → Practice Again.**

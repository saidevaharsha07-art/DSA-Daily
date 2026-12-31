# Java DSA – Day-2

## Arrays Fundamentals | Morning 5:00 AM Practice

**Learning Track:** Java DSA  
**Topic:** Arrays – Fundamentals  
**Practice Sources:** Striver A2Z, LeetCode, GeeksforGeeks  
**Session:** Morning – 5:00 AM  
**Total Problems:** 15  
**Language:** Java

---

# Table of Contents

1. [Largest Element in Array](#1-largest-element-in-array)
2. [Second Largest Element](#2-second-largest-element)
3. [Array Search – Linear Search](#3-array-search--linear-search)
4. [Check if Array Is Sorted and Rotated](#4-check-if-array-is-sorted-and-rotated)
5. [Remove Duplicates from Sorted Array](#5-remove-duplicates-from-sorted-array)
6. [Rotate Array](#6-rotate-array)
7. [Move Zeroes](#7-move-zeroes)
8. [Union of Two Sorted Arrays](#8-union-of-two-sorted-arrays)
9. [Missing Number](#9-missing-number)
10. [Max Consecutive Ones](#10-max-consecutive-ones)
11. [Single Number](#11-single-number)
12. [Find Pivot Index](#12-find-pivot-index)
13. [Two Sum](#13-two-sum)
14. [Majority Element](#14-majority-element)
15. [Best Time to Buy and Sell Stock](#15-best-time-to-buy-and-sell-stock)
16. [Important Array Concepts and Techniques](#16-important-array-concepts-and-techniques)
17. [Practice Checklist](#17-practice-checklist)
18. [Learning Resources](#18-learning-resources)

---

# 1. Largest Element in Array

**Platform:** GeeksforGeeks  
**Topic:** Arrays, Traversal  
**Difficulty:** Basic

**Problem:** Given an array, find the largest element present in it.

**Problem Link:** https://www.geeksforgeeks.org/problems/largest-element-in-array4009/1

### Example

Input:

```text
arr = [10, 5, 20, 8, 15]
```

Output:

```text
20
```

Explanation:

20 is the largest element in the array.

### Logic / Steps

1. Assume the first element is the largest.
2. Traverse the remaining array.
3. Compare every element with the current largest.
4. If a greater element is found, update the largest.
5. Return the largest element.

### Java Solution

```java
class Solution {
    public static int largest(int[] arr) {
        int max = arr[0];

        for (int i = 1; i < arr.length; i++) {
            if (arr[i] > max) {
                max = arr[i];
            }
        }

        return max;
    }
}
```

### Dry Run

Input = [10, 5, 20, 8, 15]

| Index | Element | Current Largest |
| ----: | ------: | --------------: |
|     0 |      10 |              10 |
|     1 |       5 |              10 |
|     2 |      20 |              20 |
|     3 |       8 |              20 |
|     4 |      15 |              20 |

Output = 20

### Complexity

- Time: O(N)
- Space: O(1)

### Important Concept

Never initialize the maximum value to zero when the array may contain negative numbers.

Use:

```java
int max = arr[0];
```

---

# 2. Second Largest Element

**Platform:** GeeksforGeeks  
**Topic:** Arrays, Traversal, Optimization  
**Difficulty:** Basic

**Problem:** Find the second-largest distinct element in an array. If it does not exist, return -1.

**Problem Link:** https://www.geeksforgeeks.org/problems/second-largest3735/1

### Example

Input:

```text
arr = [12, 35, 1, 10, 34, 1]
```

Output:

```text
34
```

Explanation:

- Largest = 35
- Second Largest = 34

### Logic / Steps

Maintain two variables:

- Largest
- Second Largest

1. Initialize both appropriately.
2. Traverse the array.
3. If the current element is greater than the largest, update both values.
4. Otherwise, if it is smaller than the largest but greater than the second largest, update the second largest.
5. Ignore duplicates of the largest element.

### Java Solution

```java
class Solution {
    public int getSecondLargest(int[] arr) {
        int largest = Integer.MIN_VALUE;
        int second = Integer.MIN_VALUE;

        for (int num : arr) {
            if (num > largest) {
                second = largest;
                largest = num;
            } else if (num < largest && num > second) {
                second = num;
            }
        }

        return second == Integer.MIN_VALUE ? -1 : second;
    }
}
```

### Dry Run

Input = [12, 35, 1, 10, 34]

| Element | Largest | Second Largest |
| ------: | ------: | -------------: |
|      12 |      12 |             -∞ |
|      35 |      35 |             12 |
|       1 |      35 |             12 |
|      10 |      35 |             12 |
|      34 |      35 |             34 |

Output = 34

### Complexity

- Time: O(N)
- Space: O(1)

### Important Concept

Second largest means second-largest distinct value.

For example:

```text
[10, 10, 8, 5]
```

Second largest = 8, not 10.

---

# 3. Array Search – Linear Search

**Platform:** GeeksforGeeks  
**Topic:** Arrays, Searching  
**Difficulty:** Basic

**Problem:** Given an array and a target value, find the index of the target. Return -1 if the target is not present.

**Problem Link:** https://www.geeksforgeeks.org/problems/search-an-element-in-an-array-1587115621/1

### Example

Input:

```text
arr = [10, 20, 30, 40, 50]
target = 30
```

Output:

```text
2
```

### Logic / Steps

1. Start from the first element.
2. Compare each element with the target.
3. If a match is found, return its index.
4. If the complete array is traversed without a match, return -1.

### Java Solution

```java
class Solution {
    static int search(int arr[], int x) {
        for (int i = 0; i < arr.length; i++) {
            if (arr[i] == x) {
                return i;
            }
        }

        return -1;
    }
}
```

### Dry Run

Input = [10, 20, 30, 40, 50]

Target = 30

| Index | Element | Comparison |
| ----: | ------: | ---------- |
|     0 |      10 | No match   |
|     1 |      20 | No match   |
|     2 |      30 | Match      |

Output = 2

### Complexity

- Time: O(N)
- Space: O(1)

### Important Concept

Linear search works on both sorted and unsorted arrays.

Binary search requires a sorted search space.

---

# 4. Check if Array Is Sorted and Rotated

**Platform:** LeetCode 1752  
**Topic:** Arrays, Circular Traversal  
**Difficulty:** Easy

**Problem:** Determine whether an array was originally sorted in non-decreasing order and then rotated any number of times.

**Problem Link:** https://leetcode.com/problems/check-if-array-is-sorted-and-rotated/

### Example

Input:

```text
nums = [3, 4, 5, 1, 2]
```

Output:

```text
true
```

Explanation:

The original sorted array could be:

```text
[1, 2, 3, 4, 5]
```

After rotation:

```text
[3, 4, 5, 1, 2]
```

### Logic / Steps

1. Compare every element with the next element.
2. Count how many times the current element is greater than the next element.
3. Use modulo to compare the last element with the first element.
4. If the number of drops is at most one, the array is sorted and rotated.

### Java Solution

```java
class Solution {
    public boolean check(int[] nums) {
        int count = 0;
        int n = nums.length;

        for (int i = 0; i < n; i++) {
            if (nums[i] > nums[(i + 1) % n]) {
                count++;
            }
        }

        return count <= 1;
    }
}
```

### Dry Run

Input = [3, 4, 5, 1, 2]

| Current | Next | Drop? |
| ------: | ---: | ----- |
|       3 |    4 | No    |
|       4 |    5 | No    |
|       5 |    1 | Yes   |
|       1 |    2 | No    |
|       2 |    3 | No    |

Total drops = 1

Output = true

### Complexity

- Time: O(N)
- Space: O(1)

### Important Concept

Modulo operation:

```java
(i + 1) % n
```

It allows circular traversal by returning to index 0 after the last index.

---

# 5. Remove Duplicates from Sorted Array

**Platform:** LeetCode 26  
**Topic:** Arrays, Two Pointers  
**Difficulty:** Easy

**Problem:** Remove duplicates from a sorted array in-place and return the number of unique elements.

**Problem Link:** https://leetcode.com/problems/remove-duplicates-from-sorted-array/

### Example

Input:

```text
nums = [1, 1, 2, 2, 3]
```

Output:

```text
3
```

Modified array's first three elements:

```text
[1, 2, 3]
```

### Logic / Steps

Use two pointers:

- `i` represents the position of the last unique element.
- `j` scans the array.

1. Start with the first element as unique.
2. Traverse the array using j.
3. Compare the current element with the last unique element.
4. If different, move i forward.
5. Copy the new unique element to position i.
6. Return i + 1.

### Java Solution

```java
class Solution {
    public int removeDuplicates(int[] nums) {
        if (nums.length == 0) {
            return 0;
        }

        int i = 0;

        for (int j = 1; j < nums.length; j++) {
            if (nums[j] != nums[i]) {
                i++;
                nums[i] = nums[j];
            }
        }

        return i + 1;
    }
}
```

### Dry Run

Input = [1, 1, 2, 2, 3]

|   j | nums[j] | Action       |   i |
| --: | ------: | ------------ | --: |
|   1 |       1 | Duplicate    |   0 |
|   2 |       2 | Store unique |   1 |
|   3 |       2 | Duplicate    |   1 |
|   4 |       3 | Store unique |   2 |

Final unique section:

```text
[1, 2, 3]
```

Return = 3

### Complexity

- Time: O(N)
- Space: O(1)

### Important Concept

Two pointers help modify an array without creating another array.

Only the first k positions are relevant after the operation.

---

# 6. Rotate Array

**Platform:** LeetCode 189  
**Topic:** Arrays, Reversal Algorithm  
**Difficulty:** Medium

**Problem:** Rotate an array to the right by k positions.

**Problem Link:** https://leetcode.com/problems/rotate-array/

### Example

Input:

```text
nums = [1, 2, 3, 4, 5, 6, 7]
k = 3
```

Output:

```text
[5, 6, 7, 1, 2, 3, 4]
```

### Understanding the Logic

Right rotation by 3 moves the last three elements to the beginning.

Optimized solution uses the reversal algorithm.

### Logic / Steps

1. Find effective rotation using k % n.
2. Reverse the entire array.
3. Reverse the first k elements.
4. Reverse the remaining elements.

### Java Solution

```java
class Solution {
    public void rotate(int[] nums, int k) {
        int n = nums.length;
        k %= n;

        reverse(nums, 0, n - 1);
        reverse(nums, 0, k - 1);
        reverse(nums, k, n - 1);
    }

    private void reverse(int[] nums, int left, int right) {
        while (left < right) {
            int temp = nums[left];
            nums[left] = nums[right];
            nums[right] = temp;

            left++;
            right--;
        }
    }
}
```

### Dry Run

Input:

```text
[1, 2, 3, 4, 5, 6, 7]
k = 3
```

Step 1 – Reverse entire array:

```text
[7, 6, 5, 4, 3, 2, 1]
```

Step 2 – Reverse first 3 elements:

```text
[5, 6, 7, 4, 3, 2, 1]
```

Step 3 – Reverse remaining elements:

```text
[5, 6, 7, 1, 2, 3, 4]
```

### Complexity

- Time: O(N)
- Space: O(1)

### Important Concept

Before rotating, always consider:

```java
k = k % n;
```

Because rotating an array n times returns it to its original position.

---

# 7. Move Zeroes

**Platform:** LeetCode 283  
**Topic:** Arrays, Two Pointers  
**Difficulty:** Easy

**Problem:** Move all zeroes to the end of the array while maintaining the relative order of non-zero elements.

**Problem Link:** https://leetcode.com/problems/move-zeroes/

### Example

Input:

```text
nums = [0, 1, 0, 3, 12]
```

Output:

```text
[1, 3, 12, 0, 0]
```

### Logic / Steps

1. Maintain a pointer for the next non-zero position.
2. Traverse the array.
3. Whenever a non-zero element is found, swap it with the element at the next non-zero position.
4. Move the pointer forward.
5. Continue until the array is traversed.

### Java Solution

```java
class Solution {
    public void moveZeroes(int[] nums) {
        int index = 0;

        for (int i = 0; i < nums.length; i++) {
            if (nums[i] != 0) {
                int temp = nums[i];
                nums[i] = nums[index];
                nums[index] = temp;

                index++;
            }
        }
    }
}
```

### Dry Run

Input = [0, 1, 0, 3, 12]

| Step    | Array            |
| ------- | ---------------- |
| Initial | [0, 1, 0, 3, 12] |
| Move 1  | [1, 0, 0, 3, 12] |
| Move 3  | [1, 3, 0, 0, 12] |
| Move 12 | [1, 3, 12, 0, 0] |

Output:

```text
[1, 3, 12, 0, 0]
```

### Complexity

- Time: O(N)
- Space: O(1)

### Important Concept

This is another application of the two-pointer technique.

The relative order of non-zero elements must remain unchanged.

---

# 8. Union of Two Sorted Arrays

**Platform:** GeeksforGeeks  
**Topic:** Arrays, Two Pointers, Set  
**Difficulty:** Basic

**Problem:** Find the union of two sorted arrays. The result should contain unique elements in sorted order.

**Problem Link:** https://www.geeksforgeeks.org/problems/union-of-two-sorted-arrays-1587115621/1

### Example

Input:

```text
a = [1, 2, 3, 4]
b = [2, 3, 5, 6]
```

Output:

```text
[1, 2, 3, 4, 5, 6]
```

### Understanding Union

Union means combining elements from both arrays without duplicates.

### Logic / Steps

Use two pointers:

- i for the first array.
- j for the second array.

1. Compare both current elements.
2. Select the smaller element.
3. Add it only if it is different from the last inserted element.
4. Move the corresponding pointer.
5. Continue until both arrays are processed.

### Java Solution

```java
class Solution {
    public static ArrayList<Integer> findUnion(
        int a[], int b[]) {

        ArrayList<Integer> result = new ArrayList<>();

        int i = 0;
        int j = 0;

        while (i < a.length && j < b.length) {
            int value;

            if (a[i] <= b[j]) {
                value = a[i++];
            } else {
                value = b[j++];
            }

            if (result.isEmpty() ||
                result.get(result.size() - 1) != value) {
                result.add(value);
            }
        }

        while (i < a.length) {
            if (result.isEmpty() ||
                result.get(result.size() - 1) != a[i]) {
                result.add(a[i]);
            }
            i++;
        }

        while (j < b.length) {
            if (result.isEmpty() ||
                result.get(result.size() - 1) != b[j]) {
                result.add(b[j]);
            }
            j++;
        }

        return result;
    }
}
```

### Dry Run

Input:

```text
a = [1, 2, 3]
b = [2, 3, 4]
```

| Comparison  | Selected | Result       |
| ----------- | -------: | ------------ |
| 1 vs 2      |        1 | [1]          |
| 2 vs 2      |        2 | [1, 2]       |
| 3 vs 3      |        3 | [1, 2, 3]    |
| Remaining 4 |        4 | [1, 2, 3, 4] |

Output:

```text
[1, 2, 3, 4]
```

### Complexity

- Time: O(N + M)
- Space: O(N + M) for the result

### Important Concept

For sorted arrays, the two-pointer technique is often more efficient than using a HashSet.

---

# 9. Missing Number

**Platform:** LeetCode 268  
**Topic:** Arrays, Mathematics, XOR  
**Difficulty:** Easy

**Problem:** Given an array containing n distinct numbers from the range 0 to n, find the missing number.

**Problem Link:** https://leetcode.com/problems/missing-number/

### Example

Input:

```text
nums = [3, 0, 1]
```

Output:

```text
2
```

Explanation:

The complete range is:

```text
0, 1, 2, 3
```

The missing number is 2.

### Approach 1 – Sum Formula

Formula:

```text
Expected Sum = n × (n + 1) / 2

Missing Number = Expected Sum - Actual Sum
```

### Java Solution

```java
class Solution {
    public int missingNumber(int[] nums) {
        int n = nums.length;
        long expected = (long) n * (n + 1) / 2;

        long actual = 0;

        for (int num : nums) {
            actual += num;
        }

        return (int) (expected - actual);
    }
}
```

### Dry Run

Input = [3, 0, 1]

```text
n = 3

Expected Sum = 3 × 4 / 2
             = 6

Actual Sum = 3 + 0 + 1
           = 4

Missing Number = 6 - 4
               = 2
```

### Approach 2 – XOR

Important properties:

```text
a ^ a = 0

a ^ 0 = a

a ^ b ^ a = b
```

### Java Solution – XOR

```java
class Solution {
    public int missingNumber(int[] nums) {
        int xor = nums.length;

        for (int i = 0; i < nums.length; i++) {
            xor ^= i ^ nums[i];
        }

        return xor;
    }
}
```

### Complexity

Both approaches:

- Time: O(N)
- Space: O(1)

### Important Concept

XOR is useful when numbers occur in pairs or when one number is missing from a complete range.

---

# 10. Max Consecutive Ones

**Platform:** LeetCode 485  
**Topic:** Arrays, Counting  
**Difficulty:** Easy

**Problem:** Find the maximum number of consecutive 1s in a binary array.

**Problem Link:** https://leetcode.com/problems/max-consecutive-ones/

### Example

Input:

```text
nums = [1, 1, 0, 1, 1, 1]
```

Output:

```text
3
```

Explanation:

The maximum consecutive sequence of 1s is:

```text
1, 1, 1
```

### Logic / Steps

1. Create a current counter.
2. Create a maximum counter.
3. Traverse the array.
4. If the current element is 1, increase the current counter.
5. Update the maximum counter.
6. If the element is 0, reset the current counter to zero.
7. Return the maximum.

### Java Solution

```java
class Solution {
    public int findMaxConsecutiveOnes(int[] nums) {
        int count = 0;
        int max = 0;

        for (int num : nums) {
            if (num == 1) {
                count++;
                max = Math.max(max, count);
            } else {
                count = 0;
            }
        }

        return max;
    }
}
```

### Dry Run

Input = [1, 1, 0, 1, 1, 1]

| Element | Current Count | Maximum |
| ------: | ------------: | ------: |
|       1 |             1 |       1 |
|       1 |             2 |       2 |
|       0 |             0 |       2 |
|       1 |             1 |       2 |
|       1 |             2 |       2 |
|       1 |             3 |       3 |

Output = 3

### Complexity

- Time: O(N)
- Space: O(1)

### Important Concept

This problem introduces the running counter technique.

---

# 11. Single Number

**Platform:** LeetCode 136  
**Topic:** Arrays, Bit Manipulation, XOR  
**Difficulty:** Easy

**Problem:** Every element appears twice except one element. Find the element that appears only once.

**Problem Link:** https://leetcode.com/problems/single-number/

### Example

Input:

```text
nums = [4, 1, 2, 1, 2]
```

Output:

```text
4
```

### Understanding XOR

Important properties:

```text
a ^ a = 0

a ^ 0 = a

a ^ b = b ^ a
```

Duplicate elements cancel each other.

### Logic / Steps

1. Initialize XOR with zero.
2. Traverse the entire array.
3. XOR every element with the current result.
4. All duplicate values cancel each other.
5. The remaining value is the unique element.

### Java Solution

```java
class Solution {
    public int singleNumber(int[] nums) {
        int result = 0;

        for (int num : nums) {
            result ^= num;
        }

        return result;
    }
}
```

### Dry Run

Input = [4, 1, 2, 1, 2]

```text
0 ^ 4 = 4

4 ^ 1 = 5

5 ^ 2 = 7

7 ^ 1 = 6

6 ^ 2 = 4
```

Output = 4

### Complexity

- Time: O(N)
- Space: O(1)

### Important Concept

XOR is particularly useful when every element occurs twice except one.

---

# 12. Find Pivot Index

**Platform:** LeetCode 724  
**Topic:** Arrays, Prefix Sum  
**Difficulty:** Easy

**Problem:** Find the pivot index where the sum of all elements to the left equals the sum of all elements to the right.

**Problem Link:** https://leetcode.com/problems/find-pivot-index/

### Example

Input:

```text
nums = [1, 7, 3, 6, 5, 6]
```

Output:

```text
3
```

Explanation:

At index 3:

```text
Left Sum = 1 + 7 + 3 = 11

Right Sum = 5 + 6 = 11
```

Therefore, the pivot index is 3.

### Understanding Prefix Sum

Prefix sum represents the sum of elements before a particular position.

### Logic / Steps

1. Calculate the total sum of the array.
2. Initialize left sum to zero.
3. Traverse each element.
4. Calculate the right sum as total minus left sum minus current element.
5. If left sum equals right sum, return the current index.
6. Otherwise, add the current element to left sum.
7. Return -1 if no pivot exists.

### Java Solution

```java
class Solution {
    public int pivotIndex(int[] nums) {
        int total = 0;

        for (int num : nums) {
            total += num;
        }

        int leftSum = 0;

        for (int i = 0; i < nums.length; i++) {
            int rightSum = total - leftSum - nums[i];

            if (leftSum == rightSum) {
                return i;
            }

            leftSum += nums[i];
        }

        return -1;
    }
}
```

### Dry Run

Input = [1, 7, 3, 6, 5, 6]

Total Sum = 28

| Index | Element | Left Sum | Right Sum |
| ----: | ------: | -------: | --------: |
|     0 |       1 |        0 |        27 |
|     1 |       7 |        1 |        20 |
|     2 |       3 |        8 |        17 |
|     3 |       6 |       11 |        11 |

Output = 3

### Complexity

- Time: O(N)
- Space: O(1)

### Important Concept

This is an important prefix-sum pattern.

Formula:

```text
Right Sum = Total Sum - Left Sum - Current Element
```

---

# 13. Two Sum

**Platform:** LeetCode 1  
**Topic:** Arrays, HashMap, Searching  
**Difficulty:** Easy

**Problem:** Given an array and a target value, return the indices of two numbers whose sum equals the target.

**Problem Link:** https://leetcode.com/problems/two-sum/

### Example

Input:

```text
nums = [2, 7, 11, 15]
target = 9
```

Output:

```text
[0, 1]
```

Explanation:

```text
2 + 7 = 9
```

The required indices are 0 and 1.

### Approach 1 – Brute Force

Check every possible pair.

### Java Solution

```java
class Solution {
    public int[] twoSum(int[] nums, int target) {
        for (int i = 0; i < nums.length; i++) {
            for (int j = i + 1; j < nums.length; j++) {
                if (nums[i] + nums[j] == target) {
                    return new int[]{i, j};
                }
            }
        }

        return new int[]{};
    }
}
```

Complexity:

- Time: O(N²)
- Space: O(1)

### Approach 2 – HashMap Optimization

Instead of searching for every pair, store previously visited values and their indices.

For every element:

```text
Required Number = Target - Current Number
```

Check whether the required number already exists in the HashMap.

### Java Solution – Optimized

```java
class Solution {
    public int[] twoSum(int[] nums, int target) {
        HashMap<Integer, Integer> map = new HashMap<>();

        for (int i = 0; i < nums.length; i++) {
            int required = target - nums[i];

            if (map.containsKey(required)) {
                return new int[]{map.get(required), i};
            }

            map.put(nums[i], i);
        }

        return new int[]{};
    }
}
```

### Dry Run

Input:

```text
nums = [2, 7, 11, 15]
target = 9
```

| Index | Current | Required | HashMap |
| ----: | ------: | -------: | ------- |
|     0 |       2 |        7 | {2=0}   |
|     1 |       7 |        2 | {2=0}   |

At index 1, required value 2 is already present.

Output:

```text
[0, 1]
```

### Complexity

Optimized approach:

- Time: O(N) average
- Space: O(N)

### Important Concept

Learn these HashMap operations:

```java
map.put(key, value);

map.get(key);

map.containsKey(key);

map.remove(key);
```

The HashMap approach is an example of trading extra space for faster searching.

---

# 14. Majority Element

**Platform:** LeetCode 169  
**Topic:** Arrays, Boyer-Moore Voting Algorithm  
**Difficulty:** Easy

**Problem:** Find the element that appears more than n/2 times in the array.

**Problem Link:** https://leetcode.com/problems/majority-element/

### Example

Input:

```text
nums = [2, 2, 1, 1, 1, 2, 2]
```

Output:

```text
2
```

Explanation:

2 appears four times out of seven elements.

Since:

```text
4 > 7 / 2
```

2 is the majority element.

### Understanding Boyer-Moore Voting Algorithm

The algorithm maintains:

- Candidate
- Count

If the current element matches the candidate, increase the count.

Otherwise, decrease the count.

If count becomes zero, choose a new candidate.

### Logic / Steps

1. Initialize candidate and count.
2. Traverse the array.
3. If count is zero, select the current element as candidate.
4. If the current element equals the candidate, increase count.
5. Otherwise, decrease count.
6. Return the candidate.

### Java Solution

```java
class Solution {
    public int majorityElement(int[] nums) {
        int candidate = 0;
        int count = 0;

        for (int num : nums) {
            if (count == 0) {
                candidate = num;
            }

            if (num == candidate) {
                count++;
            } else {
                count--;
            }
        }

        return candidate;
    }
}
```

### Dry Run

Input = [2, 2, 1, 1, 1, 2, 2]

| Element | Candidate | Count |
| ------: | --------: | ----: |
|       2 |         2 |     1 |
|       2 |         2 |     2 |
|       1 |         2 |     1 |
|       1 |         2 |     0 |
|       1 |         1 |     1 |
|       2 |         1 |     0 |
|       2 |         2 |     1 |

Output = 2

### Complexity

- Time: O(N)
- Space: O(1)

### Important Concept

Boyer-Moore Voting Algorithm works because a majority element occurs more than all other elements combined.

**Important:** This implementation relies on LeetCode's guarantee that a majority element always exists. If that guarantee is absent, a second pass is required to verify the candidate.

---

# 15. Best Time to Buy and Sell Stock

**Platform:** LeetCode 121  
**Topic:** Arrays, Greedy Algorithm  
**Difficulty:** Easy

**Problem:** Given daily stock prices, find the maximum profit possible by buying once and selling once on a later day.

**Problem Link:** https://leetcode.com/problems/best-time-to-buy-and-sell-stock/

### Example

Input:

```text
prices = [7, 1, 5, 3, 6, 4]
```

Output:

```text
5
```

Explanation:

Buy at price 1 and sell at price 6.

```text
Profit = 6 - 1 = 5
```

### Logic / Steps

1. Assume the first price is the minimum price.
2. Initialize maximum profit to zero.
3. Traverse the prices.
4. Calculate the profit if selling today.
5. Update the maximum profit.
6. Update the minimum price if a cheaper price is found.
7. Return the maximum profit.

### Java Solution

```java
class Solution {
    public int maxProfit(int[] prices) {
        int minPrice = Integer.MAX_VALUE;
        int maxProfit = 0;

        for (int price : prices) {
            if (price < minPrice) {
                minPrice = price;
            } else {
                maxProfit = Math.max(
                    maxProfit,
                    price - minPrice
                );
            }
        }

        return maxProfit;
    }
}
```

### Dry Run

Input = [7, 1, 5, 3, 6, 4]

| Price | Minimum Price | Current Profit | Maximum Profit |
| ----: | ------------: | -------------: | -------------: |
|     7 |             7 |              0 |              0 |
|     1 |             1 |              0 |              0 |
|     5 |             1 |              4 |              4 |
|     3 |             1 |              2 |              4 |
|     6 |             1 |              5 |              5 |
|     4 |             1 |              3 |              5 |

Output = 5

### Complexity

- Time: O(N)
- Space: O(1)

### Important Concept

This problem uses a greedy approach.

At every position, maintain the lowest buying price seen so far and calculate the best selling opportunity.

You cannot sell before buying.

---

# 16. Important Array Concepts and Techniques

## A. Array Fundamentals

An array stores multiple values of the same data type in contiguous indexed positions.

Example:

```java
int[] arr = {10, 20, 30, 40, 50};
```

Access elements:

```java
arr[0]; // 10
arr[1]; // 20
arr[4]; // 50
```

Array length:

```java
arr.length;
```

Important:

- Indexing starts from 0.
- Last valid index = length - 1.
- Array size is fixed after creation.

## B. Array Traversal

Normal for loop:

```java
for (int i = 0; i < arr.length; i++) {
    System.out.println(arr[i]);
}
```

Enhanced for loop:

```java
for (int num : arr) {
    System.out.println(num);
}
```

## C. Two Pointers

Two pointers use two indices to process an array efficiently.

Common applications:

- Removing duplicates
- Moving zeroes
- Reversing arrays
- Union of sorted arrays
- Pair-related problems

Example:

```java
int left = 0;
int right = arr.length - 1;

while (left < right) {
    int temp = arr[left];
    arr[left] = arr[right];
    arr[right] = temp;

    left++;
    right--;
}
```

## D. Prefix Sum

Prefix sum is the cumulative sum of array elements.

Example:

```text
Array       = [1, 2, 3, 4, 5]

Prefix Sum  = [1, 3, 6, 10, 15]
```

Formula:

```text
prefix[i] = prefix[i - 1] + arr[i]
```

Range sum:

```text
sum(L, R) = prefix[R] - prefix[L - 1]
```

For L = 0:

```text
sum(0, R) = prefix[R]
```

## E. HashMap

HashMap stores key-value pairs.

Example:

```java
HashMap<Integer, Integer> map = new HashMap<>();

map.put(10, 1);
map.put(20, 2);

System.out.println(map.get(10));
```

Common applications:

- Two Sum
- Frequency counting
- Duplicate detection
- Fast lookups

## F. XOR

Important properties:

```text
a ^ a = 0

a ^ 0 = a

a ^ b = b ^ a
```

Applications:

- Single Number
- Missing Number
- Bit manipulation

## G. Important Array Techniques

| Technique          | Problems                       |
| ------------------ | ------------------------------ |
| Linear Traversal   | Largest Element, Linear Search |
| Two Pointers       | Remove Duplicates, Move Zeroes |
| Reversal Algorithm | Rotate Array                   |
| Circular Traversal | Sorted and Rotated             |
| Prefix Sum         | Pivot Index                    |
| HashMap            | Two Sum                        |
| XOR                | Missing Number, Single Number  |
| Greedy             | Stock Buy and Sell             |
| Voting Algorithm   | Majority Element               |

---

# 17. Practice Checklist

Mark a problem complete only after understanding the approach and implementing it independently.

## Day-2 Morning – 5:00 AM

- [ ] Q1. Largest Element in Array
- [ ] Q2. Second Largest Element
- [ ] Q3. Array Search – Linear Search
- [ ] Q4. Check if Array Is Sorted and Rotated
- [ ] Q5. Remove Duplicates from Sorted Array
- [ ] Q6. Rotate Array
- [ ] Q7. Move Zeroes
- [ ] Q8. Union of Two Sorted Arrays
- [ ] Q9. Missing Number
- [ ] Q10. Max Consecutive Ones
- [ ] Q11. Single Number
- [ ] Q12. Find Pivot Index
- [ ] Q13. Two Sum
- [ ] Q14. Majority Element
- [ ] Q15. Best Time to Buy and Sell Stock

## Self-Assessment

After completing each question, ask yourself:

1. Can I explain the problem in my own words?
2. Can I write the Java solution without copying?
3. Do I understand why the approach works?
4. Can I identify the pattern used?
5. Can I calculate time and space complexity?
6. Have I checked edge cases?
7. Can I solve a similar problem independently?

---

# 18. Learning Resources

## Java DSA – Kunal Kushwaha

**Complete Video Playlist:**

https://www.youtube.com/playlist?list=PL9gnSGHSqcnr_DxHsP7AW9ftq0AtAyYqJ

## Problem-Solving Platforms

- Striver A2Z: https://takeuforward.org/strivers-a2z-dsa-course/strivers-a2z-dsa-course-sheet-2/
- LeetCode: https://leetcode.com/
- GeeksforGeeks: https://www.geeksforgeeks.org/

---

# Final Learning Objective

After completing these 15 problems, you should understand:

- Array creation and traversal
- Finding maximum and second maximum elements
- Linear searching
- Sorted and rotated arrays
- Two-pointer technique
- In-place array modification
- Array rotation using reversal
- Union of sorted arrays
- Missing number techniques
- Consecutive element counting
- XOR operations
- Prefix sum
- HashMap-based searching
- Boyer-Moore Voting Algorithm
- Greedy algorithms

**Golden Rule:**

Do not memorize the solution. Understand the pattern behind it.

**Understand → Implement → Dry Run → Analyze → Optimize → Practice Again.**

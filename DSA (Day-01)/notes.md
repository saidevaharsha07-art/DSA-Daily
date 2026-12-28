# Day 1 – Morning Java DSA: Number Maths & Basics

**Date:** December 25  
**Study Time:** 5:00 AM  
**Topic:** Number Maths, Basic Mathematics & Patterns  
**Language:** Java  
**Total Problems:** 15  
**Goal:** Build strong programming fundamentals, understand number properties, and learn basic mathematical algorithms.

---

## Table of Contents

1. [Count Digits](#1-count-digits)
2. [Reverse Integer](#2-reverse-integer)
3. [Palindrome Number](#3-palindrome-number)
4. [LCM and GCD](#4-lcm-and-gcd)
5. [Armstrong Numbers](#5-armstrong-numbers)
6. [Sum of All Divisors 1 to N](#6-sum-of-all-divisors-1-to-n)
7. [Check Prime Number](#7-check-prime-number)
8. [Sieve of Eratosthenes](#8-sieve-of-eratosthenes)
9. [Power of Two](#9-power-of-two)
10. [Pow(x, n)](#10-powx-n)
11. [Factorial Trailing Zeroes](#11-factorial-trailing-zeroes)
12. [Fibonacci Number](#12-fibonacci-number)
13. [Sum of First N Terms](#13-sum-of-first-n-terms)
14. [Fizz Buzz](#14-fizz-buzz)
15. [Star Pattern Loops – Solid Square](#15-star-pattern-loops--solid-square)
16. [Important Concepts and Formulas](#16-important-concepts-and-formulas)
17. [Day 1 Completion Checklist](#17-day-1-completion-checklist)
18. [Learning Resources](#18-learning-resources)

---

# 1. Count Digits

**Problem:** [GeeksforGeeks – Count Total Digits in a Number](https://www.geeksforgeeks.org/problems/count-total-digits-in-a-number/1)

### 1.1 Problem Understanding

Given a positive integer `N`, count the number of digits present in it.

**Example:**

```text
Input: N = 12345
Output: 5
```

Explanation: The number contains five digits: 1, 2, 3, 4, and 5.

### 1.2 Logic

We can count digits by repeatedly dividing the number by 10.

1. Initialize a counter to zero.
2. Divide the number by 10.
3. Increase the counter.
4. Repeat until the number becomes zero.
5. Return the counter.

### 1.3 Java Solution

```java
class Solution {
    public int countDigits(int n) {
        if (n == 0) {
            return 1;
        }

        int count = 0;

        while (n > 0) {
            count++;
            n /= 10;
        }

        return count;
    }
}
```

### 1.4 Dry Run

```text
N = 12345

12345 / 10 = 1234  -> count = 1
1234  / 10 = 123   -> count = 2
123   / 10 = 12    -> count = 3
12    / 10 = 1     -> count = 4
1     / 10 = 0     -> count = 5

Output = 5
```

### 1.5 Complexity

- Time: `O(log10 N)` – one iteration per digit.
- Space: `O(1)`.

**Important Concepts:** While loop, integer division, digit extraction.

---

# 2. Reverse Integer

**Problem:** [LeetCode 7 – Reverse Integer](https://leetcode.com/problems/reverse-integer/)

### 2.1 Problem Understanding

Given a signed 32-bit integer, reverse its digits.

If the reversed number goes outside the signed 32-bit integer range, return zero.

**Example:**

```text
Input: 123
Output: 321

Input: -123
Output: -321

Input: 120
Output: 21
```

### 2.2 Logic

To reverse a number:

1. Extract the last digit using `% 10`.
2. Add the digit to the reversed number after multiplying the current result by 10.
3. Remove the last digit using `/ 10`.
4. Continue until the original number becomes zero.
5. Check whether the result is within the 32-bit integer range.

Using `long` prevents intermediate integer overflow.

### 2.3 Java Solution

```java
class Solution {
    public int reverse(int x) {
        long reversed = 0;

        while (x != 0) {
            int digit = x % 10;

            reversed = reversed * 10 + digit;

            x /= 10;
        }

        if (reversed < Integer.MIN_VALUE ||
            reversed > Integer.MAX_VALUE) {
            return 0;
        }

        return (int) reversed;
    }
}
```

### 2.4 Dry Run

```text
Input = 123

Digit = 3
Reversed = 0 * 10 + 3 = 3

Digit = 2
Reversed = 3 * 10 + 2 = 32

Digit = 1
Reversed = 32 * 10 + 1 = 321

Output = 321
```

### 2.5 Complexity

- Time: `O(log10 |N|)`.
- Space: `O(1)`.

**Important Concepts:** Modulo, integer division, digit extraction, overflow handling, signed numbers.

---

# 3. Palindrome Number

**Problem:** [LeetCode 9 – Palindrome Number](https://leetcode.com/problems/palindrome-number/)

### 3.1 Problem Understanding

A palindrome number reads the same forward and backward.

**Example:**

```text
Input: 121
Output: true

Input: 123
Output: false

Input: -121
Output: false
```

### 3.2 Logic

A negative number cannot be a palindrome because the minus sign does not appear at the end.

1. If the number is negative, return false.
2. Store the original number.
3. Reverse the number digit by digit.
4. Compare the reversed number with the original.
5. If both are equal, the number is a palindrome.

### 3.3 Java Solution

```java
class Solution {
    public boolean isPalindrome(int x) {
        if (x < 0) {
            return false;
        }

        int original = x;
        long reversed = 0;

        while (x > 0) {
            int digit = x % 10;

            reversed = reversed * 10 + digit;

            x /= 10;
        }

        return original == reversed;
    }
}
```

### 3.4 Dry Run

```text
Input = 121

Original = 121

Extract 1 -> reversed = 1
Extract 2 -> reversed = 12
Extract 1 -> reversed = 121

Original = 121
Reversed = 121

Output = true
```

### 3.5 Complexity

- Time: `O(log10 N)`.
- Space: `O(1)`.

**Important Concepts:** Number reversal, comparison, conditional statements.

---

# 4. LCM and GCD

**Problem:** [GeeksforGeeks – LCM and GCD](https://www.geeksforgeeks.org/problems/lcm-and-gcd4516/1)

### 4.1 Problem Understanding

Given two numbers, find:

- **GCD:** Greatest Common Divisor – the largest number that divides both numbers.
- **LCM:** Least Common Multiple – the smallest positive number divisible by both numbers.

**Example:**

```text
Input:
A = 12
B = 18

Output:
GCD = 6
LCM = 36
```

### 4.2 Logic

Use the Euclidean Algorithm to calculate GCD.

The important property is:

```text
GCD(a, b) = GCD(b, a % b)
```

Continue until the second number becomes zero.

Then calculate LCM using:

```text
LCM = (A / GCD) * B
```

Dividing before multiplying reduces the risk of overflow.

### 4.3 Java Solution

```java
import java.util.*;

class Solution {
    static ArrayList<Long> lcmAndGcd(long A, long B) {
        long a = A;
        long b = B;

        while (b != 0) {
            long remainder = a % b;

            a = b;
            b = remainder;
        }

        long gcd = a;
        long lcm = (A == 0 || B == 0)
                ? 0
                : (A / gcd) * B;

        ArrayList<Long> result = new ArrayList<>();

        result.add(lcm);
        result.add(gcd);

        return result;
    }
}
```

### 4.4 Dry Run

```text
A = 12
B = 18

Step 1:
12 % 18 = 12

Step 2:
18 % 12 = 6

Step 3:
12 % 6 = 0

GCD = 6

LCM = (12 / 6) * 18
    = 2 * 18
    = 36

Output:
LCM = 36
GCD = 6
```

### 4.5 Complexity

- Time: `O(log(min(A, B)))`.
- Space: `O(1)`.

**Important Concepts:** Euclidean Algorithm, modulo, GCD, LCM, mathematical optimization.

---

# 5. Armstrong Numbers

**Problem:** [GeeksforGeeks – Armstrong Numbers](https://www.geeksforgeeks.org/problems/armstrong-numbers2727/1)

### 5.1 Problem Understanding

An Armstrong number is a number equal to the sum of its digits, each raised to the power of the total number of digits.

For a three-digit number:

```text
153 = 1³ + 5³ + 3³
153 = 1 + 125 + 27
153 = 153
```

Therefore, 153 is an Armstrong number.

**Example:**

```text
Input: 153
Output: true

Input: 123
Output: false
```

### 5.2 Logic

1. Count the number of digits.
2. Store the original number.
3. Extract each digit.
4. Raise the digit to the number of digits.
5. Add the result to the sum.
6. Compare the sum with the original number.

### 5.3 Java Solution

```java
class Solution {
    static boolean armstrongNumber(int n) {
        if (n < 0) {
            return false;
        }

        int original = n;
        int digits = String.valueOf(n).length();

        long sum = 0;

        while (n > 0) {
            int digit = n % 10;

            sum += (long) Math.pow(digit, digits);

            n /= 10;
        }

        return sum == original;
    }
}
```

### 5.4 Dry Run

```text
Input = 153

Number of digits = 3

Digit 3:
3³ = 27
Sum = 27

Digit 5:
5³ = 125
Sum = 152

Digit 1:
1³ = 1
Sum = 153

Original = 153
Sum = 153

Output = true
```

### 5.5 Complexity

- Time: `O(D)`, where D is the number of digits.
- Space: `O(1)` auxiliary space.

**Important Concepts:** Digit extraction, exponentiation, number properties.

---

# 6. Sum of All Divisors 1 to N

**Problem:** [GeeksforGeeks – Sum of All Divisors from 1 to N](https://www.geeksforgeeks.org/problems/sum-of-all-divisors-from-1-to-n4738/1)

### 6.1 Problem Understanding

Given an integer `N`, calculate the sum of the divisors of every number from `1` to `N`.

**Example:**

```text
Input: N = 4

Divisors of 1 = 1
Divisors of 2 = 1 + 2 = 3
Divisors of 3 = 1 + 3 = 4
Divisors of 4 = 1 + 2 + 4 = 7

Total = 1 + 3 + 4 + 7

Output = 15
```

### 6.2 Logic

A direct approach checks every possible divisor for every number.

An optimized approach observes that a number `i` is a divisor of:

```text
i, 2i, 3i, 4i, ...
```

Therefore, its contribution is `i` for every multiple up to `N`.

The number of multiples is:

```text
N / i
```

So the total sum is calculated by adding:

```text
i * (N / i)
```

for every `i` from 1 to N.

### 6.3 Java Solution

```java
class Solution {
    public static long sumOfDivisors(int N) {
        long sum = 0;

        for (int i = 1; i <= N; i++) {
            sum += (long) i * (N / i);
        }

        return sum;
    }
}
```

### 6.4 Dry Run

```text
N = 4

i = 1:
1 * (4 / 1) = 4

i = 2:
2 * (4 / 2) = 4

i = 3:
3 * (4 / 3) = 3

i = 4:
4 * (4 / 4) = 4

Total = 4 + 4 + 3 + 4

Output = 15
```

### 6.5 Complexity

- Time: `O(N)`.
- Space: `O(1)`.

**Important Concepts:** Divisors, multiples, contribution technique, mathematical optimization.

---

# 7. Check Prime Number

**Problem:** [GeeksforGeeks – Prime Number](https://www.geeksforgeeks.org/problems/prime-number2314/1)

### 7.1 Problem Understanding

A prime number is a natural number greater than 1 that has exactly two positive divisors:

- 1
- The number itself

**Example:**

```text
Input: 7
Output: true

Input: 9
Output: false
```

### 7.2 Logic

A brute-force approach checks all numbers from 2 to `N - 1`.

An optimized approach checks only up to the square root of N.

Why?

If a number has a divisor greater than its square root, it must also have a corresponding divisor smaller than its square root.

1. If `N <= 1`, return false.
2. Check divisors from 2 to `sqrt(N)`.
3. If any divisor divides N completely, return false.
4. Otherwise, return true.

### 7.3 Java Solution

```java
class Solution {
    static boolean isPrime(int N) {
        if (N <= 1) {
            return false;
        }

        for (int i = 2; i <= N / i; i++) {
            if (N % i == 0) {
                return false;
            }
        }

        return true;
    }
}
```

### 7.4 Dry Run

```text
N = 7

Check i = 2:
7 % 2 != 0

Check i = 3:
3 > 7 / 3
Stop checking.

No divisor found.

Output = true
```

### 7.5 Complexity

- Time: `O(√N)`.
- Space: `O(1)`.

**Important Concepts:** Prime numbers, divisibility, square root optimization.

---

# 8. Sieve of Eratosthenes

**Problem:** [GeeksforGeeks – Sieve of Eratosthenes](https://www.geeksforgeeks.org/problems/sieve-of-eratosthenes5242/1)

### 8.1 Problem Understanding

Given a number `N`, find all prime numbers smaller than or equal to N.

**Example:**

```text
Input: N = 10

Output: [2, 3, 5, 7]
```

### 8.2 Logic

Instead of checking every number separately, use an array to mark non-prime numbers.

1. Initially, assume every number is prime.
2. Mark 0 and 1 as non-prime.
3. Start from 2.
4. If a number is still prime, mark all its multiples as non-prime.
5. Start marking from its square because smaller multiples have already been handled.
6. Continue until the square root of N.
7. Collect the remaining prime numbers.

### 8.3 Java Solution

```java
import java.util.*;

class Solution {
    static ArrayList<Integer> sieveOfEratosthenes(int N) {
        boolean[] isPrime = new boolean[N + 1];

        Arrays.fill(isPrime, true);

        if (N >= 0) {
            isPrime[0] = false;
        }

        if (N >= 1) {
            isPrime[1] = false;
        }

        for (int i = 2; i <= N / i; i++) {
            if (isPrime[i]) {
                for (int j = i * i; j <= N; j += i) {
                    isPrime[j] = false;
                }
            }
        }

        ArrayList<Integer> result = new ArrayList<>();

        for (int i = 2; i <= N; i++) {
            if (isPrime[i]) {
                result.add(i);
            }
        }

        return result;
    }
}
```

### 8.4 Dry Run

```text
N = 10

Initially:
2 3 4 5 6 7 8 9 10

Multiples of 2:
Remove 4, 6, 8, 10

Multiples of 3:
Remove 9

Remaining prime numbers:
2, 3, 5, 7

Output:
[2, 3, 5, 7]
```

### 8.5 Complexity

- Time: `O(N log log N)`.
- Space: `O(N)`.

**Important Concepts:** Prime numbers, boolean arrays, marking multiples, preprocessing.

---

# 9. Power of Two

**Problem:** [LeetCode 231 – Power of Two](https://leetcode.com/problems/power-of-two/)

### 9.1 Problem Understanding

Given an integer `n`, determine whether it is a power of two.

Examples:

```text
1  = 2⁰
2  = 2¹
4  = 2²
8  = 2³
16 = 2⁴
```

**Example:**

```text
Input: 16
Output: true

Input: 12
Output: false
```

### 9.2 Logic

Use a bit manipulation technique.

A positive power of two has exactly one set bit in its binary representation.

For example:

```text
8 = 1000
7 = 0111

8 & 7 = 0000
```

Therefore:

1. Check whether `n` is positive.
2. Perform `n & (n - 1)`.
3. If the result is zero, it is a power of two.

### 9.3 Java Solution

```java
class Solution {
    public boolean isPowerOfTwo(int n) {
        return n > 0 && (n & (n - 1)) == 0;
    }
}
```

### 9.4 Dry Run

```text
n = 8

Binary of 8     = 1000
Binary of 7     = 0111

1000
0111
----
0000

Result = 0

Output = true
```

### 9.5 Complexity

- Time: `O(1)` for a fixed-width integer.
- Space: `O(1)`.

**Important Concepts:** Bitwise AND, binary representation, bit manipulation.

---

# 10. Pow(x, n)

**Problem:** [LeetCode 50 – Pow(x, n)](https://leetcode.com/problems/powx-n/)

### 10.1 Problem Understanding

Implement the power function:

```text
xⁿ
```

Return the value of `x` raised to the power `n`.

**Example:**

```text
Input:
x = 2.0
n = 10

Output:
1024.0
```

### 10.2 Logic

A simple approach multiplies x by itself n times.

An optimized approach uses Binary Exponentiation.

Key observations:

- If the exponent is even, square the base and halve the exponent.
- If the exponent is odd, multiply the result by the base and reduce the exponent.
- For negative exponents, calculate the positive power and take its reciprocal.

Use `long` for the exponent because the input can be `Integer.MIN_VALUE`.

### 10.3 Java Solution

```java
class Solution {
    public double myPow(double x, int n) {
        long power = n;

        if (power < 0) {
            x = 1 / x;
            power = -power;
        }

        double result = 1.0;

        while (power > 0) {
            if (power % 2 == 1) {
                result *= x;
            }

            x *= x;
            power /= 2;
        }

        return result;
    }
}
```

### 10.4 Dry Run

```text
x = 2
n = 10

result = 1

10 is even:
x = 4
power = 5

5 is odd:
result = 1 * 4 = 4
x = 16
power = 2

2 is even:
x = 256
power = 1

1 is odd:
result = 4 * 256 = 1024

Output = 1024
```

### 10.5 Complexity

- Time: `O(log |N|)`.
- Space: `O(1)`.

**Important Concepts:** Binary Exponentiation, exponentiation, negative powers, overflow handling.

---

# 11. Factorial Trailing Zeroes

**Problem:** [LeetCode 172 – Factorial Trailing Zeroes](https://leetcode.com/problems/factorial-trailing-zeroes/)

### 11.1 Problem Understanding

Given an integer `n`, find the number of trailing zeroes in `n!`.

A trailing zero is a zero at the end of a number.

**Example:**

```text
Input: 5

5! = 120

Output: 1
```

### 11.2 Logic

A trailing zero is created by multiplying 2 and 5.

In a factorial, there are usually more factors of 2 than factors of 5.

Therefore, count the number of factors of 5.

But some numbers contribute multiple factors:

```text
5  -> one factor of 5
10 -> one factor of 5
25 -> two factors of 5
50 -> one factor of 5
```

Formula:

```text
Count = n/5 + n/25 + n/125 + ...
```

Continue until the division becomes zero.

### 11.3 Java Solution

```java
class Solution {
    public int trailingZeroes(int n) {
        int count = 0;

        while (n > 0) {
            n /= 5;
            count += n;
        }

        return count;
    }
}
```

### 11.4 Dry Run

```text
n = 25

25 / 5 = 5
Count = 5

5 / 5 = 1
Count = 6

1 / 5 = 0
Stop.

Output = 6
```

### 11.5 Complexity

- Time: `O(log5 N)`.
- Space: `O(1)`.

**Important Concepts:** Factorials, prime factorization, mathematical counting.

---

# 12. Fibonacci Number

**Problem:** [LeetCode 509 – Fibonacci Number](https://leetcode.com/problems/fibonacci-number/)

### 12.1 Problem Understanding

The Fibonacci sequence is a sequence in which each number is the sum of the previous two numbers.

Definition:

```text
F(0) = 0
F(1) = 1

F(n) = F(n - 1) + F(n - 2)
```

Sequence:

```text
0, 1, 1, 2, 3, 5, 8, 13, 21, ...
```

**Example:**

```text
Input: n = 4
Output: 3
```

### 12.2 Logic

A recursive solution repeats calculations.

An iterative solution is more efficient:

1. Handle n = 0.
2. Initialize the first two Fibonacci values.
3. Add the previous two values.
4. Update the variables.
5. Continue until the required position.

### 12.3 Java Solution

```java
class Solution {
    public int fib(int n) {
        if (n <= 1) {
            return n;
        }

        int first = 0;
        int second = 1;

        for (int i = 2; i <= n; i++) {
            int next = first + second;

            first = second;
            second = next;
        }

        return second;
    }
}
```

### 12.4 Dry Run

```text
n = 5

first = 0
second = 1

i = 2:
next = 0 + 1 = 1

i = 3:
next = 1 + 1 = 2

i = 4:
next = 1 + 2 = 3

i = 5:
next = 2 + 3 = 5

Output = 5
```

### 12.5 Complexity

- Time: `O(N)`.
- Space: `O(1)`.

**Important Concepts:** Recurrence relation, iteration, recursion optimization, variable updates.

---

# 13. Sum of First N Terms

**Problem:** [GeeksforGeeks – Sum of First N Terms](https://www.geeksforgeeks.org/problems/sum-of-first-n-terms5843/1)

### 13.1 Problem Understanding

For this GeeksforGeeks problem, calculate the sum of cubes of the first N natural numbers.

```text
1³ + 2³ + 3³ + ... + N³
```

The mathematical formula is:

```text
Sum = (N × (N + 1) / 2)²
```

**Example:**

```text
Input: N = 3

Sum = 1³ + 2³ + 3³
    = 1 + 8 + 27
    = 36

Output: 36
```

### 13.2 Logic

Instead of calculating every cube individually:

1. Calculate the sum of the first N natural numbers.
2. Square that result.
3. Return the final sum.

Use `long` to reduce the risk of integer overflow.

### 13.3 Java Solution

```java
class Solution {
    long sumOfSeries(long N) {
        long sum = N * (N + 1) / 2;

        return sum * sum;
    }
}
```

### 13.4 Dry Run

```text
N = 3

sum = 3 * (3 + 1) / 2
    = 3 * 4 / 2
    = 6

Answer = 6 * 6
       = 36

Output = 36
```

### 13.5 Complexity

- Time: `O(1)`.
- Space: `O(1)`.

**Important Concepts:** Mathematical formulas, series, optimization.

---

# 14. Fizz Buzz

**Problem:** [LeetCode 412 – Fizz Buzz](https://leetcode.com/problems/fizz-buzz/)

### 14.1 Problem Understanding

Given an integer `n`, return a list of strings from 1 to n.

Rules:

- If divisible by 3, return `"Fizz"`.
- If divisible by 5, return `"Buzz"`.
- If divisible by both 3 and 5, return `"FizzBuzz"`.
- Otherwise, return the number as a string.

**Example:**

```text
Input: n = 5

Output:
["1", "2", "Fizz", "4", "Buzz"]
```

### 14.2 Logic

1. Loop from 1 to n.
2. Check divisibility by both 3 and 5 first.
3. Otherwise, check divisibility by 3.
4. Otherwise, check divisibility by 5.
5. If none match, convert the number to a string.
6. Add each result to the list.

Checking both first is important because numbers divisible by 15 are also divisible by 3 and 5.

### 14.3 Java Solution

```java
import java.util.*;

class Solution {
    public List<String> fizzBuzz(int n) {
        List<String> result = new ArrayList<>();

        for (int i = 1; i <= n; i++) {
            if (i % 15 == 0) {
                result.add("FizzBuzz");
            } else if (i % 3 == 0) {
                result.add("Fizz");
            } else if (i % 5 == 0) {
                result.add("Buzz");
            } else {
                result.add(String.valueOf(i));
            }
        }

        return result;
    }
}
```

### 14.4 Dry Run

```text
n = 5

i = 1 -> "1"
i = 2 -> "2"
i = 3 -> "Fizz"
i = 4 -> "4"
i = 5 -> "Buzz"

Output:
["1", "2", "Fizz", "4", "Buzz"]
```

### 14.5 Complexity

- Time: `O(N)`.
- Space: `O(N)` for the output list.

**Important Concepts:** Loops, modulo, conditional statements, String conversion.

---

# 15. Star Pattern Loops – Solid Square

**Problem:** [GeeksforGeeks – Print Square Wall](https://www.geeksforgeeks.org/problems/print-square-wall-1605682270/1)

### 15.1 Problem Understanding

Print a solid square pattern using stars.

For a given size `N`, print N rows and N columns of stars.

**Example:**

```text
Input: N = 4

Output:

* * * *
* * * *
* * * *
* * * *
```

### 15.2 Logic

Use nested loops.

- The outer loop controls the rows.
- The inner loop controls the columns.
- Print one star for every column.
- Move to the next line after each row.

### 15.3 Java Solution

```java
class Solution {
    static void printSquare(int n) {
        for (int i = 0; i < n; i++) {
            for (int j = 0; j < n; j++) {
                System.out.print("* ");
            }

            System.out.println();
        }
    }
}
```

### 15.4 Dry Run

```text
N = 3

Outer loop i = 0:
* * *

Outer loop i = 1:
* * *

Outer loop i = 2:
* * *

Output:

* * *
* * *
* * *
```

### 15.5 Complexity

- Time: `O(N²)` – N rows and N columns.
- Auxiliary space: `O(1)`.

**Important Concepts:** Nested loops, row-column traversal, pattern printing.

---

# 16. Important Concepts and Formulas

## 16.1 Digit Manipulation

| Operation           | Java Expression    | Purpose                |
| ------------------- | ------------------ | ---------------------- |
| Extract last digit  | `n % 10`           | Get the final digit    |
| Remove last digit   | `n / 10`           | Remove the final digit |
| Reverse digit order | `rev * 10 + digit` | Build reversed number  |
| Count digits        | Repeated `/ 10`    | Count number of digits |

## 16.2 GCD and LCM

```text
GCD(a, b) = GCD(b, a % b)

LCM(a, b) = (a / GCD(a, b)) * b
```

## 16.3 Prime Number

A number greater than 1 is prime if it has no divisor other than 1 and itself.

Optimization:

```text
Check divisors only up to √N
```

## 16.4 Sieve of Eratosthenes

Used to find all prime numbers up to N efficiently.

```text
Time Complexity: O(N log log N)
Space Complexity: O(N)
```

## 16.5 Bit Manipulation

For checking whether a positive number is a power of two:

```java
n > 0 && (n & (n - 1)) == 0
```

## 16.6 Binary Exponentiation

Instead of multiplying the base N times, repeatedly square the base and divide the exponent by two.

```text
Time Complexity: O(log N)
```

## 16.7 Factorial Trailing Zeroes

```text
Count = N/5 + N/25 + N/125 + ...
```

## 16.8 Fibonacci

```text
F(0) = 0
F(1) = 1

F(N) = F(N-1) + F(N-2)
```

## 16.9 Sum of Cubes

```text
1³ + 2³ + ... + N³

= (N × (N + 1) / 2)²
```

## 16.10 Nested Loops

For a solid square pattern:

```text
Outer Loop = Rows
Inner Loop = Columns

Total Operations = N × N
```

---

## 16.11 Complexity Revision

| Problem                    |   Time Complexity | Auxiliary Space |
| -------------------------- | ----------------: | --------------: |
| Count Digits               |          O(log N) |            O(1) |
| Reverse Integer            |          O(log N) |            O(1) |
| Palindrome Number          |          O(log N) |            O(1) |
| LCM and GCD                | O(log(min(A, B))) |            O(1) |
| Armstrong Numbers          |              O(D) |            O(1) |
| Sum of All Divisors 1 to N |              O(N) |            O(1) |
| Check Prime Number         |             O(√N) |            O(1) |
| Sieve of Eratosthenes      |    O(N log log N) |            O(N) |
| Power of Two               |              O(1) |            O(1) |
| Pow(x, n)                  |      O(log \|n\|) |            O(1) |
| Factorial Trailing Zeroes  |         O(log₅ N) |            O(1) |
| Fibonacci Number           |              O(N) |            O(1) |
| Sum of First N Terms       |              O(1) |            O(1) |
| Fizz Buzz                  |              O(N) |     O(N) output |
| Solid Square Pattern       |             O(N²) |            O(1) |

---

# 17. Day 1 Completion Checklist

Complete a problem only after understanding the logic and being able to write the code independently.

- [ ] Q1 – Count Digits
- [ ] Q2 – Reverse Integer
- [ ] Q3 – Palindrome Number
- [ ] Q4 – LCM and GCD
- [ ] Q5 – Armstrong Numbers
- [ ] Q6 – Sum of All Divisors 1 to N
- [ ] Q7 – Check Prime Number
- [ ] Q8 – Sieve of Eratosthenes
- [ ] Q9 – Power of Two
- [ ] Q10 – Pow(x, n)
- [ ] Q11 – Factorial Trailing Zeroes
- [ ] Q12 – Fibonacci Number
- [ ] Q13 – Sum of First N Terms
- [ ] Q14 – Fizz Buzz
- [ ] Q15 – Solid Square Pattern

### Self-Assessment

- [ ] I understand modulo and integer division.
- [ ] I can extract and reverse digits.
- [ ] I can identify palindrome and Armstrong numbers.
- [ ] I can calculate GCD using the Euclidean Algorithm.
- [ ] I understand the relationship between LCM and GCD.
- [ ] I can identify prime numbers efficiently.
- [ ] I understand how the Sieve of Eratosthenes works.
- [ ] I understand bitwise AND.
- [ ] I can implement Binary Exponentiation.
- [ ] I understand why factorial trailing zeroes depend on factors of 5.
- [ ] I can generate Fibonacci numbers iteratively.
- [ ] I can solve mathematical series using formulas.
- [ ] I can write nested loops for pattern printing.
- [ ] I can explain time and space complexity.

---

# 18. Learning Resources

### Problem Practice

| Platform      | Resource                                                 |
| ------------- | -------------------------------------------------------- |
| LeetCode      | [LeetCode Problem Set](https://leetcode.com/problemset/) |
| GeeksforGeeks | [GFG Practice](https://www.geeksforgeeks.org/explore/)   |
| Striver       | [takeUforward](https://takeuforward.org/)                |

### Java DSA Video Course

**Kunal Kushwaha – Java DSA Playlist**

[Watch the complete Java DSA playlist](https://www.youtube.com/playlist?list=PL9gnSGHSqcnr_DxHsP7AW9ftq0AtAyYqJ)

### Recommended Study Method

For every problem:

1. Read and understand the problem.
2. Try solving it without looking at the solution.
3. Write the brute-force approach if possible.
4. Understand the optimized approach.
5. Write the Java code independently.
6. Perform a dry run.
7. Analyze time and space complexity.
8. Revisit difficult questions during revision.

---

## Final Day 1 Objective

By completing these 15 problems, you should understand:

- Basic number manipulation.
- Digit extraction and reversal.
- Palindrome and Armstrong number logic.
- GCD and LCM.
- Divisors and prime numbers.
- Sieve of Eratosthenes.
- Bit manipulation.
- Binary Exponentiation.
- Factorial properties.
- Fibonacci sequence.
- Mathematical series.
- Conditional statements and nested loops.

**Day 1 Complete = 15 problems understood, coded, dry-run, and complexity analyzed.**

**Remember:** Focus on understanding the logic behind each problem. Do not memorize code without understanding why it works.

# Java DSA – Morning 5:00 AM Practice

## Basic Mathematics, Number Theory, Recursion & Patterns

**Learning Track:** Java DSA  
**Practice Sources:** Striver A2Z, LeetCode, GeeksforGeeks  
**Session:** Morning – 5:00 AM  
**Total Problems:** 15  
**Language:** Java

---

# Table of Contents

1. Count Digits
2. Reverse Integer
3. Palindrome Number
4. LCM and GCD
5. Armstrong Numbers
6. Sum of All Divisors 1 to N
7. Check Prime Number
8. Sieve of Eratosthenes
9. Power of Two
10. Pow(x, n)
11. Factorial Trailing Zeroes
12. Fibonacci Number
13. Sum of First N Terms
14. Fizz Buzz
15. Star Pattern Loops – Solid Square
16. Important Concepts and Formulas
17. Practice Checklist
18. Learning Resources

---

# 1. Count Digits

**Platform:** GeeksforGeeks  
**Topic:** Basic Mathematics  
**Difficulty:** Easy

**Problem:** Given an integer, count the total number of digits present in it.

**Problem Link:** https://www.geeksforgeeks.org/problems/count-total-digits-in-a-number/1

### Example

Input:

```text
n = 12345
```

Output:

```text
5
```

Explanation:

The number 12345 contains five digits.

### Logic / Steps

1. Take the input number.
2. If the number is zero, return 1.
3. Divide the number by 10 repeatedly.
4. Increase the digit counter after every division.
5. Stop when the number becomes zero.

### Java Solution

```java
class Solution {
    static int countDigits(int n) {
        if (n == 0) {
            return 1;
        }

        n = Math.abs(n);
        int count = 0;

        while (n > 0) {
            count++;
            n /= 10;
        }

        return count;
    }
}
```

### Dry Run

For n = 12345:

| Iteration |    n | Count |
| --------- | ---: | ----: |
| 1         | 1234 |     1 |
| 2         |  123 |     2 |
| 3         |   12 |     3 |
| 4         |    1 |     4 |
| 5         |    0 |     5 |

Output = 5

### Complexity

- Time: O(log₁₀ N)
- Space: O(1)

### Important Concept

Integer division by 10 removes the last digit.

```java
12345 / 10 = 1234
```

---

# 2. Reverse Integer

**Platform:** LeetCode  
**Topic:** Mathematics, Integer Overflow  
**Difficulty:** Medium

**Problem:** Reverse the digits of a signed 32-bit integer. If the reversed result goes outside the signed 32-bit integer range, return 0.

**Problem Link:** https://leetcode.com/problems/reverse-integer/

### Example

Input:

```text
x = 123
```

Output:

```text
321
```

Another example:

Input:

```text
x = -456
```

Output:

```text
-654
```

### Logic / Steps

1. Extract the last digit using `% 10`.
2. Add the extracted digit to the reversed number.
3. Remove the last digit using `/ 10`.
4. Repeat until the original number becomes zero.
5. Check whether adding the next digit would cause integer overflow.

### Java Solution

```java
class Solution {
    public int reverse(int x) {
        int rev = 0;

        while (x != 0) {
            int digit = x % 10;
            x /= 10;

            if (rev > Integer.MAX_VALUE / 10 ||
                (rev == Integer.MAX_VALUE / 10 && digit > 7)) {
                return 0;
            }

            if (rev < Integer.MIN_VALUE / 10 ||
                (rev == Integer.MIN_VALUE / 10 && digit < -8)) {
                return 0;
            }

            rev = rev * 10 + digit;
        }

        return rev;
    }
}
```

### Dry Run

Input = 123

| Iteration | Digit | Reversed |
| --------- | ----: | -------: |
| 1         |     3 |        3 |
| 2         |     2 |       32 |
| 3         |     1 |      321 |

Output = 321

### Complexity

- Time: O(log₁₀ N)
- Space: O(1)

### Important Concepts

- `% 10` extracts the last digit.
- `/ 10` removes the last digit.
- `rev * 10 + digit` adds a digit to the reversed number.
- `Integer.MAX_VALUE` and `Integer.MIN_VALUE` help prevent overflow.

---

# 3. Palindrome Number

**Platform:** LeetCode  
**Topic:** Mathematics, Number Reversal  
**Difficulty:** Easy

**Problem:** Determine whether a number reads the same forward and backward.

**Problem Link:** https://leetcode.com/problems/palindrome-number/

### Example

Input:

```text
x = 121
```

Output:

```text
true
```

Explanation:

121 reversed is also 121.

Another example:

Input:

```text
x = 123
```

Output:

```text
false
```

### Logic / Steps

1. Negative numbers cannot be palindromes.
2. Store the original number.
3. Reverse the number digit by digit.
4. Compare the reversed number with the original number.
5. If both are equal, return true.

### Java Solution

```java
class Solution {
    public boolean isPalindrome(int x) {
        if (x < 0) {
            return false;
        }

        int original = x;
        long rev = 0;

        while (x > 0) {
            int digit = x % 10;
            rev = rev * 10 + digit;
            x /= 10;
        }

        return original == rev;
    }
}
```

### Dry Run

Input = 121

| Iteration | Digit | Reversed |
| --------- | ----: | -------: |
| 1         |     1 |        1 |
| 2         |     2 |       12 |
| 3         |     1 |      121 |

Original = 121

Reversed = 121

Therefore, the answer is true.

### Complexity

- Time: O(log₁₀ N)
- Space: O(1)

### Important Concept

A palindrome remains identical after reversing its digits.

Examples:

- 121 → Palindrome
- 1331 → Palindrome
- 123 → Not a palindrome
- -121 → Not a palindrome

---

# 4. LCM and GCD

**Platform:** GeeksforGeeks  
**Topic:** Number Theory, Euclidean Algorithm  
**Difficulty:** Basic

**Problem:** Find the Greatest Common Divisor (GCD) and Least Common Multiple (LCM) of two numbers.

**Problem Link:** https://www.geeksforgeeks.org/problems/lcm-and-gcd4516/1

### Understanding GCD

GCD is the largest positive integer that divides two numbers without leaving a remainder.

Example:

12 and 18

Factors of 12:
1, 2, 3, 4, 6, 12

Factors of 18:
1, 2, 3, 6, 9, 18

GCD = 6

### Understanding LCM

LCM is the smallest positive number that is divisible by both numbers.

For 12 and 18:

LCM = 36

### Important Formulas

```text
GCD(a, b) = GCD(b, a % b)

LCM(a, b) = (a / GCD(a, b)) * b
```

### Java Solution – Euclidean Algorithm

```java
class Solution {
    static long gcd(long a, long b) {
        while (b != 0) {
            long temp = b;
            b = a % b;
            a = temp;
        }

        return a;
    }

    static long lcm(long a, long b) {
        if (a == 0 || b == 0) {
            return 0;
        }

        return (a / gcd(a, b)) * b;
    }
}
```

### Dry Run

Find GCD of 12 and 18.

|   a |   b | a % b |
| --: | --: | ----: |
|  12 |  18 |    12 |
|  18 |  12 |     6 |
|  12 |   6 |     0 |

GCD = 6

LCM:

```text
LCM = (12 / 6) * 18
LCM = 36
```

### Complexity

- Time: O(log(min(a, b)))
- Space: O(1)

### Important Concept

The Euclidean Algorithm is one of the most important number theory techniques used in competitive programming.

---

# 5. Armstrong Numbers

**Platform:** GeeksforGeeks  
**Topic:** Mathematics, Digit Manipulation  
**Difficulty:** Easy

**Problem:** Check whether a number is equal to the sum of its digits, each raised to the power of the total number of digits.

**Problem Link:** https://www.geeksforgeeks.org/problems/armstrong-numbers2727/1

### Example

Input:

```text
153
```

Output:

```text
true
```

Explanation:

153 contains 3 digits.

```text
1³ + 5³ + 3³

= 1 + 125 + 27

= 153
```

Therefore, 153 is an Armstrong number.

### Logic / Steps

1. Count the number of digits.
2. Store the original number.
3. Extract each digit using `% 10`.
4. Raise each digit to the digit count.
5. Add the results.
6. Compare the sum with the original number.

### Java Solution

```java
class Solution {
    static boolean armstrongNumber(int n) {
        if (n < 0) {
            return false;
        }

        int original = n;
        int digits = String.valueOf(n).length();
        int sum = 0;

        while (n > 0) {
            int digit = n % 10;
            sum += (int) Math.pow(digit, digits);
            n /= 10;
        }

        return sum == original;
    }
}
```

### Dry Run

Input = 153

| Digit | Calculation | Result |
| ----- | ----------- | -----: |
| 1     | 1³          |      1 |
| 5     | 5³          |    125 |
| 3     | 3³          |     27 |

Total = 1 + 125 + 27 = 153

Output = true

### Complexity

- Time: O(log₁₀ N)
- Space: O(1)

### Important Concept

Do not confuse Armstrong numbers with palindrome numbers.

An Armstrong number checks digit powers and their sum, while a palindrome checks whether the reversed number is equal to the original.

---

# 6. Sum of All Divisors 1 to N

**Platform:** GeeksforGeeks  
**Topic:** Mathematics, Divisors, Optimization  
**Difficulty:** Basic

**Problem:** Find the sum of the divisors of every number from 1 to N.

**Problem Link:** https://www.geeksforgeeks.org/problems/sum-of-all-divisors-from-1-to-n4738/1

### Example

Input:

```text
N = 4
```

Divisors:

```text
1 → 1
2 → 1 + 2 = 3
3 → 1 + 3 = 4
4 → 1 + 2 + 4 = 7
```

Output:

```text
15
```

Explanation:

```text
1 + 3 + 4 + 7 = 15
```

### Approach 1 – Brute Force

Check every possible divisor for every number.

```java
class Solution {
    static long sumOfDivisors(int n) {
        long sum = 0;

        for (int i = 1; i <= n; i++) {
            for (int j = 1; j <= i; j++) {
                if (i % j == 0) {
                    sum += j;
                }
            }
        }

        return sum;
    }
}
```

Complexity:

- Time: O(N²)
- Space: O(1)

### Approach 2 – Optimized Contribution Method

Instead of checking every number individually, observe that a divisor contributes to all its multiples.

For example:

1 divides 1, 2, 3, 4.
2 divides 2 and 4.
3 divides 3.
4 divides 4.

Therefore:

```text
Answer = 1 × (N / 1)
       + 2 × (N / 2)
       + 3 × (N / 3)
       + ...
       + N × (N / N)
```

### Java Solution – Optimized

```java
class Solution {
    static long sumOfDivisors(int n) {
        long sum = 0;

        for (int i = 1; i <= n; i++) {
            sum += (long) i * (n / i);
        }

        return sum;
    }
}
```

### Dry Run

N = 4

| Divisor | Multiples up to N | Contribution |
| ------: | ----------------: | -----------: |
|       1 |                 4 |    1 × 4 = 4 |
|       2 |                 2 |    2 × 2 = 4 |
|       3 |                 1 |    3 × 1 = 3 |
|       4 |                 1 |    4 × 1 = 4 |

Total = 4 + 4 + 3 + 4 = 15

### Complexity

- Time: O(N)
- Space: O(1)

### Important Concept

This is a contribution technique.

Instead of asking which divisors belong to each number, ask how many numbers each divisor contributes to.

---

# 7. Check Prime Number

**Platform:** GeeksforGeeks  
**Topic:** Number Theory, Prime Numbers  
**Difficulty:** Easy

**Problem:** Determine whether a given number is prime.

**Problem Link:** https://www.geeksforgeeks.org/problems/prime-number2314/1

### What Is a Prime Number?

A prime number is a number greater than 1 that has exactly two positive factors:

1. 1
2. The number itself

Examples:

- 2 → Prime
- 3 → Prime
- 5 → Prime
- 7 → Prime
- 9 → Not prime
- 1 → Not prime

### Logic / Steps

1. Numbers less than or equal to 1 are not prime.
2. Check possible divisors starting from 2.
3. Only check up to the square root of the number.
4. If any divisor divides the number, it is not prime.
5. Otherwise, it is prime.

### Java Solution

```java
class Solution {
    static boolean isPrime(int n) {
        if (n <= 1) {
            return false;
        }

        for (int i = 2; i <= n / i; i++) {
            if (n % i == 0) {
                return false;
            }
        }

        return true;
    }
}
```

### Why Check Only Up to Square Root?

Suppose:

```text
36 = 2 × 18
36 = 3 × 12
36 = 4 × 9
36 = 6 × 6
```

After reaching the square root, the factor pairs start repeating in reverse.

Therefore, checking beyond the square root is unnecessary.

### Complexity

- Time: O(√N)
- Space: O(1)

### Important Concept

The square-root optimization is commonly used in prime checking and divisor problems.

---

# 8. Sieve of Eratosthenes

**Platform:** GeeksforGeeks  
**Topic:** Number Theory, Prime Number Optimization  
**Difficulty:** Medium

**Problem:** Find all prime numbers up to a given number N.

**Problem Link:** https://www.geeksforgeeks.org/problems/sieve-of-eratosthenes5242/1

### Example

Input:

```text
N = 10
```

Output:

```text
2 3 5 7
```

### Understanding the Algorithm

Instead of checking every number individually for primality, eliminate multiples of prime numbers.

### Logic / Steps

1. Create a boolean array of size N + 1.
2. Initially consider every number prime.
3. Mark 0 and 1 as not prime.
4. Start from 2.
5. Mark all multiples of 2 as not prime.
6. Move to the next unmarked number.
7. Continue until the square root of N.
8. Remaining unmarked numbers are prime.

### Java Solution

```java
class Solution {
    static List<Integer> sieve(int n) {
        boolean[] prime = new boolean[n + 1];

        Arrays.fill(prime, true);

        if (n >= 0) {
            prime[0] = false;
        }

        if (n >= 1) {
            prime[1] = false;
        }

        for (int i = 2; i <= n / i; i++) {
            if (prime[i]) {
                for (int j = i * i; j <= n; j += i) {
                    prime[j] = false;
                }
            }
        }

        List<Integer> result = new ArrayList<>();

        for (int i = 2; i <= n; i++) {
            if (prime[i]) {
                result.add(i);
            }
        }

        return result;
    }
}
```

### Dry Run

N = 10

Initially:

```text
2 3 4 5 6 7 8 9 10
```

After marking multiples of 2:

```text
2 3 5 7 9
```

After marking multiples of 3:

```text
2 3 5 7
```

Final prime numbers:

```text
2, 3, 5, 7
```

### Complexity

- Time: O(N log log N)
- Space: O(N)

### Important Concept

The Sieve of Eratosthenes is useful when multiple prime-number queries need to be answered within the same range.

---

# 9. Power of Two

**Platform:** LeetCode  
**Topic:** Bit Manipulation  
**Difficulty:** Easy

**Problem:** Determine whether a given integer is a power of two.

**Problem Link:** https://leetcode.com/problems/power-of-two/

### Example

Input:

```text
n = 16
```

Output:

```text
true
```

Explanation:

```text
16 = 2⁴
```

### Understanding Bit Manipulation

Powers of two have exactly one set bit in their binary representation.

| Number | Binary |
| -----: | ------ |
|      1 | 0001   |
|      2 | 0010   |
|      4 | 0100   |
|      8 | 1000   |
|     16 | 10000  |

For a power of two:

```text
n & (n - 1) = 0
```

### Java Solution – Bit Manipulation

```java
class Solution {
    public boolean isPowerOfTwo(int n) {
        return n > 0 && (n & (n - 1)) == 0;
    }
}
```

### Example

For n = 8:

```text
8     = 1000
7     = 0111

8 & 7 = 0000
```

Therefore, 8 is a power of two.

### Complexity

- Time: O(1)
- Space: O(1)

### Important Concept

Learn these operators:

- `&` – Bitwise AND
- `|` – Bitwise OR
- `^` – Bitwise XOR
- `~` – Bitwise NOT
- `<<` – Left shift
- `>>` – Right shift

---

# 10. Pow(x, n)

**Platform:** LeetCode  
**Topic:** Binary Exponentiation, Recursion, Optimization  
**Difficulty:** Medium

**Problem:** Calculate x raised to the power n.

**Problem Link:** https://leetcode.com/problems/powx-n/

### Example

Input:

```text
x = 2.0
n = 10
```

Output:

```text
1024.0
```

Explanation:

```text
2¹⁰ = 1024
```

### Approach 1 – Brute Force

Multiply x by itself n times.

```java
double result = 1;

for (int i = 0; i < n; i++) {
    result *= x;
}
```

Time Complexity: O(N)

This approach is inefficient for large values of n.

### Approach 2 – Binary Exponentiation

Instead of multiplying n times, repeatedly square the base.

Rules:

- If the exponent is even, square the base and halve the exponent.
- If the exponent is odd, multiply the result by the base and decrease the exponent.
- For a negative exponent, calculate the reciprocal.

### Java Solution – Optimized

```java
class Solution {
    public double myPow(double x, int n) {
        long power = n;

        if (power < 0) {
            x = 1 / x;
            power = -power;
        }

        double result = 1;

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

### Dry Run

Input:

```text
x = 2
n = 10
```

| Step | Power |  Base | Result |
| ---- | ----: | ----: | -----: |
| 1    |    10 |     2 |      1 |
| 2    |     5 |     4 |      1 |
| 3    |     2 |    16 |      4 |
| 4    |     1 |   256 |      4 |
| 5    |     0 | 65536 |   1024 |

Output = 1024

### Complexity

- Time: O(log N)
- Space: O(1)

### Important Concept

Binary Exponentiation is an important optimization technique.

Also remember why `long` is used for the exponent: negating `Integer.MIN_VALUE` overflows an `int`.

---

# 11. Factorial Trailing Zeroes

**Platform:** LeetCode  
**Topic:** Mathematics, Factorials  
**Difficulty:** Medium

**Problem:** Find the number of trailing zeroes in n factorial.

**Problem Link:** https://leetcode.com/problems/factorial-trailing-zeroes/

### Example

Input:

```text
n = 10
```

Output:

```text
2
```

Explanation:

```text
10! = 3628800
```

There are two trailing zeroes.

### Understanding the Logic

A trailing zero is created by multiplying:

```text
10 = 2 × 5
```

In a factorial, factors of 2 are more common than factors of 5.

Therefore, count the number of factors of 5.

### Formula

```text
Trailing Zeroes = n/5 + n/25 + n/125 + ...
```

Continue until the divisor becomes greater than n.

### Java Solution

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

### Dry Run

Input = 100

| Division | Result |
| -------- | -----: |
| 100 / 5  |     20 |
| 20 / 5   |      4 |
| 4 / 5    |      0 |

Total:

```text
20 + 4 = 24
```

Output = 24

### Complexity

- Time: O(log₅ N)
- Space: O(1)

### Important Concept

Never calculate the complete factorial to solve this problem.

Factorial values become extremely large. Counting factors of 5 is sufficient.

---

# 12. Fibonacci Number

**Platform:** LeetCode  
**Topic:** Recursion, Dynamic Programming  
**Difficulty:** Easy

**Problem:** Find the nth Fibonacci number.

**Problem Link:** https://leetcode.com/problems/fibonacci-number/

### Understanding Fibonacci Series

Each number is the sum of the previous two numbers.

```text
0, 1, 1, 2, 3, 5, 8, 13, 21, 34...
```

### Formula

```text
F(0) = 0
F(1) = 1

F(n) = F(n - 1) + F(n - 2)
```

### Example

Input:

```text
n = 5
```

Output:

```text
5
```

Explanation:

```text
F(0) = 0
F(1) = 1
F(2) = 1
F(3) = 2
F(4) = 3
F(5) = 5
```

### Approach 1 – Recursion

```java
class Solution {
    public int fib(int n) {
        if (n <= 1) {
            return n;
        }

        return fib(n - 1) + fib(n - 2);
    }
}
```

Complexity:

- Time: O(2^N), approximately
- Space: O(N) recursion stack

### Approach 2 – Iterative Optimization

```java
class Solution {
    public int fib(int n) {
        if (n <= 1) {
            return n;
        }

        int a = 0;
        int b = 1;

        for (int i = 2; i <= n; i++) {
            int c = a + b;
            a = b;
            b = c;
        }

        return b;
    }
}
```

### Dry Run

Input = 5

| Iteration |   a |   b |   c |
| --------- | --: | --: | --: |
| Initial   |   0 |   1 |   - |
| 2         |   1 |   1 |   1 |
| 3         |   1 |   2 |   2 |
| 4         |   2 |   3 |   3 |
| 5         |   3 |   5 |   5 |

Output = 5

### Complexity

Optimized approach:

- Time: O(N)
- Space: O(1)

### Important Concept

Understand the difference between:

- Recursion
- Iteration
- Memoization
- Tabulation
- Space optimization

---

# 13. Sum of First N Terms

**Platform:** GeeksforGeeks  
**Topic:** Recursion, Mathematical Series  
**Difficulty:** Basic

**Problem:** Find the sum of the cubes of the first N natural numbers using recursion.

**Problem Link:** https://www.geeksforgeeks.org/problems/sum-of-first-n-terms5843/1

### Understanding the Series

```text
1³ + 2³ + 3³ + 4³ + ... + N³
```

### Example

Input:

```text
N = 4
```

Output:

```text
100
```

Explanation:

```text
1³ + 2³ + 3³ + 4³

= 1 + 8 + 27 + 64

= 100
```

### Recursion Logic

1. If n becomes 0, return 0.
2. Calculate the cube of n.
3. Add the result of the previous recursive call.
4. Continue until the base condition is reached.

### Java Solution – Recursion

```java
class Solution {
    static long sumOfSeries(long n) {
        if (n == 0) {
            return 0;
        }

        return n * n * n + sumOfSeries(n - 1);
    }
}
```

### Dry Run

For N = 3:

```text
sum(3)
= 3³ + sum(2)

= 27 + 2³ + sum(1)

= 27 + 8 + 1³ + sum(0)

= 27 + 8 + 1 + 0

= 36
```

### Mathematical Formula

```text
1³ + 2³ + ... + N³

= [N × (N + 1) / 2]²
```

### Complexity

Recursive approach:

- Time: O(N)
- Space: O(N) recursion stack

### Important Concept

Every recursive solution needs:

1. A base case.
2. A recursive call.
3. Progress toward the base case.

Be careful with large N because the recursive call stack can become deep and intermediate calculations can overflow.

---

# 14. Fizz Buzz

**Platform:** LeetCode  
**Topic:** Loops, Conditional Statements, Strings  
**Difficulty:** Easy

**Problem:** For every number from 1 to n:

- If divisible by 3, return "Fizz".
- If divisible by 5, return "Buzz".
- If divisible by both 3 and 5, return "FizzBuzz".
- Otherwise, return the number as a string.

**Problem Link:** https://leetcode.com/problems/fizz-buzz/

### Example

Input:

```text
n = 5
```

Output:

```text
["1", "2", "Fizz", "4", "Buzz"]
```

### Logic / Steps

1. Create an empty list of strings.
2. Run a loop from 1 to n.
3. Check divisibility by both 3 and 5 first.
4. Otherwise check divisibility by 3.
5. Otherwise check divisibility by 5.
6. If none match, convert the number into a string.
7. Return the list.

### Java Solution

```java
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

### Dry Run

Input = 15

| Number | Condition            | Result   |
| -----: | -------------------- | -------- |
|      1 | None                 | 1        |
|      2 | None                 | 2        |
|      3 | Divisible by 3       | Fizz     |
|      5 | Divisible by 5       | Buzz     |
|      9 | Divisible by 3       | Fizz     |
|     10 | Divisible by 5       | Buzz     |
|     15 | Divisible by 3 and 5 | FizzBuzz |

### Complexity

- Time: O(N)
- Space: O(N) for the output list

### Important Concept

Always check the most specific condition first.

If you check divisibility by 3 before checking divisibility by 15, multiples of 15 will incorrectly become Fizz.

---

# 15. Star Pattern Loops – Solid Square

**Platform:** GeeksforGeeks  
**Topic:** Patterns, Nested Loops  
**Difficulty:** Easy

**Problem:** Print a solid square pattern using stars.

**Problem Link:** https://www.geeksforgeeks.org/problems/print-square-wall-1605682270/1

### Example

Input:

```text
n = 4
```

Output:

```text
****
****
****
****
```

### Understanding Nested Loops

A solid square contains:

- N rows.
- N columns.
- N × N stars.

### Logic / Steps

1. Start an outer loop for rows.
2. Start an inner loop for columns.
3. Print one star during every inner-loop iteration.
4. After each row, move to the next line.
5. Repeat until all rows are completed.

### Java Solution

```java
class Solution {
    static void printSquare(int n) {
        for (int i = 0; i < n; i++) {
            for (int j = 0; j < n; j++) {
                System.out.print("*");
            }

            System.out.println();
        }
    }
}
```

### Dry Run

Input = 3

| Outer Loop (Rows) | Inner Loop (Columns) | Output |
| ----------------: | -------------------- | ------ |
|                 1 | 3 iterations         | \*\*\* |
|                 2 | 3 iterations         | \*\*\* |
|                 3 | 3 iterations         | \*\*\* |

Output:

```text
***
***
***
```

### Complexity

- Time: O(N²)
- Space: O(1), excluding output storage

### Important Concept

Outer loop = Rows

Inner loop = Columns

This concept is the foundation of pattern programming.

---

# 16. Important Concepts and Formulas

## A. Digit Manipulation

| Operation          | Java                    |
| ------------------ | ----------------------- |
| Extract last digit | `n % 10`                |
| Remove last digit  | `n / 10`                |
| Reverse number     | `rev * 10 + digit`      |
| Count digits       | Repeated division by 10 |
| Check even         | `n % 2 == 0`            |
| Check odd          | `n % 2 != 0`            |

## B. Number Theory

| Concept                | Formula                    |
| ---------------------- | -------------------------- |
| GCD                    | Euclidean Algorithm        |
| LCM                    | `(a / gcd(a,b)) * b`       |
| Prime check            | Test divisors up to √N     |
| Armstrong              | Sum of digit powers        |
| Factorial zeroes       | `n/5 + n/25 + n/125 + ...` |
| Sum of natural numbers | `n(n+1)/2`                 |
| Sum of squares         | `n(n+1)(2n+1)/6`           |
| Sum of cubes           | `[n(n+1)/2]²`              |

## C. Bit Manipulation

| Operation | Meaning     |
| --------- | ----------- | ---------- |
| `&`       | Bitwise AND |
| `         | `           | Bitwise OR |
| `^`       | Bitwise XOR |
| `~`       | Bitwise NOT |
| `<<`      | Left shift  |
| `>>`      | Right shift |

Power of two:

```java
n > 0 && (n & (n - 1)) == 0
```

## D. Recursion

Every recursive function should contain:

```text
1. Base Condition
2. Recursive Function Call
3. Progress Toward Base Condition
```

Example:

```java
static int factorial(int n) {
    if (n == 0) {
        return 1;
    }

    return n * factorial(n - 1);
}
```

## E. Loop Patterns

| Pattern          | Loop Structure        |
| ---------------- | --------------------- |
| Single loop      | One loop              |
| Square pattern   | Two nested loops      |
| Triangle pattern | Two nested loops      |
| Pyramid pattern  | Multiple nested loops |

---

# 17. Practice Checklist

Mark a problem complete only after understanding the logic and independently implementing the solution.

## Morning 5:00 AM – Progress Tracker

- [ ] Q1. Count Digits
- [ ] Q2. Reverse Integer
- [ ] Q3. Palindrome Number
- [ ] Q4. LCM and GCD
- [ ] Q5. Armstrong Numbers
- [ ] Q6. Sum of All Divisors 1 to N
- [ ] Q7. Check Prime Number
- [ ] Q8. Sieve of Eratosthenes
- [ ] Q9. Power of Two
- [ ] Q10. Pow(x, n)
- [ ] Q11. Factorial Trailing Zeroes
- [ ] Q12. Fibonacci Number
- [ ] Q13. Sum of First N Terms
- [ ] Q14. Fizz Buzz
- [ ] Q15. Star Pattern Loops

## Self-Assessment

After completing each question, ask yourself:

1. Can I explain the problem without looking at the solution?
2. Can I write the Java code independently?
3. Do I understand why this approach works?
4. Can I calculate its time and space complexity?
5. Have I tested edge cases?
6. Can I solve a similar problem using the same concept?

---

# 18. Learning Resources

### Java DSA – Kunal Kushwaha

**Complete Video Playlist:**

https://www.youtube.com/playlist?list=PL9gnSGHSqcnr_DxHsP7AW9ftq0AtAyYqJ

### Problem-Solving Platforms

- Striver A2Z: https://takeuforward.org/strivers-a2z-dsa-course/strivers-a2z-dsa-course-sheet-2/
- LeetCode: https://leetcode.com/
- GeeksforGeeks: https://www.geeksforgeeks.org/

---

# Final Learning Objective

By completing these 15 problems, you should understand:

- Digit extraction and manipulation
- Number reversal and palindrome checking
- GCD and LCM
- Armstrong numbers
- Divisors and prime numbers
- Sieve optimization
- Bit manipulation
- Binary exponentiation
- Factorial properties
- Fibonacci and recursion
- Mathematical series
- Conditional statements
- Nested loops and pattern printing

**Golden Rule:**

Don't measure your progress by how many solutions you copy. Measure it by how many problems you can solve independently.

**Understand → Implement → Dry Run → Optimize → Practice Again.**

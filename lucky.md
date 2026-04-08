# Nearly Lucky Number 

## 1. Introduction

A **lucky number** is defined as a number whose decimal representation contains **only the digits 4 and 7**. These numbers are considered special in this problem.

Examples of lucky numbers:

* 4
* 7
* 44
* 47
* 74
* 777

Numbers such as **5, 17, 467** are not lucky because they contain digits other than **4** and **7**.

A number **n** is called a **nearly lucky number** if the **count of lucky digits (4 or 7) in the number itself is a lucky number**.

---

## 2. Problem Statement

Given a number **n (1 ≤ n ≤ 10¹⁸)**, determine whether it is a **nearly lucky number**.

### Input

A single integer **n**.

### Output

Print:

* `"YES"` if the number is **nearly lucky**
* `"NO"` otherwise

---

## 3. Approach

To solve the problem, follow these steps:

1. **Read the number as a string**

   * The number can be very large (up to (10^{18})), so handling it as a string simplifies digit processing.

2. **Count the lucky digits**

   * Iterate through each digit of the number.
   * Count how many digits are **4 or 7**.

3. **Check if the count is a lucky number**

   * A number is lucky if **all of its digits are either 4 or 7**.

4. **Output the result**

   * If the count is lucky → print **YES**
   * Otherwise → print **NO**

---

## 4. Algorithm

1. Read input `n` as a string.
2. Initialize `countLucky = 0`.
3. Traverse each digit in the string.
4. If the digit is `4` or `7`, increment the counter.
5. Check if the counter itself is a lucky number.
6. Print `"YES"` if true, otherwise `"NO"`.

---


## 6. Example

### Example 1

Input

```
40047
```

Lucky digits: **4, 4, 7**

Count = **3**

Since **3 is not a lucky number**, the output is:

```
NO
```

---

### Example 2

Input

```
7747774
```

Lucky digits count = **7**

Since **7 is a lucky number**, the output is:

```
YES
```

---

### Example 3

Input

```
1000000000000000000
```

Lucky digits count = **0**

Since **0 is not a lucky number**, the output is:

```
NO
```

---

## 7. Time Complexity

The algorithm scans the digits of the number once.

* Let **d** be the number of digits in `n`
* Maximum **d = 18**

Therefore:

**Time Complexity:**

```
O(d)
```

**Space Complexity:**

```
O(1)
```

The solution is efficient and works easily within the problem constraints.

---

## 8. Conclusion

The problem demonstrates a simple use of **string processing and digit analysis**. By counting the occurrence of specific digits (4 and 7) and verifying whether the count itself satisfies the lucky number condition, we can efficiently determine whether a number is **nearly lucky**.


![alt text](./Asset/image-3.png)
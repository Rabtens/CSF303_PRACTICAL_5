# Magic Numbers Problem Report

## Problem Description
A **magic number** is defined as a number formed by concatenating the numbers **1**, **14**, and **144**.  
Each of these numbers can be used any number of times.

Examples of magic numbers:
- 14144
- 141414
- 1411

Examples of numbers that are **not magic numbers**:
- 1444
- 514
- 414

Given an integer **n**, the task is to determine whether the number is a magic number.

---

## Input
- A single integer **n**
- Constraint:  
  `1 ≤ n ≤ 10^9`
- The number does **not contain leading zeros**.

Example:
```

114114

```

---

## Output
- Print **"YES"** if the number is a magic number.
- Print **"NO"** otherwise.

Example:
```

YES

````

---

## Approach
To solve the problem, we check whether the given number can be formed using the valid patterns:

- `1`
- `14`
- `144`

### Steps
1. Convert the number into a **string** for easier pattern checking.
2. Traverse the string from **left to right**.
3. At each position check:
   - If the substring is `"144"` → move forward by 3 characters.
   - Else if the substring is `"14"` → move forward by 2 characters.
   - Else if the substring is `"1"` → move forward by 1 character.
4. If none of the patterns match, the number is **not magic**.
5. If the entire string is successfully parsed, the number is **magic**.

---

## Algorithm
1. Read the number as a string.
2. Start iterating from index `0`.
3. Check the patterns in order:
   - `"144"`
   - `"14"`
   - `"1"`
4. If a pattern matches, move the index accordingly.
5. If no pattern matches, print **NO**.
6. If the loop finishes successfully, print **YES**.

---

## Example Walkthrough

### Example 1

Input:

```
114114
```

Breakdown:

```
1 | 14 | 1 | 14
```

All segments are valid → **YES**

---

### Example 2

Input:

```
1111
```

Breakdown:

```
1 | 1 | 1 | 1
```

All segments valid → **YES**

---

### Example 3

Input:

```
441231
```

Starts with `4`, which is not allowed → **NO**

---

## Time Complexity

* **O(n)** where `n` is the number of digits in the number.

## Space Complexity

* **O(1)** (constant extra space)

---

## Conclusion

The problem can be efficiently solved by scanning the number and verifying whether it is composed only of the valid patterns `1`, `14`, and `144`. If the entire number can be formed using these patterns, it is considered a **magic number**.

![alt text](./Asset/image-4.png)
# A. Insomnia Cure

## Problem Description
A princess cannot fall asleep and imagines fighting dragons. Each dragon may suffer damage based on certain rules:

- Every **k-th** dragon gets punched with a frying pan.
- Every **l-th** dragon gets its tail shut in a balcony door.
- Every **m-th** dragon gets its paws trampled.
- Every **n-th** dragon gets threatened and runs away.

A dragon is considered **damaged** if it is affected by **any one** of these conditions.

Given the total number of dragons **d**, determine how many dragons are damaged.

---

## Input
Five integers are given, each on a separate line:

```

k
l
m
n
d

```

Where:

- **k, l, m, n** → conditions for damaging dragons
- **d** → total number of dragons

Constraints:

```

1 ≤ k, l, m, n ≤ 10
1 ≤ d ≤ 100000

```

---

## Output
Print a single integer representing the **number of damaged dragons**.

---

## Key Idea
A dragon is damaged if its number is divisible by **k**, **l**, **m**, or **n**.

For each dragon number **i (1 to d)**:

If:

```

i % k == 0
or i % l == 0
or i % m == 0
or i % n == 0

````

then that dragon is damaged.

---

## Algorithm
1. Read integers **k, l, m, n, d**.
2. Initialize **count = 0**.
3. Loop from **1 to d**.
4. For each dragon **i**:
   - Check if **i is divisible by k, l, m, or n**.
   - If yes, increase **count**.
5. Print **count**.

---

## Example 1

### Input

```
1
2
3
4
12
```

### Explanation

Since **k = 1**, every dragon number is divisible by **1**.

All dragons are damaged.

### Output

```
12
```

---

## Example 2

### Input

```
2
3
4
5
24
```

Dragons that **escape** damage:

```
1, 7, 11, 13, 17, 19, 23
```

Total dragons = **24**

Escaped = **7**

Damaged:

```
24 - 7 = 17
```

### Output

```
17
```

---

## Time Complexity

```
O(d)
```

We check each dragon once.

---

## Space Complexity

```
O(1)
```

Only a few variables are used.

---

## Conclusion

The problem is solved by checking whether each dragon number is divisible by **k, l, m, or n**. If any condition is satisfied, the dragon is counted as damaged.

![alt text](./Asset/image-1.png)
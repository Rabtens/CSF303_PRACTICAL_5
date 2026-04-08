# A. Beautiful Matrix

## Problem Description
we are given a **5 × 5 matrix** that contains **24 zeros and exactly one number 1**.

A matrix is considered **beautiful** if the number **1** is located in the **center cell**, which is position:

```

(3, 3)

```

can perform the following moves:

1. Swap two **neighboring rows**.
2. Swap two **neighboring columns**.

Each swap counts as **one move**.

The task is to determine the **minimum number of moves** needed to move the number **1** to the center of the matrix.

---

## Input
The input consists of **5 lines**, each containing **5 integers**.

```

0 0 0 0 0
0 0 0 0 1
0 0 0 0 0
0 0 0 0 0
0 0 0 0 0

```

The matrix contains:

- **24 zeros**
- **1 occurrence of the number 1**

---

## Output
Print a **single integer** representing the **minimum number of moves** required to move the **1** to the center of the matrix.

---

## Key Idea
To move the number **1** to position **(3,3)**, we calculate the **distance** between its current position and the center.

We use **Manhattan Distance**:

```

moves = |row - 3| + |column - 3|

```

Where:
- **row** → current row position of `1`
- **column** → current column position of `1`

This works because each swap moves the `1` **one step closer horizontally or vertically**.

---

## Algorithm
1. Read the **5 × 5 matrix**.
2. Find the position **(row, column)** of the number **1**.
3. Compute:

```

moves = |row - 3| + |column - 3|

````

4. Print the result.

---

## Example 1

### Input

```
0 0 0 0 0
0 0 0 0 1
0 0 0 0 0
0 0 0 0 0
0 0 0 0 0
```

Position of **1**:

```
(2,5)
```

Calculation:

```
|2 - 3| + |5 - 3|
= 1 + 2
= 3
```

### Output

```
3
```

---

## Example 2

### Input

```
0 0 0 0 0
0 0 0 0 0
0 1 0 0 0
0 0 0 0 0
0 0 0 0 0
```

Position of **1**:

```
(3,2)
```

Calculation:

```
|3 - 3| + |2 - 3|
= 0 + 1
= 1
```

### Output

```
1
```

---

## Time Complexity

```
O(25) ≈ O(1)
```

We only check **25 elements** in the matrix.

---

## Space Complexity

```
O(1)
```

No extra memory is required.

---

## Conclusion

The minimum number of moves required to make the matrix beautiful is the **Manhattan distance between the current position of 1 and the center (3,3)**.

![alt text](./Asset/image-6.png)

# A. Young Physicist

## Problem Description
A student named Vasya was given a physics task. The body is located at coordinates **(0,0,0)** in space, and several forces act on it. Each force is represented as a vector with **x, y, and z components**.

The body will be **in equilibrium** if the **sum of all force vectors equals (0,0,0)**.  
If the total force is not zero, the body will move.

The task is to determine whether the body is in equilibrium.

---

## Input
- The first line contains an integer **n** (1 ≤ n ≤ 100) representing the number of force vectors.
- The next **n lines** each contain **three integers**:
  
```

xi yi zi

```

where:
- **xi** → force component along x-axis
- **yi** → force component along y-axis
- **zi** → force component along z-axis

Constraints:

```

-100 ≤ xi, yi, zi ≤ 100

```

---

## Output
Print:

- **"YES"** if the body is in equilibrium.
- **"NO"** if the body is not in equilibrium.

---

## Key Idea
To check equilibrium, calculate the sum of all vector components:

```

sumX = x1 + x2 + ... + xn
sumY = y1 + y2 + ... + yn
sumZ = z1 + z2 + ... + zn

```

If:

```

sumX = 0
sumY = 0
sumZ = 0

````

then the body is in equilibrium.

---

## Algorithm
1. Read integer **n**.
2. Initialize **sumX, sumY, sumZ = 0**.
3. For each vector:
   - Read **x, y, z**.
   - Add them to **sumX, sumY, sumZ**.
4. After the loop:
   - If all three sums are **0**, print **"YES"**.
   - Otherwise print **"NO"**.

---

## Example 1

### Input

```
3
4 1 7
-2 4 -1
1 -5 -3
```

### Calculation

```
sumX = 4 + (-2) + 1 = 3
sumY = 1 + 4 + (-5) = 0
sumZ = 7 + (-1) + (-3) = 3
```

Since not all sums are zero → **Output:**

```
NO
```

---

## Example 2

### Input

```
3
3 -1 7
-5 2 -4
2 -1 -3
```

### Calculation

```
sumX = 3 + (-5) + 2 = 0
sumY = -1 + 2 + (-1) = 0
sumZ = 7 + (-4) + (-3) = 0
```

All sums are zero → **Output:**

```
YES
```

---

## Time Complexity

```
O(n)
```

The program loops through the vectors once.

---

## Space Complexity

```
O(1)
```

Only a few variables are used regardless of input size.

---

## Conclusion

The problem is solved by checking whether the **sum of all force vectors equals zero in all three directions**. If the net force is zero, the body remains **in equilibrium**.

![alt text](./Asset/image.png)


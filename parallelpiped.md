
# Parallelepiped - Code Report

## Overview

The **Parallelepiped** program calculates the sum of all edges of a rectangular parallelepiped (3D box) given the products of three pairs of its dimensions.

---

## Code Analysis

### 1. **Header Files and Namespaces**

```cpp
#include<iostream>
#include<cmath>
using namespace std;
```

| Component              | Purpose                                                         |
| ---------------------- | --------------------------------------------------------------- |
| `#include<iostream>`   | Provides input/output stream functionality (`cin`, `cout`)      |
| `#include<cmath>`      | Provides mathematical functions like `sqrt()` and `round()`     |
| `using namespace std;` | Allows use of standard library functions without `std::` prefix |

---

### 2. **Main Function with Mathematical Logic**

```cpp
int main() {
    long long ab, bc, ac;
    cin >> ab >> bc >> ac;

    // ab = a*b, bc = b*c, ac = a*c
    // a*b * a*c / b*c = a^2  =>  a = sqrt(ab*ac/bc)
    long long a = round(sqrt((double)ab * ac / bc));
    long long b = ab / a;
    long long c = bc / b;

    cout << 4 * (a + b + c) << endl;
}
```

#### Purpose

Determines the three dimensions (a, b, c) of a parallelepiped from the products of pairs of dimensions, then calculates the total sum of all edges.

#### Step-by-Step Explanation

| Line(s) | Code                                               | Explanation                                                                                             |
| ------- | -------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| 1-2     | `long long ab, bc, ac;`                            | Declares three variables to store the products of dimension pairs (uses `long long` for larger numbers) |
| 3       | `cin >> ab >> bc >> ac;`                           | Reads three products from user input                                                                    |
| 6       | `// ab = a*b, bc = b*c, ac = a*c`                  | Comment explaining what each input represents                                                           |
| 7       | `// a*b * a*c / b*c = a^2`                         | Mathematical derivation: (ab × ac) / bc simplifies to a²                                                |
| 8       | `long long a = round(sqrt((double)ab * ac / bc));` | Calculates dimension `a` using the formula                                                              |
| 9       | `long long b = ab / a;`                            | Calculates dimension `b` using: ab ÷ a = b                                                              |
| 10      | `long long c = bc / b;`                            | Calculates dimension `c` using: bc ÷ b = c                                                              |
| 12      | `cout << 4 * (a + b + c) << endl;`                 | Outputs the sum of all 12 edges                                                                         |

#### Mathematical Derivation

Given:

- ab = a × b
- bc = b × c
- ac = a × c

To find `a`:
$$\frac{ab \times ac}{bc} = \frac{(a \times b) \times (a \times c)}{b \times c} = \frac{a^2 \times b \times c}{b \times c} = a^2$$

Therefore: $$a = \sqrt{\frac{ab \times ac}{bc}}$$

To find `b` and `c`:

- $$b = \frac{ab}{a}$$
- $$c = \frac{bc}{b}$$

#### Edge Sum Calculation

A rectangular parallelepiped has:

- 4 edges of length `a`
- 4 edges of length `b`
- 4 edges of length `c`

**Total sum = 4a + 4b + 4c = 4(a + b + c)**

---

### 3. **Data Type Considerations**

| Data Type   | Reason                                                                                        |
| ----------- | --------------------------------------------------------------------------------------------- |
| `long long` | Used for input/output to handle larger product values that may not fit in `int`               |
| `double`    | Type casting in calculation to ensure precision during square root operation                  |
| `round()`   | Rounds the calculated value to nearest integer to account for floating-point precision errors |

---

## Example Execution

### Input: `2 3 6`

- ab = 2 (a × b = 2)
- bc = 3 (b × c = 3)
- ac = 6 (a × c = 6)

**Calculations:**

1. a² = (2 × 6) / 3 = 12 / 3 = 4 → a = 2
2. b = 2 / 2 = 1
3. c = 3 / 1 = 3
4. **Sum of edges = 4(2 + 1 + 3) = 4 × 6 = 24**

### Input: `12 15 20`

- ab = 12
- bc = 15
- ac = 20

**Calculations:**

1. a² = (12 × 20) / 15 = 240 / 15 = 16 → a = 4
2. b = 12 / 4 = 3
3. c = 15 / 3 = 5
4. **Sum of edges = 4(4 + 3 + 5) = 4 × 12 = 48**

---

## Time Complexity Analysis

- **Square root calculation:** O(1) - performed once
- **Division operations:** O(1) - three simple arithmetic operations
- **Overall:** O(1) constant time complexity

---

## Output

![alt text](./Asset/2.png)

**Description of expected output:**
The program will display a single integer representing the sum of all 12 edges of the parallelepiped.

---

## Key Concepts Used

| Concept                  | Usage                                           |
| ------------------------ | ----------------------------------------------- |
| Algebraic manipulation   | Deriving formula for dimensions                 |
| `sqrt()` function        | Computing square root for finding dimension `a` |
| `round()` function       | Handling floating-point precision errors        |
| Type casting to `double` | Ensuring precision in division                  |
| Arithmetic operations    | Calculating remaining dimensions                |

---

## Validation Method

The solution can be verified by checking:

- (a × b) should equal ab
- (b × c) should equal bc
- (a × c) should equal ac

If all three conditions are true, the dimensions are correct and the edge sum is accurate.

---

## Conclusion

The Parallelepiped program elegantly solves a 3D geometry problem using algebraic manipulation and mathematical derivation. By extracting three dimensions from three pairwise products, it demonstrates how mathematical relationships can be exploited to solve computational problems efficiently.


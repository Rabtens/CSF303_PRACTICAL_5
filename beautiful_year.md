# Beautiful Year 

## Overview

The **Beautiful Year** program finds the smallest year greater than a given year that contains all distinct digits (no repeated digits).

---

## Code Analysis

### 1. **Header Files and Namespaces**

```cpp
#include<iostream>
#include<set>
using namespace std;
```

| Component              | Purpose                                                         |
| ---------------------- | --------------------------------------------------------------- |
| `#include<iostream>`   | Provides input/output stream functionality (`cin`, `cout`)      |
| `#include<set>`        | Provides the `set` data structure for storing unique elements   |
| `using namespace std;` | Allows use of standard library functions without `std::` prefix |

---

### 2. **Function: `distinctDigits(int n)`**

```cpp
bool distinctDigits(int n) {
    set<int> digits;
    while (n > 0) {
        int d = n % 10;
        if (digits.count(d)) return false;
        digits.insert(d);
        n /= 10;
    }
    return true;
}
```

#### Purpose

Checks whether a given number has all distinct digits (no duplicates).

#### Step-by-Step Explanation

| Line(s) | Code                         | Explanation                                                  |
| ------- | ---------------------------- | ------------------------------------------------------------ |
| 1       | `bool distinctDigits(int n)` | Function declaration with integer parameter, returns boolean |
| 2       | `set<int> digits;`           | Creates an empty set to store digits of the number           |
| 3-7     | `while (n > 0)`              | Loop continues while the number has remaining digits         |
| 4       | `int d = n % 10;`            | Extracts the last digit using modulo operator                |
| 5       | `if (digits.count(d))`       | Checks if this digit already exists in the set               |
| 5       | `return false;`              | Returns false immediately if duplicate digit is found        |
| 6       | `digits.insert(d);`          | Adds the extracted digit to the set                          |
| 7       | `n /= 10;`                   | Removes the last digit from the number (integer division)    |
| 8       | `return true;`               | Returns true if loop completes (all digits are distinct)     |

#### Algorithm Logic

- Extracts digits from right to left using `n % 10`
- Uses a `set` to track previously seen digits
- If any digit appears twice, returns `false`
- If all digits are unique, returns `true`

---

### 3. **Main Function**

```cpp
int main() {
    int y;
    cin >> y;
    y++;
    while (!distinctDigits(y)) y++;
    cout << y << endl;
}
```

#### Step-by-Step Explanation

| Line | Code                         | Explanation                                                |
| ---- | ---------------------------- | ---------------------------------------------------------- |
| 1    | `int y;`                     | Declares integer variable to store the input year          |
| 2    | `cin >> y;`                  | Reads the year from user input                             |
| 3    | `y++;`                       | Increments the year by 1 (start checking from next year)   |
| 4    | `while (!distinctDigits(y))` | Loop continues while year does NOT have distinct digits    |
| 4    | `y++;`                       | Increments year until a year with distinct digits is found |
| 5    | `cout << y << endl;`         | Outputs the beautiful year and moves to new line           |

#### Algorithm Logic

1. Takes a year as input
2. Increments it by 1 (to ensure the result is greater than input)
3. Keeps incrementing until finding a year with all distinct digits
4. Outputs and terminates

---

## Example Execution

### Input: `1987`

1. Read year: `1987`
2. Increment: `1988`
3. Check `1988` → has duplicate `8` → Not beautiful
4. Increment: `1989` → has no duplicates → **Beautiful!**
5. Output: `1989`

### Input: `2005`

1. Read year: `2005`
2. Increment: `2006` → has duplicate `0` → Not beautiful
3. Keep incrementing...
4. Eventually output: `2013` (first year after 2005 with all distinct digits)

---

## Time Complexity Analysis

- **`distinctDigits()` function:** O(log n) where n is the input number (at most 10 digits in a year)
- **Main loop:** O(k × log n) where k is the difference between input and result year
- **Overall:** Efficient for practical year ranges

---

## Output

![alt text](./Asset/1.png)

**Description of expected output:**
The program will display a single integer representing the next beautiful year.

---

## Key Concepts Used

| Concept              | Usage                                     |
| -------------------- | ----------------------------------------- |
| `set` data structure | Tracks unique digits to detect duplicates |
| Modulo operator `%`  | Extracts individual digits from number    |
| Integer division `/` | Removes processed digits from number      |
| Boolean function     | Returns true/false for validation         |
| While loop           | Iterates until condition is met           |

---

## Conclusion

The Beautiful Year program efficiently finds years with all distinct digits by employing a digit extraction technique and set-based duplicate detection. It's an elegant solution combining number manipulation with data structures.

---
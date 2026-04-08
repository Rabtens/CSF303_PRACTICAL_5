# A. Dima and Friends

## Problem Description

Dima and his friends played hide and seek all night, leaving Dima's apartment messy. To decide who should clean the apartment, they play a counting-out game.

All the participants stand in a circle. Each friend shows a number of fingers on one hand (from **1 to 5**). The total number of fingers shown is used to count around the circle starting from **Dima**. The person on whom the counting stops will have to clean the apartment.

Dima already knows how many fingers each of his friends will show. However, he can still choose how many fingers to show (from **1 to 5**). Dima wants to determine in how many ways he can choose a number of fingers such that **he does not end up cleaning the apartment**.

---

## Input

* The first line contains an integer **n** *(1 ≤ n ≤ 100)* representing the number of Dima's friends.
* The second line contains **n integers**, each between **1 and 5**, representing the number of fingers shown by each friend.

---

## Output

Print a single integer representing the **number of ways Dima can choose a number of fingers (1–5) so that he does not clean the apartment**.

---

## Algorithm / Approach

1. Read the number of friends **n**.

2. Read the number of fingers each friend shows and calculate their **total sum**.

3. The total number of people in the circle is:

   ```
   total_people = n + 1
   ```

4. Dima can show **1 to 5 fingers**, so check each possibility.

5. For each value **d (1–5)**:

   * Compute the total counting number:

   ```
   total = sum_of_friends + d
   ```

   * Determine the position where counting stops:

   ```
   position = total % total_people
   ```

6. If `position != 1`, the counting does not stop on Dima, meaning he does **not clean**.

7. Count how many such values exist.

---

## Time Complexity

The algorithm checks only **5 possible values** for Dima's fingers.

* Reading input: **O(n)**
* Checking possibilities: **O(5)**

Overall complexity:

```
O(n)
```

---

## Example

### Input

```
1
1
```

### Explanation

* Number of friends = **1**
* Sum of friends' fingers = **1**
* Total people = **2**

Check possible values for Dima:

| Dima Fingers | (Sum + d) % 2 | Result        |
| ------------ | ------------- | ------------- |
| 1            | 0             | Friend cleans |
| 2            | 1             | Dima cleans   |
| 3            | 0             | Friend cleans |
| 4            | 1             | Dima cleans   |
| 5            | 0             | Friend cleans |

Valid ways = **3**

### Output

```
3
```

---

## Conclusion

By testing all five possible finger counts for Dima and checking the resulting counting position using modular arithmetic, we can determine how many choices allow Dima to avoid cleaning the apartment.

![alt text](./Asset/image-5.png)
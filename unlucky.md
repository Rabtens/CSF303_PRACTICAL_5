
## 1. Problem Description

we are given a ticket containing `2n` digits. The ticket is **unlucky** if its first half and second half satisfy one of the following conditions after arranging the digits:

1. Each digit of the first half is **strictly less** than the corresponding digit of the second half.
2. Each digit of the first half is **strictly greater** than the corresponding digit of the second half.

Each digit must be used exactly once in the comparisons. If either of the above conditions is met, print `YES`; otherwise, print `NO`.

---

### Input

- The first line contains an integer `n` (1 ≤ n ≤ 100), the half-length of the ticket.  
- The second line contains a string of `2n` digits representing the ticket.

### Output

- Print `YES` if the ticket is definitely unlucky.  
- Print `NO` otherwise.

### Examples

**Example 1**  
```

Input:
2
2421
Output:
YES

```

**Example 2**  
```

Input:
2
0135
Output:
YES

```

**Example 3**  
```

Input:
2
3754
Output:
NO

````

---

## 2. Solution Approach

1. **Split the ticket** into two halves:
   - `first_half = first n digits`
   - `second_half = last n digits`

2. **Sort both halves** in ascending order.

3. **Compare corresponding digits**:
   - If `first_half[i] < second_half[i]` for all `i`, the ticket is unlucky.
   - If `first_half[i] > second_half[i]` for all `i`, the ticket is unlucky.
   - Otherwise, the ticket is not unlucky.

**Rationale:**  
Sorting ensures that the smallest numbers are compared first. If any pair fails the strict comparison, no rearrangement can make the ticket meet the unluckiness criterion.

---

## 3. Algorithm

1. Read integer `n` and ticket string `s`.  
2. Extract the first `n` digits as `first_half` and last `n` digits as `second_half`.  
3. Sort both `first_half` and `second_half`.  
4. Initialize two flags: `less = true`, `greater = true`.  
5. For each index `i` from `0` to `n-1`:
   - If `first_half[i] >= second_half[i]` → `less = false`  
   - If `first_half[i] <= second_half[i]` → `greater = false`  
6. If `less` or `greater` is `true`, print `YES`. Otherwise, print `NO`.

---

## 5. Time Complexity

* Sorting two halves: `O(n log n)`
* Comparison loop: `O(n)`

**Overall:** `O(n log n)` → efficient for `n ≤ 100`.

---

## 6. Conclusion

By sorting and comparing corresponding digits, we can determine if a ticket is definitely unlucky in an efficient manner. This approach guarantees correctness because any valid bijection that satisfies the criterion is represented by the sorted order comparison.

---
![alt text](./Asset/image-2.png)


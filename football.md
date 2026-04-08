# A. Football

## Problem Description

Vasya wants to determine the winner of the **Berland 1910 Football Championship finals**. He does not know the final score of the match, but he has a description of the match events.

The description consists of **n lines**, where each line represents a goal scored during the match. Each line contains the **name of the team** that scored the goal.

There are **at most two teams** mentioned in the description, and it is guaranteed that the match **did not end in a tie**. The task is to determine **which team scored more goals**, and therefore won the match.

---

## Input

* The first line contains an integer **n** *(1 ≤ n ≤ 100)* — the number of goals described.
* The next **n lines** each contain the **name of the team** that scored a goal.
* Each team name:

  * Contains only **uppercase Latin letters**
  * Has a maximum length of **10 characters**.

---

## Output

Print the **name of the team that won the match** (the team that scored the most goals).

---

## Algorithm / Approach

1. Read the integer **n**, which represents the number of goals.
2. Read the first team name and assume it as **team1**.
3. Maintain two counters:

   * `count1` for **team1**
   * `count2` for the **second team**
4. For each goal:

   * If the team name matches **team1**, increase `count1`.
   * Otherwise, treat it as **team2** and increase `count2`.
5. After processing all goals:

   * Compare `count1` and `count2`.
6. Print the team with the **greater number of goals**.

Since the problem guarantees **no tie**, one team will always have more goals.

---

## Time Complexity

* Reading input and counting goals: **O(n)**
* Only a single pass through the list of goals is required.

Overall complexity:

```
O(n)
```

---

## Example

### Input

```
5
A
ABA
ABA
A
A
```

### Counting Goals

| Team | Goals |
| ---- | ----- |
| A    | 3     |
| ABA  | 2     |

### Output

```
A
```

---

## Conclusion

The solution works by counting the number of goals scored by each team while reading the match description. Since there are **at most two teams and no tie**, the team with the greater count is printed as the winner.

![alt text](./Asset/image-7.png)
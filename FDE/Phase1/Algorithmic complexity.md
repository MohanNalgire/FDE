# Algorithmic complexity

> [← System architecture](../Phase6/System%20architecture.md) | [↑ FDE Index](../README.md) | [AI →](../Phase8/AI.md)

Algorithmic complexity describes how an algorithm's resource usage (time or space) grows as the input size grows. It helps compare algorithms, predict performance, and choose the right approach for a problem.

## Learning outcomes

- Understand time and space complexity.
- Use Big-O, Big-$\Omega$, and Big-$\Theta$ notation.
- Analyze loops, recursion, and common algorithms.
- Recognize common complexity classes.
- Make practical performance trade-offs.

## Syllabus

### 1. Why complexity matters

- Correctness is first; performance matters at scale.
- Same problem can have very different solutions.
- Input size $n$ can make an $O(n^2)$ solution unusable where $O(n \log n)$ works.
- Complexity gives a machine-independent way to compare algorithms.

### 2. What we measure

#### 2.1 Time complexity
- How the number of steps grows with input size.
- Not wall-clock time (which depends on hardware, language, load).

#### 2.2 Space complexity
- How much extra memory grows with input size.
- Includes auxiliary space (extra variables, data structures, recursion stack).
- Sometimes distinguishes total space vs auxiliary space.

#### 2.3 Input size
- $n$ can mean number of elements, characters, nodes, edges, bits, etc.
- Some problems have multiple inputs: e.g., graph with $V$ vertices and $E$ edges.

### 3. Asymptotic notation

#### 3.1 Big-O ($O$) — upper bound
- $f(n) = O(g(n))$ means $f(n)$ grows no faster than $g(n)$ (up to constant factors) for large $n$.
- Used for worst-case or upper-bound guarantees.

#### 3.2 Big-Omega ($\Omega$) — lower bound
- $f(n) = \Omega(g(n))$ means $f(n)$ grows at least as fast as $g(n)$.
- Used for best-case or lower bounds.

#### 3.3 Big-Theta ($\Theta$) — tight bound
- $f(n) = \Theta(g(n))$ means $f(n)$ grows at the same rate as $g(n)$.
- Both upper and lower bound.

#### 3.4 Little-o and little-omega (awareness)
- Strictly smaller/larger growth rates.

#### 3.5 Rules of thumb
- Drop constants: $2n = O(n)$.
- Drop lower-order terms: $n^2 + n = O(n^2)$.
- Focus on dominant term for large $n$.

### 4. Common complexity classes

| Complexity | Name | Example |
|---:|---|---|
| $O(1)$ | Constant | Array index access, hash map lookup (average) |
| $O(\log n)$ | Logarithmic | Binary search |
| $O(n)$ | Linear | Scan an array |
| $O(n \log n)$ | Linearithmic | Merge sort, heap sort |
| $O(n^2)$ | Quadratic | Nested loops over same input |
| $O(n^3)$ | Cubic | Some matrix/DP algorithms |
| $O(2^n)$ | Exponential | Naive subset recursion |
| $O(n!)$ | Factorial | Permutation generation |

#### Growth intuition
For large $n$:
$$O(1) < O(\log n) < O(n) < O(n \log n) < O(n^2) < O(2^n) < O(n!)$$

### 5. Best, average, and worst case

- **Best case**: minimum work (often not very useful alone).
- **Average case**: expected work over typical inputs.
- **Worst case**: maximum work; common default for guarantees.
- **Amortized**: average cost per operation over a sequence.

Example: linear search
- Best: $O(1)$ (first element).
- Average: $O(n)$.
- Worst: $O(n)$ (last or missing).

### 6. Analyzing time complexity

#### 6.1 Constant operations
- Assignments, arithmetic, comparisons, array index access: usually $O(1)$.

#### 6.2 Sequential statements
- Add costs, keep dominant term.
- $O(n) + O(n) = O(n)$.

#### 6.3 Loops
- Single loop over $n$ items: $O(n)$.
- Nested loops:
  - Two loops over $n$: $O(n^2)$.
  - Loop over $n$ and loop over $m$: $O(nm)$.
- Loop with halving: $O(\log n)$.
  - Example: `i = n; while (i > 0) i = i / 2`.

#### 6.4 Conditionals
- Usually take the dominant branch for Big-O: $O(\max(branch1, branch2))$.

#### 6.5 Function calls
- Include the cost of called functions.
- A loop calling an $O(n)$ function $n$ times gives $O(n^2)$.

#### 6.6 Common patterns

```text
for i in 0..n:           -> O(n)
  O(1) work

for i in 0..n:           -> O(n^2)
  for j in 0..n:
    O(1) work

for i in 0..n:           -> O(n log n) (if inner is log n)
  binary_search(...)

i = 1                    -> O(log n)
while i < n:
  i = i * 2
```

### 7. Analyzing space complexity

#### 7.1 Common sources
- Input storage (sometimes counted separately).
- Variables: $O(1)$.
- Arrays/maps/sets of size $n$: $O(n)$.
- 2D matrix $n \times n$: $O(n^2)$.
- Recursion call stack: depth of recursion.

#### 7.2 Examples
- Iterative sum: $O(1)$ extra space.
- Copy array: $O(n)$.
- Recursive factorial: $O(n)$ stack space.
- Recursive binary search: $O(\log n)$ stack (or $O(1)$ iterative).

### 8. Recursion and recurrence relations

#### 8.1 Recursion basics
- Base case.
- Recursive case.
- Progress toward base case.

#### 8.2 Recurrence relations
- Factorial: $T(n) = T(n-1) + O(1) \Rightarrow O(n)$.
- Binary search: $T(n) = T(n/2) + O(1) \Rightarrow O(\log n)$.
- Merge sort: $T(n) = 2T(n/2) + O(n) \Rightarrow O(n \log n)$.
- Fibonacci naive: $T(n) = T(n-1) + T(n-2) + O(1) \Rightarrow O(2^n)$.

#### 8.3 Master theorem (awareness)
For recurrences of the form $T(n) = aT(n/b) + f(n)$, Master theorem gives asymptotic bounds.

### 9. Amortized analysis

- Some operations are occasionally expensive but cheap on average over many operations.
- Example: dynamic array append.
  - Most appends: $O(1)$.
  - Resize: $O(n)$ occasionally.
  - Amortized append: $O(1)$.

### 10. Complexity of common data structures

#### Arrays

| Operation | Complexity |
|---|---:|
| Access | $O(1)$ |
| Search | $O(n)$ |
| Insert/delete middle | $O(n)$ |
| Append (dynamic) | Amortized $O(1)$ |

#### Hash map / set (average)

| Operation | Average | Worst |
|---|---:|---:|
| Lookup | $O(1)$ | $O(n)$ |
| Insert | $O(1)$ | $O(n)$ |
| Delete | $O(1)$ | $O(n)$ |

#### Balanced BST

| Operation | Complexity |
|---|---:|
| Search | $O(\log n)$ |
| Insert | $O(\log n)$ |
| Delete | $O(\log n)$ |

#### Heap

| Operation | Complexity |
|---|---:|
| Peek | $O(1)$ |
| Push | $O(\log n)$ |
| Pop | $O(\log n)$ |
| Build heap | $O(n)$ |

### 11. Complexity of common algorithms

| Algorithm | Best | Average | Worst | Space |
|---|---:|---:|---:|---:|
| Linear search | $O(1)$ | $O(n)$ | $O(n)$ | $O(1)$ |
| Binary search | $O(1)$ | $O(\log n)$ | $O(\log n)$ | $O(1)$ |
| Bubble sort | $O(n)$ | $O(n^2)$ | $O(n^2)$ | $O(1)$ |
| Selection sort | $O(n^2)$ | $O(n^2)$ | $O(n^2)$ | $O(1)$ |
| Insertion sort | $O(n)$ | $O(n^2)$ | $O(n^2)$ | $O(1)$ |
| Merge sort | $O(n \log n)$ | $O(n \log n)$ | $O(n \log n)$ | $O(n)$ |
| Quick sort | $O(n \log n)$ | $O(n \log n)$ | $O(n^2)$ | $O(\log n)$ avg stack |
| Heap sort | $O(n \log n)$ | $O(n \log n)$ | $O(n \log n)$ | $O(1)$ |
| BFS/DFS (graph) |  | $O(V+E)$ | $O(V+E)$ | $O(V)$ |

### 12. P, NP, and tractability (awareness)

- **P**: problems solvable in polynomial time.
- **NP**: solutions verifiable in polynomial time.
- **NP-hard / NP-complete**: very hard problem classes (awareness).
- Practical meaning: some problems have no known efficient general solution; use approximation, heuristics, or constraints.

### 13. Practical performance considerations

- Big-O hides constants and lower-order terms; constants matter in practice.
- Memory access patterns and cache locality matter.
- Algorithmic complexity usually dominates for large $n$.
- Profile before micro-optimizing.
- Consider worst-case for latency-sensitive systems.
- Know your data size: $O(n^2)$ may be fine for $n=100$, bad for $n=10^6$.

### 14. How to approach complexity in interviews/problems

1. State assumptions about input size.
2. Identify the brute-force approach and its complexity.
3. Optimize using the right data structure or algorithm.
4. Explain time and space complexity.
5. Mention trade-offs.

## Practice exercises

- Analyze nested loops with different bounds.
- Compare two-sum brute force ($O(n^2)$) vs hash map ($O(n)$).
- Explain why binary search is $O(\log n)$.
- Derive complexity of merge sort.
- Compute space complexity of recursive DFS.
- Identify when $O(n \log n)$ sort is better than $O(n^2)$.

## Checklist

- [ ] Can define Big-O, Big-$\Omega$, Big-$\Theta$.
- [ ] Can analyze simple loops and nested loops.
- [ ] Can determine space complexity including recursion stack.
- [ ] Can recognize common complexity classes.
- [ ] Can compare algorithms using complexity.
- [ ] Can explain amortized complexity with dynamic arrays.
- [ ] Can reason about practical trade-offs.

---

> [← System architecture](../Phase6/System%20architecture.md) | [↑ FDE Index](../README.md) | [FDE Index →](../README.md)

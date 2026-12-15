# Data Structure

> [← TypeScript](TypeScript.md) | [↑ FDE Index](../README.md) | [System Design →](../Phase6/System%20Design.md)

A data structure is a way to organize, store, and access data so operations can be performed efficiently. Choosing the right data structure is a core engineering skill and the foundation for algorithms, system design, and performance.

## Learning outcomes

- Understand common data structures and their trade-offs.
- Choose the right structure based on access patterns and constraints.
- Analyze time and space complexity of operations.
- Implement core data structures in [Python](Python.md) or [JavaScript](JavaScript.md).
- Recognize data structures used in real systems.

## Syllabus

### 1. Foundations

#### 1.1 What is a data structure?
- Data organization + operations + invariants.
- Abstract Data Type (ADT) vs implementation.
  - Example: Stack (ADT) can be implemented with array or linked list.
- Interface (what it does) vs implementation (how it does it).

#### 1.2 Core operations
- Access/read.
- Search.
- Insert.
- Delete.
- Update.
- Traverse/iterate.

#### 1.3 Evaluation criteria
- Time complexity (best/average/worst).
- Space complexity.
- Memory layout (contiguous vs linked).
- Mutability and concurrency considerations.
- Ease of implementation and correctness.

#### 1.4 Memory basics
- Contiguous memory (arrays).
- Nodes and pointers/references (linked structures).
- Cache locality (arrays are often cache-friendly).
- Overhead of pointers/object wrappers.

### 2. Arrays

#### 2.1 Concept
- Contiguous collection of elements.
- Indexed access.
- Fixed-size in low-level languages; dynamic arrays in Python/JS.

#### 2.2 Operations and complexity

| Operation | Typical complexity | Notes |
|---|---:|---|
| Access by index | $O(1)$ | Direct address |
| Search (unsorted) | $O(n)$ | Linear scan |
| Search (sorted, binary) | $O(\log n)$ | Requires sorted array |
| Insert at end (dynamic) | Amortized $O(1)$ | May resize |
| Insert/delete at middle | $O(n)$ | Shift elements |

#### 2.3 Dynamic arrays
- Resize strategy (grow by factor, e.g., 2x).
- Amortized analysis for append.
- Capacity vs length.

#### 2.4 Use cases
- Ordered data, iteration, random access.
- Building blocks for stacks, heaps, hash tables.

### 3. Strings

#### 3.1 Concept
- Sequence of characters.
- Often immutable (Python, JS strings).

#### 3.2 Key topics
- Indexing and slicing.
- Concatenation cost (immutable strings).
- String builder pattern.
- Character encoding (ASCII/Unicode awareness).
- Common problems: reverse, palindrome, anagram, substring search.

#### 3.3 Complexity notes
- Access: $O(1)$.
- Concatenation in loop can be $O(n^2)$ if naive; use builder/join.

### 4. Linked Lists

#### 4.1 Concept
- Nodes contain value + reference(s) to next/prev.
- Non-contiguous memory.

#### 4.2 Types
- Singly linked list.
- Doubly linked list.
- Circular linked list.

#### 4.3 Operations and complexity

| Operation | Singly linked | Notes |
|---|---:|---|
| Access by index | $O(n)$ | Traverse from head |
| Search | $O(n)$ | Linear |
| Insert at head | $O(1)$ | Pointer update |
| Insert/delete after known node | $O(1)$ | If node reference known |
| Delete by value | $O(n)$ | Need to find node |
| Insert at tail | $O(1)$ with tail pointer | Otherwise $O(n)$ |

#### 4.4 Use cases
- Frequent insert/delete at ends.
- Implementing stacks/queues.
- When random access is not needed.

#### 4.5 Pitfalls
- Losing references.
- Cycle bugs.
- Extra memory per node.

### 5. Stacks

#### 5.1 Concept
- LIFO: Last In, First Out.
- ADT operations: `push`, `pop`, `peek/top`, `isEmpty`.

#### 5.2 Complexity
- Push/pop/peek: $O(1)$.

#### 5.3 Use cases
- Function call stack.
- Undo/redo.
- Expression evaluation.
- Backtracking.
- Valid parentheses / bracket matching.
- DFS (iterative).

### 6. Queues

#### 6.1 Concept
- FIFO: First In, First Out.
- Operations: `enqueue`, `dequeue`, `front`, `isEmpty`.

#### 6.2 Variants
- Simple queue.
- Circular queue.
- Deque (double-ended queue).
- Priority queue (often heap-backed).

#### 6.3 Complexity

| Structure | Enqueue | Dequeue | Notes |
|---|---:|---:|---|
| Queue (linked list/deque) | $O(1)$ | $O(1)$ | Efficient ends |
| Circular queue (array) | $O(1)$ | $O(1)$ | Fixed capacity |
| Priority queue (heap) | $O(\log n)$ | $O(\log n)$ | By priority |

#### 6.4 Use cases
- Task scheduling.
- BFS.
- Buffering/stream processing.
- Rate limiting queues.

### 7. Hash Tables (Maps/Dictionaries)

#### 7.1 Concept
- Key-value storage using hash function.
- Hash function maps key to bucket/index.

#### 7.2 Core concepts
- Hash function.
- Collision.
- Collision resolution: chaining, open addressing (linear/quadratic probing, double hashing).
- Load factor and resizing/rehashing.

#### 7.3 Operations and complexity

| Operation | Average | Worst case | Notes |
|---|---:|---:|---|
| Insert | $O(1)$ | $O(n)$ | Worst case with many collisions |
| Lookup | $O(1)$ | $O(n)$ | Depends on hash/collisions |
| Delete | $O(1)$ | $O(n)$ |  |

#### 7.4 Use cases
- Fast lookup by key.
- Caching.
- Counting/frequency maps.
- Deduplication.
- Indexing.

#### 7.5 Pitfalls
- Poor hash functions.
- Mutable keys (dangerous).
- Unordered iteration (language-dependent).

### 8. Trees

#### 8.1 Concept
- Hierarchical structure: nodes and edges.
- Root, parent, child, leaf, height, depth, subtree.

#### 8.2 Binary tree
- Each node has up to 2 children.
- Traversals:
  - Preorder (root, left, right).
  - Inorder (left, root, right).
  - Postorder (left, right, root).
  - Level-order (BFS).

#### 8.3 Binary Search Tree (BST)
- Invariant: left < root < right (by convention).
- Operations: search, insert, delete.
- Average $O(\log n)$, worst $O(n)$ if unbalanced.

#### 8.4 Balanced trees
- AVL tree, Red-Black tree (conceptual).
- Guarantee $O(\log n)$ operations.
- Used in ordered maps/sets internally.

#### 8.5 Heap
- Complete binary tree.
- Min-heap / max-heap property.
- Operations:
  - Peek min/max: $O(1)$.
  - Insert: $O(\log n)$.
  - Extract min/max: $O(\log n)$.
  - Heapify: $O(n)$.
- Use cases: priority queue, top-k, scheduling.

#### 8.6 Trie (Prefix Tree)
- Tree of characters/prefixes.
- Operations proportional to key length.
- Use cases: autocomplete, prefix search, dictionaries.

### 9. Graphs

#### 9.1 Concept
- Nodes (vertices) and edges.
- Directed vs undirected.
- Weighted vs unweighted.
- Cyclic vs acyclic.
- DAG (Directed Acyclic Graph).

#### 9.2 Representations

| Representation | Space | Good for |
|---|---:|---|
| Adjacency list | $O(V + E)$ | Sparse graphs |
| Adjacency matrix | $O(V^2)$ | Dense graphs, edge lookup |
| Edge list | $O(E)$ | Simple storage |

#### 9.3 Traversals
- BFS (Breadth-First Search): shortest path in unweighted graph.
- DFS (Depth-First Search): cycle detection, connectivity, topological sort.

#### 9.4 Common graph problems
- Shortest path (BFS, Dijkstra, Bellman-Ford awareness).
- Topological sort.
- Connected components.
- Cycle detection.
- Minimum spanning tree (Kruskal/Prim awareness).

### 10. Advanced / specialized structures (awareness)

- **Union-Find (Disjoint Set)**: connectivity, Kruskal.
- **Segment Tree / Fenwick Tree**: range queries.
- **B-tree / B+ tree**: databases/indexes.
- **LRU cache**: hash map + doubly linked list.
- **Bloom filter**: probabilistic membership.

### 11. Choosing the right data structure

| Need | Prefer |
|---|---|
| Fast index access | Array |
| FIFO processing | Queue |
| LIFO / undo | Stack |
| Fast key lookup | Hash map |
| Unique items | Set |
| Sorted order + search | Balanced BST / sorted array |
| Highest/lowest priority | Heap |
| Prefix search | Trie |
| Relationships/networks | Graph |

### 12. Implementation practice

#### 12.1 Minimum implementations
- Dynamic array behavior (conceptual).
- Singly linked list (insert/delete/search).
- Stack using array/list.
- Queue using deque.
- Hash map usage and collision concept.
- Binary tree traversals.
- BFS and DFS.

#### 12.2 Practice rules
- Write invariants.
- Test empty, one-item, and large cases.
- Check edge cases (null head, duplicates, cycles).
- Measure complexity.

## Practice problems

- Reverse a linked list.
- Valid parentheses.
- Two-sum (hash map).
- Binary tree level-order traversal.
- Top-k elements (heap).
- Number of islands (graph BFS/DFS).
- Implement LRU cache (design).

## Checklist

- [ ] Can explain array vs linked list trade-offs.
- [ ] Can implement stack and queue.
- [ ] Can explain hash collisions and load factor.
- [ ] Can perform tree traversals.
- [ ] Can represent graphs and run BFS/DFS.
- [ ] Can choose a structure based on operation complexity.
- [ ] Can state Big-O for common operations.

---

> [← TypeScript](TypeScript.md) | [↑ FDE Index](../README.md) | [System Design →](../Phase6/System%20Design.md)

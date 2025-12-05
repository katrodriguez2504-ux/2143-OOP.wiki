# Collections and Iterators

Collections and Iterators are foundational concepts in OOP that allow you to store, organize, and traverse groups of data efficiently.

C++ provides collections through the Standard Template Library (STL), which includes:

- Dynamic arrays (vector)
- Linked lists (list)
- Double-ended queues (deque)
- Sets and maps (balanced trees or hash tables)
- Stacks and queues (adapters)
- Priority queues (heaps)

Iterators provide a uniform way to traverse all collections, regardless of how they are implemented internally.

---

# What Are Collections?

A collection is a data structure that stores multiple elements in an organized manner.  
Collections manage:

- Storage  
- Retrieval  
- Iteration  
- Ordering  
- Automatic resizing

common STL collections:

| Collection | Description | Internal Structure |
|-----------|-------------|--------------------|
| `vector`  | Dynamic array | Contiguous memory |
| `list`    | Doubly-linked list | Node-based |
| `deque`   | Double-ended queue | Segmented array |
| `set`     | Sorted unique elements | Balanced tree |
| `map`     | Key-value pairs sorted by key | Balanced tree |
| `unordered_set` | Unique elements | Hash table |
| `unordered_map` | Key-value pairs | Hash table |
| `stack`   | LIFO adapter | Uses deque/vector |
| `queue`   | FIFO adapter | Uses deque/list |
| `priority_queue` | Max heap | Binary heap |

---

# What Are Iterators?

Iterators behave like generalized pointers that allow you to step through the elements of a collection.

iterators provide:
- Sequential traversal
- Access to elements
- Modification of elements
- Independence from the collection type
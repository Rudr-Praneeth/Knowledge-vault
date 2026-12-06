# Copying in Python
TAGS: #Python 
BUILT-ON: 
ENABLES: 
PREREQUSITIES:

---
## Shallow Copy
A shallow copy creates a new outer object, but the elements inside it continue to reference the same nested objects.
Python offers several ways to create copies of built-in collections.
- Using `collection.copy()`
- Using slicing
- Using constructor
- Using `copy.copy()`
```python
import copy

COLLECTION_COPY = collection.copy()
COLLECTION_COPY = collection[:]
COLLECTION_COPY = constructor(COLLECTION) # list(COLLECTION)
COLLECTION_COPY = copy.copy(COLLECTION)
```
## Deep copy
A deep copy creates a new outer object and recursively copies the objects contained within it.
```python
import copy

COLLECTION_COPY = copy.deepcopy(COLLECTION)
```
Integers, strings and tuples containing immutable elements do not need independent mutable copies. Python can safely reuse immutable objects.
The distinction matters because copying is primarily about controlling shared mutable state.
A useful rule:
- Immutable objects can generally be shared safely.
- Mutable objects require attention to whether they are shared or copied.
Python's deep-copy mechanism uses an internal memoization dictionary to track objects it has already copied. The copied structure preserves the original sharing relationship.
Deep copy does not blindly create a new independent object for every occurrence. It preserves the reference relationships within the copied object graph.

Some objects have custom copying behavior. Certain resources—such as open file handles, sockets, database connections and other external resources—cannot meaningfully be duplicated by recursively copying their contents.
For custom classes, the class can define copying behavior through special methods such as:
- `__copy__()`
- `__deepcopy__()`

```python
employee = {
    "name": "Arun",
    "skills": ["Python", "Java", "SQL"]
}

if "Python" in employee["skills"] and "SQL" in employee["skills"]:
    print("Employee has both skills")
else:
    print("Employee does not have both skills")
```
The main practical limitations of Python's `copy.deepcopy()` are:
1. Uncopyable objects: File handles, sockets, threads, locks, generators, and database connections may not be copyable.
2. Custom objects: Classes can override `__deepcopy__()` and implement incomplete or unexpected copying behavior.
3. External resources: Deep copying cannot automatically duplicate external resources or their state.
4. Shared references: It preserves reference relationships rather than independently duplicating every reference.
5. Circular references: Generally handled, but incorrect custom implementations can cause problems.
6. Performance: Large or complex object graphs can consume significant time and memory.

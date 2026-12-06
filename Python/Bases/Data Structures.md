# Data Structures 
TAGS: #Python 
BUILT-ON: [[Python Fundamentals]]
ENABLES: - 
PREREQUSITIES: [[Hashing]] 

---
# Data Structures
Python supports several types of data structures. Each data structure operates differently and has its own unique applications. 
The data structures supported by *Python* are as follows:
## [[Lists]]
Choose a list when:
- The collection elements need to be replaced. 
- The collection needs to grow or shrink.
## [[Tuples]]
Choose a tuple when:
- The collection is fixed i.e. whose elements cannot be replaced.
- The collections needs to be structurally modified.
- You need a hashable composite key and all its elements are hashable.
## [[Dictionaries]]
Choose a dictionary when:
- A mapping or association of key-value pairs is to be stored and managed
## [[Sets]]
Choose a set when:
- The collection of non-duplicate elements.



# Key Background Knowledge
## [[Hashing]]
## [[Object Copies]]

### ~={purple}***Key Concepts***=~
~={cyan}***Indexing***=~: 
Indexing is the process of accessing an individual element in a collection using its position.
~={cyan}***Slicing***=~:
Slicing retrieves a portion of a sequence from a collection/sequence using its position.
Slicing creates a new sequence object for lists, tuples and strings. For a list, slicing creates a shallow copy. The direction of traversal depends on the step.
- Positive step: traverse forward.
- Negative step: traverse backward.
~={cyan}***Iteration***=~:
Iteration is the process of accessing elements of a collection one at a time, usually to perform an operation on each element. 
Conceptually, Python:
1. Obtains the next element.
2. Assigns it to `loop variable`.
3. Executes the loop body.
4. Repeats until no elements remain.
ITERATION TECHNIQUES:
- `zip()`: 
  `zip()` allows us to process corresponding elements from multiple iterables together.
  ```python
  for ITEM_1, ITEM_2 in zip(ITERABLE_1, ITERABLE_2):
	  WORK()

  for LIST_ITEM, STRING_ITEM in zip(LIST, STRING):
	  WORK()
  ```
- `enumerate()`: 
  enumerate allows us to process iterable elements along with their index.

# Sets
TAGS: #Python 
BUILT-ON: [[Data Structures]]
ENABLES: - 
PREREQUSITIES: - 

---
# Sets
A set is a built-in Python data structure which is an unordered, mutable collection of unique, hashable objects.
Sets are implemented as hash tables, which is why membership tests, insertion and removal are $O(1)$ on average. A set itself is mutable and therefore unhashable, so it cannot be a dictionary key or an element of another set. Its immutable counterpart, `frozenset`, is hashable when all its elements are hashable.
Sets trade memory for speed: a hash table keeps spare empty slots, so a set is generally larger than a list or tuple holding the same elements. Use sets primarily for their semantics, uniqueness, fast membership testing and mathematical set operations, not as a general replacement for lists.

#### ~={purple}***Characteristics of Sets***=~
- ***Collection of Objects***: References of multiple objects stored under a single name.
- ***Unique Elements***: Duplicates are discarded automatically. Two elements are duplicates when they have equal hashes and compare equal (`1`, `1.0` and `True` count as the same element).
- ***Heterogeneous Elements***: Sets can store objects of different data types, as long as every element is hashable.
- ***Hashable Elements Only***: Lists, dictionaries and sets cannot be elements. Attempting to add one raises `TypeError: unhashable type`.
- ***Mutable***: Elements can be added or removed after creation. Elements themselves must not change in a way that alters their hash.
- ***Unordered***: Elements have no position. Iteration order is an implementation detail and must not be relied upon.
- ***Not Indexed***: No indexing or slicing. `SET[0]` raises `TypeError: 'set' object is not subscriptable`.

#### ~={purple}***Creation of Set***=~
Python allows multiple ways in which sets can be created. They are as follows:
1. ***Using Curly Braces***:
   ```python
   SET = {ELEMENT, ELEMENT, ELEMENT}
   
   VARIABLE = {}
   #NOTE: NOT AN EMPTY SET
   #      INSTEAD CREATES AN EMPTY DICTIONARY
   
   SET = {ELEMENT}
   #NOTE: A SINGLE-ELEMENT SET NEEDS NO TRAILING COMMA
   ```
2. **Using `set` Constructor**:
   ```python
   SET = set(ITERABLE)
   EMPTY_SET = set()
   #NOTE: set() IS THE ONLY WAY TO CREATE AN EMPTY SET
   
   ITERABLE = [ELEMENT, ELEMENT] | (ELEMENT, ELEMENT) | STRING | RANGE | DICT
   #NOTE: set("abc") SPLITS THE STRING INTO CHARACTERS
   #      set(DICT) USES THE KEYS
   ```
3. **Using Set Comprehension**:
   ```python
   SET = {EXPRESSION for ELEMENT in ITERABLE if CONDITION}
   ```

#### ~={purple}***Accessing Set Elements***=~
Sets have no positions, so there is no indexing, negative indexing or slice indexing. Elements are accessed in three ways:
1. ***Membership Test***: Checks whether a value is present. This is the primary operation sets are built for.
   `BOOLEAN = ELEMENT in SET`
2. ***Iteration***: Visits every element in an arbitrary order. 
3. ***Arbitrary Retrieval***: Fetches one element without a position.
   `ELEMENT = next(iter(SET))` returns an arbitrary element without removing it. Raises `StopIteration` if the set is empty.
   `ELEMENT = SET.pop()` removes and returns an arbitrary element. Raises `KeyError` if the set is empty.
To use positions, convert first: `LIST = list(SET)` or `LIST = sorted(SET)`.

#### ~={purple}***Set Operations***=~

| Operation                               | Use Case                                                                                  | Argument Types                                            | Return Type    |
| --------------------------------------- | ----------------------------------------------------------------------------------------- | --------------------------------------------------------- | -------------- |
| ~={cyan}**Element Addition**=~          |                                                                                           |                                                           |                |
| `add(ELEMENT)`                          | Add one element; does nothing if already present                                          | `ELEMENT: Hashable`                                       | `None`         |
| `update(*OTHERS)`                       | Add all elements from one or more iterables in place                                      | `OTHERS: Iterable`                                        | `None`         |
| ~={cyan}**Element Removal**=~           |                                                                                           |                                                           |                |
| `remove(ELEMENT)`                       | Remove an element; raises `KeyError` if absent                                            | `ELEMENT: Hashable`                                       | `None`         |
| `discard(ELEMENT)`                      | Remove an element if present; no error if absent                                          | `ELEMENT: Hashable`                                       | `None`         |
| `pop()`                                 | Remove and return an arbitrary element; raises `KeyError` if empty                        | None                                                      | `Element Type` |
| `clear()`                               | Remove all elements                                                                       | None                                                      | `None`         |
| ~={cyan}**Set Algebra (New Set)**=~     |                                                                                           |                                                           |                |
| `union(*OTHERS)`                        | Elements in the set or any of the others (`A \| B`)                                       | `OTHERS: Iterable`                                        | `Set`          |
| `intersection(*OTHERS)`                 | Elements common to the set and all others (`A & B`)                                       | `OTHERS: Iterable`                                        | `Set`          |
| `difference(*OTHERS)`                   | Elements in the set but in none of the others (`A - B`)                                   | `OTHERS: Iterable`                                        | `Set`          |
| `symmetric_difference(OTHER)`           | Elements in exactly one of the two sets (`A ^ B`)                                         | `OTHER: Iterable`                                         | `Set`          |
| ~={cyan}**Set Algebra (In Place)**=~    |                                                                                           |                                                           |                |
| `intersection_update(*OTHERS)`          | Keep only elements common to the set and all others (`A &= B`)                            | `OTHERS: Iterable`                                        | `None`         |
| `difference_update(*OTHERS)`            | Remove all elements found in any of the others (`A -= B`)                                 | `OTHERS: Iterable`                                        | `None`         |
| `symmetric_difference_update(OTHER)`    | Keep elements in exactly one of the two sets (`A ^= B`)                                   | `OTHER: Iterable`                                         | `None`         |
| ~={cyan}**Relationship Tests**=~        |                                                                                           |                                                           |                |
| `issubset(OTHER)`                       | Check that every element of the set is in OTHER (`A <= B`)                                | `OTHER: Iterable`                                         | `Boolean`      |
| `issuperset(OTHER)`                     | Check that the set contains every element of OTHER (`A >= B`)                             | `OTHER: Iterable`                                         | `Boolean`      |
| `isdisjoint(OTHER)`                     | Check that the two collections share no elements                                          | `OTHER: Iterable`                                         | `Boolean`      |
| ~={cyan}**Collection Copy**=~           |                                                                                           |                                                           |                |
| `copy()`                                | Create a shallow copy of the set                                                          | None                                                      | `Set`          |
| ~={cyan}**Additional Set Operations**=~ |                                                                                           |                                                           |                |
| `sorted(SET, *KEY, *REVERSE)`           | Return a new sorted list of the elements using an optional key function and reverse order | `KEY: Callable (optional)`, `REVERSE: Boolean (optional)` | `List`         |
| `__or__(OTHER)` / `__ror__`             | Union using the `\|` operator                                                             | `OTHER: Set`                                              | `Set`          |
| `__and__(OTHER)` / `__rand__`           | Intersection using the `&` operator                                                       | `OTHER: Set`                                              | `Set`          |
| `__sub__(OTHER)` / `__rsub__`           | Difference using the `-` operator                                                         | `OTHER: Set`                                              | `Set`          |
| `__xor__(OTHER)` / `__rxor__`           | Symmetric difference using the `^` operator                                               | `OTHER: Set`                                              | `Set`          |
| `__ior__(OTHER)`                        | In-place union using `\|=`                                                                | `OTHER: Set`                                              | `Set`          |
| `__iand__(OTHER)`                       | In-place intersection using `&=`                                                          | `OTHER: Set`                                              | `Set`          |
| `__isub__(OTHER)`                       | In-place difference using `-=`                                                            | `OTHER: Set`                                              | `Set`          |
| `__ixor__(OTHER)`                       | In-place symmetric difference using `^=`                                                  | `OTHER: Set`                                              | `Set`          |
| `__contains__(VALUE)`                   | Check membership using `in`                                                               | `VALUE: Hashable`                                         | `Boolean`      |
| `__iter__()`                            | Return an iterator over the Set                                                           | None                                                      | `Iterator`     |
| `__len__()`                             | Return the number of elements using `len()`                                               | None                                                      | `Integer`      |
| `__eq__(OTHER)`                         | Compare Set for equality using `==` (same elements, order irrelevant)                     | `OTHER: Any`                                              | `Boolean`      |
| `__ne__(OTHER)`                         | Compare Set for inequality using `!=`                                                     | `OTHER: Any`                                              | `Boolean`      |
| `__le__(OTHER)`                         | Subset test using `<=`                                                                    | `OTHER: Set`                                              | `Boolean`      |
| `__lt__(OTHER)`                         | Proper subset test using `<`                                                              | `OTHER: Set`                                              | `Boolean`      |
| `__ge__(OTHER)`                         | Superset test using `>=`                                                                  | `OTHER: Set`                                              | `Boolean`      |
| `__gt__(OTHER)`                         | Proper superset test using `>`                                                            | `OTHER: Set`                                              | `Boolean`      |
| `__repr__()`                            | Return the official string representation of the Set                                      | None                                                      | `String`       |
| `__str__()`                             | Return the string representation of the Set                                               | None                                                      | `String`       |
| `__sizeof__()`                          | Return the shallow size of the Set object in bytes                                        | None                                                      | `Integer`      |

Notes: 
- `Iterable` means an object that can provide its elements one at a time, such as a list, tuple, string, or generator.
- `Hashable` means an object with a hash value that never changes during its lifetime and which can be compared for equality, such as an int, string, or tuple of hashables.
- **Methods vs operators**: named methods (`union`, `intersection`, ...) accept **any iterable**, while the operators (`|`, `&`, `-`, `^`) require **both operands to be sets**. `{1} | [2]` raises `TypeError`, but `{1}.union([2])` works.
- `KEY` must be a callable that accepts a set element and returns a value used for sorting.
- Comparison operators on sets mean **subset/superset**, not ordering. Two sets can be incomparable (`{1} < {2}` and `{1} > {2}` are both `False`), so sets are only *partially* ordered and `sorted()` on a list of sets is meaningless.
- Sets have **no** `__getitem__`, `__reversed__`, `__add__`, `__mul__`, `index()` or `count()`. There are no positions, and a count would only ever be 0 or 1.
- Sets set `__hash__` to `None`, which is what makes them unhashable.
- The dunder methods (`__method__`) are special methods, usually invoked indirectly by operators or built-in functions. They are included for completeness but are not normally called directly.
- `__sizeof__()` reports the object's shallow memory size, not the total memory occupied by all elements.

#### ~={purple}Set Iterations=~
**Direct Iteration**:
```python
for ELEMENT in SET:
	WORK()
```
**Iterating in a Defined Order**
```python
for ELEMENT in sorted(SET):
	WORK()
#NOTE: sorted() RETURNS A NEW LIST, SET ITSELF STAYS UNORDERED
```
**Iterating with a Counter** (the counter is NOT an index into the set)
```python
for COUNTER, ELEMENT in enumerate(SET):
	WORK()
```
**Warning**: Adding or removing elements while iterating over the same set raises `RuntimeError: Set changed size during iteration`. Iterate over a copy (`for ELEMENT in SET.copy():`) when modifying.

#### ~={purple}Set Time Complexities=~
Sets are hash tables, so most operations are $O(1)$ **on average** and degrade to $O(n)$ **in the worst case** when many elements collide on the same hash.
- `ELEMENT in SET`: $O(1)$ average, $O(n)$ worst case
- `SET.add(ELEMENT)`: $O(1)$ average (amortized, occasional resize), $O(n)$ worst case
- `SET.remove(ELEMENT)` / `SET.discard(ELEMENT)`: $O(1)$ average, $O(n)$ worst case
- `SET.pop()`: $O(1)$ typically
- `SET.clear()`: $\Theta(n)$
- `len(SET)`: $\Theta(1)$
- `iter(SET)`: $\Theta(1)$ to create, full iteration is $\Theta(n)$
- `SET.copy()`: $\Theta(n)$
- `set(ITERABLE)`: $O(n)$ average
- `SET.update(OTHER)`: $O(m)$, where m is the size of OTHER
- `SET | OTHER_SET`: $\Theta(n + m)$
- `SET & OTHER_SET`: $O(\min(n, m))$ average, $O(n \cdot m)$ worst case
- `SET - OTHER_SET`: $O(n)$ average
- `SET ^ OTHER_SET`: $O(n + m)$ average
- `SET.isdisjoint(OTHER)`: $O(\min(n, m))$ average when OTHER is a set
- `SET <= OTHER_SET` / `issubset`: $O(n)$ average
- `SET >= OTHER_SET` / `issuperset`: $O(m)$ average
- `SET == OTHER_SET`: $O(n)$ worst case ($O(1)$ if the lengths differ)
- `min(SET)` or `max(SET)`: $\Theta(n)$
- `sorted(SET)`: $O(n \log n)$ worst case

#### ~={purple}***Set Algebra (Mathematical Operations)***=~
Sets model mathematical sets. Let `A = {1, 2, 3}` and `B = {3, 4}`.

| Math Concept         | Operator | Method                           | Result for A, B  |
| -------------------- | -------- | -------------------------------- | ---------------- |
| Union                | `A \| B` | `A.union(B)`                     | `{1, 2, 3, 4}`   |
| Intersection         | `A & B`  | `A.intersection(B)`              | `{3}`            |
| Difference           | `A - B`  | `A.difference(B)`                | `{1, 2}`         |
| Symmetric Difference | `A ^ B`  | `A.symmetric_difference(B)`      | `{1, 2, 4}`      |
| Subset               | `A <= B` | `A.issubset(B)`                  | `False`          |
| Proper Subset        | `A < B`  | none                             | `False`          |
| Superset             | `A >= B` | `A.issuperset(B)`                | `False`          |
| Proper Superset      | `A > B`  | none                             | `False`          |
| Disjoint             | none     | `A.isdisjoint(B)`                | `False`          |

- A proper subset is a subset that is not equal to the other set.
- The empty set is a subset of every set, and every set is a subset of itself.
- Symmetric difference is equivalent to `(A | B) - (A & B)`.
- Methods accept multiple arguments: `A.union(B, C)`, `A.intersection(B, C)`.

#### ~={purple}***Hashability and Equality***=~
A set decides whether two elements are "the same" using **hash first, then equality**.
- Mutable built-ins (`list`, `dict`, `set`) are unhashable and cannot be elements.
- A `tuple` is a valid element only if all of its own elements are hashable
- Numeric equality collapses elements: `{1, 1.0, True}` becomes `{1}` because `1 == 1.0 == True` and their hashes are equal. 
- `NaN` is a special case: `float('nan') != float('nan')`, so distinct NaN objects can all live in one set.

#### ~={purple}***Common Use Cases***=~
- **Removing duplicates**: `UNIQUE = set(ITERABLE)`
- **Fast membership testing**: convert a large list to a set before many `in` checks to go from $O(n)$ per check to $O(1)$.
- **Finding common or different items**: intersection and difference between two collections.
- **Checking relationships**: subset, superset and disjoint checks (permissions, tags, required fields).
- **Set of immutable records**: `frozenset` or tuple elements for composite keys.

## ~={purple}***Frozenset***=~
A `frozenset` is the immutable, hashable version of a set.
```python
FROZEN = frozenset(ITERABLE)
EMPTY_FROZEN = frozenset()
#NOTE: THERE IS NO LITERAL SYNTAX FOR frozenset
```
- Supports all non-mutating set operations (`union`, `intersection`, `difference`, `symmetric_difference`, `issubset`, `issuperset`, `isdisjoint`, `copy`, operators, comparisons, membership, iteration). `frozenset` is hashable and can be a **dictionary key** or an **element of another set**. This is the only way to have a "set of sets".
- Mixed operations return the type of the **left** operand: `set | frozenset` gives `set`, `frozenset | set` gives `frozenset`.
- A set and a `frozenset` with the same elements compare equal (`{1} == frozenset({1})` is `True`).

# End

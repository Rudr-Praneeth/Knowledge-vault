# Built-in Functions
TAGS: #Python  
BUILT-ON: [[Functions]], [[Namespaces and Scope]]  
ENABLES: [[Iterators and Generators]], [[Data Structures]], [[Introspection]]  
PREREQUSITIES: -

---
# Built-in Functions
A built-in function is a callable that lives in Python's `builtins` module and is available in every module without an `import`. Name lookup finds it in the last scope of the **LEGB** rule (Local, Enclosing, Global, **Built-in**), so any name defined in an inner scope shadows it.  
#### ~={purple}_**Characteristics of Built-in Functions**_=~
- _**Shadowable**_: Name lookup finds it in the last scope of the **LEGB** rule (Local, Enclosing, Global, **Built-in**), so any name defined in an inner scope shadows it.  
- _**Protocol Driven**_: Many call a special method on the object: 
  `len(x)` calls `x.__len__()`
  `abs(x)` calls `x.__abs__()`
  `iter(x)` calls `x.__iter__()`
  `hash(x)` calls `x.__hash__()`.
- _**Mixed Kinds**_: The list contains true functions (`len`, `abs`, `sorted`), classes (`int`, `str`, `zip`, `enumerate`, `map`), and decorators/descriptors (`property`, `classmethod`, `staticmethod`).
- _**Lazy vs Eager**_: `map`, `filter`, `zip`, `enumerate`, `reversed` return lazy iterators. 
  `sorted` returns a full list immediately.

#### ~={purple}_**Categories at a Glance**_=~

|Category|Built-ins|
|---|---|
|Truth Testing|`all`, `any`, `bool`, `callable`|
|Numeric|`abs`, `divmod`, `pow`, `round`, `sum`, `min`, `max`|
|Number and Text Conversion|`bin`, `oct`, `hex`, `chr`, `ord`, `ascii`, `repr`, `format`|
|Iteration|`iter`, `next`, `aiter`, `anext`, `enumerate`, `zip`, `map`, `filter`, `reversed`, `sorted`, `range`, `len`|
|Introspection|`type`, `isinstance`, `issubclass`, `dir`, `vars`, `globals`, `locals`, `id`, `hash`|
|Attribute Access|`hasattr`, `getattr`, `setattr`, `delattr`|
|Input and Output|`print`, `input`, `open`|
|Code Execution|`eval`, `exec`, `compile`, `__import__`, `breakpoint`, `help`|
|Type Constructors|`int`, `float`, `complex`, `str`, `bytes`, `bytearray`, `memoryview`, `list`, `tuple`, `dict`, `set`, `frozenset`, `slice`, `object`|
|Class Tools|`property`, `classmethod`, `staticmethod`, `super`|

#### ~={purple}_**Truth Testing**_=~

|Function|Use Case|Argument Types|Return Type|
|---|---|---|---|
|`all(ITERABLE)`|`True` if every element is truthy or the iterable is empty|`ITERABLE: Iterable`|`Boolean`|
|`any(ITERABLE)`|`True` if at least one element is truthy|`ITERABLE: Iterable`|`Boolean`|
|`bool(OBJECT=False)`|Convert a value to `True` or `False` using truth testing|`OBJECT: Any`|`Boolean`|
|`callable(OBJECT)`|Check whether the object can be called with `()`|`OBJECT: Any`|`Boolean`|

- Falsy values: `None`, `False`, zero of any numeric type, and empty collections (`""`, `[]`, `()`, `{}`, `set()`, `range(0)`).
- `bool` is a subclass of `int`: `True + True` is `2`.
- `callable` checks for `__call__`. Classes are callable too, since calling them creates instances.

#### ~={purple}_**Numeric Functions**_=~

|Function|Use Case|Argument Types|Return Type|
|---|---|---|---|
|`abs(X)`|Absolute value; the magnitude for complex numbers|`X: Number`|`Number`|
|`divmod(A, B)`|Quotient and remainder together: `(A // B, A % B)`|`A, B: Real Number`|`Tuple`|
|`pow(BASE, EXP, MOD=None)`|`BASE ** EXP`; with `MOD` it computes `BASE ** EXP % MOD` efficiently|`BASE, EXP: Number`, `MOD: Integer (optional)`|`Number`|
|`round(NUMBER, NDIGITS=None)`|Round to `NDIGITS` decimal places; `None` returns an integer|`NUMBER: Real`, `NDIGITS: Integer (optional)`|`Integer` or `Float`|
|`sum(ITERABLE, START=0)`|Add all elements left to right, starting from `START`|`ITERABLE: Iterable of Numbers`, `START: Number`|`Number`|
|`min(ITERABLE, *, KEY, DEFAULT)`|Smallest element; also `min(A, B, ...)`|`KEY: Callable (optional)`, `DEFAULT: Any (optional)`|`Element Type`|
|`max(ITERABLE, *, KEY, DEFAULT)`|Largest element; also `max(A, B, ...)`|`KEY: Callable (optional)`, `DEFAULT: Any (optional)`|`Element Type`|

- `round` uses **banker's rounding** (round half to even): `round(2.5)` is `2` and `round(3.5)` is `4`. Binary floating point also makes `round(2.675, 2)` give `2.67`.
- `min` and `max` on an empty iterable raise `ValueError` unless `default` is given. On ties they return the **first** element found.
- `sum` rejects strings (`TypeError`); use `"".join(...)`. For lists of floats where precision matters, use `math.fsum`.
- 3-argument `pow` is much faster than `(BASE ** EXP) % MOD` for large values.

#### ~={purple}_**Number and Text Conversion**_=~

|Function|Use Case|Argument Types|Return Type|
|---|---|---|---|
|`bin(INTEGER)`|Binary string with `0b` prefix|`INTEGER: Integer`|`String`|
|`oct(INTEGER)`|Octal string with `0o` prefix|`INTEGER: Integer`|`String`|
|`hex(INTEGER)`|Hexadecimal string with `0x` prefix|`INTEGER: Integer`|`String`|
|`chr(CODE_POINT)`|Character for a Unicode code point (0 to 1114111)|`CODE_POINT: Integer`|`String`|
|`ord(CHARACTER)`|Unicode code point of a single character; inverse of `chr`|`CHARACTER: String of length 1`|`Integer`|
|`repr(OBJECT)`|Developer-oriented string, ideally one that recreates the object|`OBJECT: Any`|`String`|
|`ascii(OBJECT)`|Like `repr`, but escapes non-ASCII characters|`OBJECT: Any`|`String`|
|`format(VALUE, FORMAT_SPEC="")`|Format a value using a format specification|`VALUE: Any`, `FORMAT_SPEC: String`|`String`|

- `repr` is for developers and debugging, while `str` is for end users. `repr("hi")` gives `"'hi'"` (with quotes).
- `format(255, "x")` gives `'ff'`, `format(0.5, ".1%")` gives `'50.0%'`, `format(5, "03d")` gives `'005'`. This is the engine behind f-strings.
- `bin`, `oct` and `hex` accept any object that defines `__index__`.

#### ~={purple}_**Iteration Functions**_=~

|Function|Use Case|Argument Types|Return Type|
|---|---|---|---|
|`len(OBJECT)`|Number of items in a container|`OBJECT: Sized`|`Integer`|
|`iter(OBJECT)`|Get an iterator from an iterable|`OBJECT: Iterable`|`Iterator`|
|`iter(CALLABLE, SENTINEL)`|Call `CALLABLE` repeatedly until it returns `SENTINEL`|`CALLABLE: Callable`, `SENTINEL: Any`|`Iterator`|
|`next(ITERATOR, DEFAULT)`|Fetch the next item; return `DEFAULT` instead of raising when exhausted|`ITERATOR: Iterator`, `DEFAULT: Any (optional)`|`Element Type`|
|`aiter(ASYNC_ITERABLE)`|Async version of `iter`|`ASYNC_ITERABLE: AsyncIterable`|`AsyncIterator`|
|`anext(ASYNC_ITERATOR, DEFAULT)`|Async version of `next`; returns an awaitable|`ASYNC_ITERATOR: AsyncIterator`|`Awaitable`|
|`enumerate(ITERABLE, START=0)`|Pair each element with a counter|`ITERABLE: Iterable`, `START: Integer`|`Enumerate Iterator`|
|`zip(*ITERABLES, STRICT=False)`|Combine iterables element by element into tuples; stops at the shortest|`ITERABLES: Iterable`, `STRICT: Boolean`|`Zip Iterator`|
|`map(FUNCTION, *ITERABLES)`|Apply a function to every element lazily|`FUNCTION: Callable`, `ITERABLES: Iterable`|`Map Iterator`|
|`filter(FUNCTION, ITERABLE)`|Keep elements for which `FUNCTION` returns truthy; `None` keeps truthy elements|`FUNCTION: Callable or None`, `ITERABLE: Iterable`|`Filter Iterator`|
|`reversed(SEQUENCE)`|Iterate in reverse order|`SEQUENCE: Reversible`|`Iterator`|
|`sorted(ITERABLE, *, KEY, REVERSE)`|New sorted list; the original is unchanged|`KEY: Callable (optional)`, `REVERSE: Boolean (optional)`|`List`|
|`range(STOP)` / `range(START, STOP, STEP)`|Immutable sequence of integers, stop excluded|`START, STOP, STEP: Integer`|`Range`|

- **Iterator exhaustion**: `map`, `filter`, `zip` and `enumerate` objects can be consumed only once. A second loop over the same object yields nothing.
- `zip(strict=True)` raises `ValueError` if the lengths differ. The default silently drops the extras.
- `sorted` is **stable**: equal elements keep their original relative order. `key` is called once per element.
- `reversed` needs `__reversed__` or the sequence protocol (`__len__` and `__getitem__`). It fails on sets and generators.
- `range` stores only `start`, `stop` and `step`, so `range(10**9)` uses almost no memory and `x in range(...)` is O(1) for integers.
- `next(it, None)` is the idiomatic way to get "the first element or a default".
- `iter(callable, sentinel)` example: `for chunk in iter(lambda: f.read(1024), "")`.

#### ~={purple}_**Introspection Functions**_=~

|Function|Use Case|Argument Types|Return Type|
|---|---|---|---|
|`type(OBJECT)`|Get the exact class of an object|`OBJECT: Any`|`Type`|
|`type(NAME, BASES, DICT)`|Dynamically create a new class|`NAME: String`, `BASES: Tuple`, `DICT: Dict`|`Type`|
|`isinstance(OBJECT, CLASSINFO)`|Check whether the object is an instance of a class or any subclass|`CLASSINFO: Type or Tuple of Types`|`Boolean`|
|`issubclass(CLASS, CLASSINFO)`|Check whether a class is a subclass of another|`CLASS: Type`, `CLASSINFO: Type or Tuple`|`Boolean`|
|`id(OBJECT)`|Unique integer identity of the object during its lifetime|`OBJECT: Any`|`Integer`|
|`hash(OBJECT)`|Integer hash value; raises `TypeError` for unhashable objects|`OBJECT: Hashable`|`Integer`|
|`dir(OBJECT)`|Sorted list of attribute names; with no argument, names in the current scope|`OBJECT: Any (optional)`|`List`|
|`vars(OBJECT)`|The `__dict__` of an object|`OBJECT: Any with __dict__`|`Dict`|
|`globals()`|Dictionary of the current module's global names|None|`Dict`|
|`locals()`|Dictionary of the current local names|None|`Dict`|

- `type(x) == int` ignores inheritance, while `isinstance(x, int)` respects it. `isinstance(True, int)` is `True`. Prefer `isinstance`.
- `id` is the memory address in CPython, but that is an implementation detail. `is` compares `id` values.
- Equal objects must have equal hashes. String hashes change between runs because of hash randomization.
- `dir()` is meant for interactive exploration, not a guaranteed complete listing.
- Modifying the dictionary returned by `locals()` inside a function does not reliably change the real variables.

#### ~={purple}_**Attribute Access Functions**_=~

|Function|Use Case|Argument Types|Return Type|
|---|---|---|---|
|`hasattr(OBJECT, NAME)`|Check whether the attribute exists|`NAME: String`|`Boolean`|
|`getattr(OBJECT, NAME, DEFAULT)`|Get an attribute by name; `DEFAULT` avoids the error|`NAME: String`, `DEFAULT: Any`|`Any`|
|`setattr(OBJECT, NAME, VALUE)`|Set an attribute by name|`NAME: String`, `VALUE: Any`|`None`|
|`delattr(OBJECT, NAME)`|Delete an attribute by name|`NAME: String`|`None`|

- `getattr(obj, "x")` is the same as `obj.x`. Use these when the attribute name is only known at runtime.
- `getattr` without a default raises `AttributeError`.

#### ~={purple}_**Input and Output**_=~

|Function|Use Case|Argument Types|Return Type|
|---|---|---|---|
|`print(*OBJECTS, SEP=" ", END="\n", FILE=sys.stdout, FLUSH=False)`|Write text to a stream|`SEP, END: String`, `FILE: File-like`, `FLUSH: Boolean`|`None`|
|`input(PROMPT="")`|Read one line from standard input|`PROMPT: String (optional)`|`String`|
|`open(FILE, MODE="r", ENCODING=None, ...)`|Open a file and return a file object|`FILE: Path-like or String`, `MODE: String`, `ENCODING: String`|`File Object`|

- `input` **always returns a string** (without the trailing newline), so convert with `int(input())`. It raises `EOFError` at end of input.
- `print` returns `None`, so `x = print("a")` makes `x` `None`.
- Use `with open(...) as f:` so the file closes even on error. Always pass `encoding="utf-8"` for text files, because the default depends on the platform.
- Modes: `r` read, `w` write (truncates), `a` append, `x` create (fails if it exists), `b` binary, `+` read and write.

#### ~={purple}_**Code Execution and Environment**_=~

|Function|Use Case|Argument Types|Return Type|
|---|---|---|---|
|`eval(EXPRESSION, GLOBALS, LOCALS)`|Evaluate a single expression and return its value|`EXPRESSION: String or Code`|`Any`|
|`exec(OBJECT, GLOBALS, LOCALS)`|Execute statements (assignments, loops, definitions)|`OBJECT: String or Code`|`None`|
|`compile(SOURCE, FILENAME, MODE)`|Compile source text into a code object; mode is `exec`, `eval` or `single`|`SOURCE: String`, `FILENAME: String`, `MODE: String`|`Code Object`|
|`__import__(NAME)`|Low-level import hook used by the `import` statement|`NAME: String`|`Module`|
|`breakpoint()`|Drop into the debugger (`pdb` by default)|None|`None`|
|`help(OBJECT)`|Show interactive documentation|`OBJECT: Any (optional)`|`None`|

- **Security**: Never pass untrusted input to `eval` or `exec`; it allows arbitrary code execution. Use `ast.literal_eval` to parse literals safely.
- `eval` handles expressions only, while `exec` handles statements.
- Use `importlib.import_module` instead of calling `__import__` directly.

#### ~={purple}_**Type Constructors (Classes)**_=~

|Constructor|Use Case|Argument Types|Return Type|
|---|---|---|---|
|`int(X=0, BASE=10)`|Convert to integer; floats truncate toward zero|`X: Number or String`, `BASE: Integer`|`Integer`|
|`float(X=0.0)`|Convert to float; accepts `"inf"` and `"nan"` strings|`X: Number or String`|`Float`|
|`complex(REAL=0, IMAG=0)`|Create a complex number|`REAL, IMAG: Number`|`Complex`|
|`str(OBJECT="")`|Readable string form of an object|`OBJECT: Any`|`String`|
|`bytes(SOURCE)`|Immutable sequence of bytes|`SOURCE: Integer, Iterable or String + encoding`|`Bytes`|
|`bytearray(SOURCE)`|Mutable sequence of bytes|Same as `bytes`|`Bytearray`|
|`memoryview(OBJECT)`|View a buffer without copying it|`OBJECT: Bytes-like`|`Memoryview`|
|`list(ITERABLE)`|Create a list|`ITERABLE: Iterable (optional)`|`List`|
|`tuple(ITERABLE)`|Create a tuple|`ITERABLE: Iterable (optional)`|`Tuple`|
|`dict(...)`|Create a dictionary from a mapping, pairs or keyword arguments|Mapping, Iterable of pairs, or `**KWARGS`|`Dict`|
|`set(ITERABLE)`|Create a set (see [[Sets]])|`ITERABLE: Iterable (optional)`|`Set`|
|`frozenset(ITERABLE)`|Create an immutable set|`ITERABLE: Iterable (optional)`|`Frozenset`|
|`slice(START, STOP, STEP)`|Create a slice object, as in `SEQ[1:5:2]`|`START, STOP, STEP: Integer or None`|`Slice`|
|`object()`|Create a plain featureless object; the base of every class|None|`Object`|

- `int("3.5")` raises `ValueError`, so use `int(float("3.5"))`. `int(3.9)` gives `3` and `int(-3.9)` gives `-3`.
- `int("ff", 16)` gives `255`, and `int("0b101", 0)` auto-detects the base.
- `float("nan") != float("nan")`, and `0.1 + 0.2 != 0.3` because of binary floating point.

#### ~={purple}_**Class Tools**_=~

|Function|Use Case|Argument Types|Return Type|
|---|---|---|---|
|`property(FGET, FSET)`|Turn methods into managed attributes (usually used as `@property`)|`FGET, FSET: Callable`|`Property Descriptor`|
|`classmethod(FUNCTION)`|Method that receives the class (`cls`) instead of the instance|`FUNCTION: Callable`|`Method Descriptor`|
|`staticmethod(FUNCTION)`|Method that receives neither instance nor class|`FUNCTION: Callable`|`Method Descriptor`|
|`super()`|Proxy to the parent class, following the method resolution order (MRO)|None (in a method)|`Proxy Object`|

#### ~={purple}_**Time Complexities**_=~
- `len(X)`: $\Theta(1)$ for built-in containers
- `abs`, `divmod`, `id`, `isinstance`, `type`, `callable`: $O(1)$
- `hash(X)`: $O(1)$ for numbers, $O(k)$ for a string or tuple of size $k$
- `sum`, `min`, `max`: $\Theta(n)$
- `all`, `any`: $O(n)$ worst case, but short-circuit early
- `sorted`: $O(n \log n)$ worst case, $O(n)$ if already sorted (Timsort)
- `reversed`, `enumerate`, `zip`, `map`, `filter`: $O(1)$ to create, $O(n)$ to consume
- `list(X)`, `tuple(X)`, `set(X)`: $O(n)$
- `ELEMENT in range(...)`: $O(1)$

#### ~={purple}_**Common Pitfalls**_=~
- **Shadowing**: naming a variable `list`, `sum`, `max`, `id`, `input` or `type` breaks the built-in for that scope.
- **`round` is not school rounding**: half values go to the nearest even number.
- **`type(x) == T` vs `isinstance`**: the former breaks with inheritance.

# End

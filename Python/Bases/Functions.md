# Functions
TAGS: #Python 
BUILT-ON: [[Python Fundamentals]]
ENABLES: 
PREREQUSITIES:

---
# Functions
A **function** is a reusable, named block of code designed to perform a particular operation. Functions solve several fundamental programming problems.

| Problem               | Solution                                                |
| --------------------- | ------------------------------------------------------- |
| Repeated code         | Promotes Code reusability                               |
| Large programs        | Divide programs into smaller units (Code Decomposition) |
| Difficult maintenance | Modify logic in one place                               |
| Poor readability      | Give meaningful names to operations                     |
General Syntax of Function:
```python
def FUNCTION_NAME(PARAMS...):
	STATEMENTS
```
- `def`: Keyword used to declare functions
- `FUNCTION_NAME`: Identifier assigned to the function
 Functions are treated as objects in Python with the type: <class 'function'>
 When python encounters a function definition `def FUNCTION(params)`, It creates a function with name `FUNCTION` and stores it in memory. It also recognises params as a parameter and saves the indented code as python body. It however doesn't execute the function body until the function is called.   
The `return` statement sends a value back to the function's caller and terminates that function's execution. Python implicitly returns `None` when a function finishes without executing a return statement.
>A **sentinel value** is a special value used to represent a particular state or condition.

## ~={purple}***Parameters***=~: 
Parameters is a local name that allows functions to receive information from function caller. Parameter's lifetime and accessibility are associated with the function's execution.
#### ~={yellow}**Positional-only Parameters**=~
Normal parameters in this signature accept both positional and keyword arguments.
```python
def WORK(param1, param2):
	OPERTION()
# BOTH ARE VALID REPRESENTATIONS
WORK(arg1, arg2) 
WORK(param1=arg1, param2=arg2)
```
Python introduces positional-only parameters using /. The slash marks the boundary between positional-only parameters and subsequent parameters. Disables positional-only arguments being passed as keyword arguments and Raises `TypeError`. 
```python
def WORK(param1, param2, /):
	OPERATION()
# VALID
WORK(arg1, arg2)

# INVALID
WORK(param1=arg1, param2=arg2)
```

***NEED FOR POSITIONAL-ONLY PARAMETERS***:
- Protect parameter names as implementation details
- Avoid keyword ambiguity
- Match established Python API conventions

#### ~={yellow}**Keyword-only Parameters**=~
Python introduces keyword-only parameters using \*. The star marks the beginning of the keyword-only parameters. 
```python
def FUNCTION(param1, param2, /, param3, *, param4):
	WORK()
# param1, param2: POISITON-ONLY
# param3: GENERAL PARAMETER
# param4: KEYWORD-ONLY
```
Keyword-only parameters are especially useful for:
- Configuration options.
- Boolean flags.
- Optional behavior.
- API design.
- Functions with multiple parameters of the same type.
## ~={purple}***Argument***=~: 
An actual value or expression supplied to a function call. Python evaluates argument expressions before binding their resulting values to parameters. 
Argument binding is the process through which Python associates supplied arguments with the corresponding function parameters.
#### ~={yellow}**Default argument**=~ 
A **Default argument** is an argument whose parameter has a predefined value in the function definition. The default value is associated with the function definition and is not recreated from scratch on every function call. More precisely, default expressions are evaluated when the `def` statement executes.  
Python allows inspection of defaults through the function's __defaults__ attribute `function.__defaults__`   
***Caller Choices***:
- Omit the optional argument and use its default.
- Supply an argument and override the default.
#### ~={yellow}**Positional argument**=~ 
A **Positional Argument** is an argument whose value is assigned to a parameter based on its position in the function call. 
***Positional Arguments rules**:
1. Positional arguments are bound according to their order.
2. The number of supplied positional arguments cannot exceed the number of accepted positional parameters.
3. Every required parameter must receive a value.
4. A parameter cannot receive two values through conflicting positional and keyword assignments.
#### ~={yellow}**Keyword argument**=~ 
A **Keyword Argument** is an argument supplied using the parameter's name explicitly. The keyword must correspond to an accepted parameter name, unless the function explicitly supports arbitrary keyword arguments through `**kwargs`.
   Keyword arguments improve:
	- Readability.
	- Explicitness.
	- Maintainability.
	- Resistance to argument-order mistakes.
>**Positional arguments must appear before keyword arguments in a function call.** **Parameters with default values cannot precede required positional-or-keyword parameters in a function definition.**

#### **~={yellow}Variable-Length Positional Arguments=~** (`*args`)
A Variable-length positional arguments allow python to collect multiple ***positional arguments*** into a tuple. The name `args` is not a Python keyword but a conventional name. 

| Syntax            | Represents                                   |
| ----------------- | -------------------------------------------- |
| `def func(*args)` | Collect positional arguments into a tuple    |
| `func(*items)`    | Unpack an iterable into positional arguments |
#### ~={yellow}**Variable-Length Keyword Arguments**=~ (**`**kwargs`**)
A Variable-length Keywords Argument allows python to collect multiple ***keyword arguments*** into a dictionary. 

| Syntax               | Represents                               |
| -------------------- | ---------------------------------------- |
| `def func(**kwargs)` | Collect keyword arguments into a tuple   |
| `func(**data)`       | Unpack dictionary into keyword arguments |
## ***Signature Order***
```python
def FUNCTION(
    POSITION_ONLY, /,
    REGULAR,
    PARAMETER=DEFAULT,
    *args,
    KEYWORD_ONLY,
    OPTIONAL_KEYWORD=DEFAULT,
    **kwargs
):
    WORK()

#						 MINIMUM REQUIRED ARGUMENTS
FUNCTION(
	VALUE_1, # POSITION_ONLY 
	VALUE_2, # REGULAR
	KEYWORD_ONLY=VALUE_3 # KEYWORD_ONLY
) 
FUNCTION(
	VALUE_1, # POSITION_ONLY 
	REGULAR=VALUE_2, # REGULAR
	KEYWORD_ONLY=VALUE_3 # KEYWORD_ONLY
)
	
FUNCTION(
	VALUE_1, # POSITION_ONLY 
	VALUE_2, # REGULAR
	KEYWORD_ONLY=VALUE_3 # KEYWORD_ONLY
	VALUE_4, VALUE_5, # ARGS
	KEYWORD_ONLY=VALUE_6, # KEYWORD_ONLY
	OPTIONAL_KEYWORD=VALUE_7, # OPTIONAL_KEYWORD
	NAME=VALUE # KWARGS
)
FUNCTION(
	VALUE_1, # POSITION_ONLY 
	REGULAR=VALUE_2, # REGULAR
	KEYWORD_ONLY=VALUE_3 # KEYWORD_ONLY
	VALUE_4, VALUE_5, # ARGS
	KEYWORD_ONLY=VALUE_6, # KEYWORD_ONLY
	# OPTIONAL_KEYWORD=VALUE_7,
	NAME=VALUE # KWARGS
)
# TUPLE UNPACKING REPRESENTATION TO USE PARAMETER=DEFAULT 
FUNCTION(
	VALUE_1, # POSITION_ONLY 
	VALUE_2, # REGULAR
	#KEYWORD_ONLY=VALUE_3 
	*(VALUE_4, VALUE_5), # ARGS
	KEYWORD_ONLY=VALUE_6, # KEYWORD_ONLY
	OPTIONAL_KEYWORD=VALUE_7, # OPTIONAL_KEYWORD
	NAME=VALUE # KWARGS
)
```

# *Scope and Lifetime*
## Scope
**Scope** refers to the region of a program where a particular name can be accessed or referenced.
- ~={yellow}***Local Variable***=~: A variable defined inside a function is generally local to that function. Without local scope, variables created in one function could accidentally interfere with variables in another function. Local scope provides isolation between function implementations.
- ~={yellow}***Global Variable***=~: A variable defined at the module level is commonly called a global variable. Python can resolve names from outside the function when no local binding shadows them. A global name is generally accessible throughout its module.
>The local variable **shadows** the global variable.
>Shadowing means a name in a more immediate scope takes precedence over another binding with the same name in an outer scope.

#### **Keyword**: `global` 
The `global` keyword tells Python that a name used in the function should refer to the module-level global binding rather than creating a local binding through assignment.
```python
def UPDATE():
	global VARIABLE
	VARIABLE = VALUE_2

VARIABLE = VALUE_1
print(VARIABLE)           # VALUE_1
UPDATE()
print(VARIABLE)           # VALUE_2
```
Using `global` variable can create the module-level binding when executed, even if a name did not previously exist at module-level.

#### Nested Functions and Keyword `nonlocal` 
Python supports nested functions where a function is declared within the declaration of another function. The inner function can access a variable defined in its enclosing function whose scope is known as ***enclosing scope***. 
`nonlocal` tells Python that a name refers to a binding in an enclosing function scope rather than a new local binding in the nested function.
>Raises `SyntaxError` when no enclosing binding exists.
```python
def outer():
    value = 10
    def inner():
        nonlocal value
        value = 20
    inner()
    print(value)
```

#### Keyword Comparison: `global`, `nonlocal`

| Feature   | `global`                                                                     | `nonlocal`                                                                                             |
| --------- | ---------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| Refers to | Module-level binding                                                         | Enclosing function binding                                                                             |
| Used in   | Functions                                                                    | Nested functions                                                                                       |
| Modifies  | Global binding <br>Creates a module-level binding in case of missing binding | Existing enclosing binding<br>Doesn't create a enclosing-loop level binding in case of missing binding |
>`global` targets the module-level namespace.
>`nonlocal` targets an existing binding in an enclosing function scope.

## Lifetime
**Scope** describes where a name can be accessed.
**Lifetime** describes how long the underlying object or state continues to exist.

~={yellow}***Namespace***=~:
A **namespace** is a mapping between names and the objects they refer to. Namespaces help Python distinguish between different variables that happen to share the same name.
- Python provides the built-in `locals()` function. It returns a mapping representing the current local namespace.
```python
 GLOBAL = VALUE
 def FUNCTION():
	 LOCAL = VALUE
	 # DECLARES ASSIGNMENTS TO `LOCAL_GLOBAL` REFER MODULE-LEVEL NAMESPACE
	 global LOCAL_GLOBAL 
	 #CREATES/UPDATES MODULE-LEVEL VARIABLE
	 LOCAL_GLOBAL = VALUE 
	 print(locals()) # {LOCAL: LOCAL}
 
 print(globals()) # {GLOBAL: VALUE, LOCAL_GLOBAL: VALUE}
```

- Python also provides `globals()`. It returns the dictionary representing the current module's global namespace.

## LEGB
**LEGB** helps Python determine the variable/object a name references by describing Python's standard name-resolution strategy
**Variable shadowing**: a name in a more immediate scope takes precedence over a name in an outer scope.
![[Pasted image 20261206185417.png]]
- A ***local variable*** is defined within the current function. Local scope is associated with a function invocation. Each invocation gets its own local execution environment.
- An ***enclosed variable*** is a variable defined in an outer (enclosing) function and accessed by an inner (nested) function.
- A ***global variable*** is a variable that is defined at the module-level. Global scope refers to the module-level namespace.
- Python provides built-in names that are available without importing them individually.
  You can inspect built-ins using:
```python
import builtins

help(builtins.len)
help(builtins.sum)
help(builtins.max)
```
>One important nuance: class bodies create namespaces, but a class namespace is not an additional E in the LEGB rule for nested function closures.

#### Error:`UnboundLocalError`
This behavior is determined by Python's compile-time scope analysis, It is a Python error that occurs when a local variable is used before it has been assigned a value within a function.

# Special Functions
## Closures
A **closure** is a function that retains access to variables from its enclosing lexical scope, even after the enclosing function has finished executing.
```python
def OUTER():
	VARIABLE = VALUE
	def CLOSURE():
		WORK(VARIABLE)
	return CLOSURE

# RETURNED CLOSURE FUNCTION HAS TO NECESSARY ENCLOSING VARIABLE
FUCTION = OUTER()               
FUNCTION()        # PERFORMS OPERTIONS USING ENCLOSING VARIABLE
```
~={yellow}***Closure Execution Model***=~:
- The Outer function executes and returns the inner function (accesses enclosing variable). 
- Outer function finishes while returned function still has access to enclosing variable.
- Inner Function (Closure) can execute multiple times performing relevant work using enclosing variable.

~={yellow}***Multiple Independent Closures***=~:
Each invocation of the outer function returns separate closures which have seperate environments. 
```python
def CREATE_INCREMENTER():
	COUNT = 0
	def INCREMENTER_FN():
		nonlocal COUNT
		COUNT += 1
		return COUNT
	return INCREMENTER_FN

INCREMENTER_1 = INCREMENTER_FN()
INCREMENTER_2 = INCREMENTER_FN()
print(INCREMENTER_1()) #1
print(INCREMENTER_1()) #2
print(INCREMENTER_2()) #1
print(INCREMENTER_1()) #3
print(INCREMENTER_1()) #2
```










# END


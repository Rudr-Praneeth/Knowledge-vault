# Chapter 0 Mastery Test
TAGS: #DSA #TEST
BUILT-ON: [[DSA Fundamentals]] [[Complexity Analysis]]
ENABLES: - 
PREREQUSITIES: - 

---
# **SECTION A — FOUNDATIONS (20 MARKS)**
### **A1. What is an algorithm? (3 marks)**
Define an algorithm precisely.
Then explain the difference between:
- An algorithm
- A program
- An implementation
Give one example illustrating all three.
~={green}***ANSWER***=~:
An algorithm is a finite, well-defined sequence of computational steps that process an input to produce the desired output. The key characteristics of an algorithm are finiteness and definiteness. Data structures defines how data is stored and accessed within a program, whereas an algorithm defines how data is processed within a program. A program however is a set of instructions written in a programming language to perform a task. Implementation is the process of conversion of an algorithm into a working program using a programming language. 
Example: Adding two numbers; 
Algorithm: Step-by-step instructions to add two numbers (A + B).  
Implementation: Converting the algorithm into Python code.  
Program:  
```python
a = 10  
b = 20  
sum = a + b  
print(sum)   # OUTPUT: 30
```

### **A2. Input size (3 marks)**
Consider this problem:
You receive a list of `n` integers, each potentially containing up to 100 digits.
An algorithm processes every integer exactly once.
**Questions:**
1. What does `n` represent?
2. Is measuring complexity only in terms of `n` necessarily sufficient?
3. What additional input characteristic could affect the actual running time?
4. Under what assumption is treating each integer operation as O(1) reasonable?
~={green}***ANSWER***=~:
The n represents input size which in this case is the length of the list. Measurement of complexity in terms of n provides for an measure of growth of computational resources with the growth in input size. This is efficient as this does not depend upon hardware and software factors unlike runtime. Runtime is the time taken for an algorithm to complete its execution. This is not an effective measure of efficiency of an algorithm because runtime depends upon several factors such as CPU, memory availability, system load, compiler/interpreter, Programming language, language implementation etc. But however, measure of complexity of an algorithm depending only upon n is not necessarily sufficient. This is because integers can have different number of digits. Processing a five-digit integer takes less time than processing a hundred-digit integer in some algorithms. Therefore, an actual running time depends upon n: runtime of integers, k: number of digits. Therefore the additional input characteristic which could affect the actual running time is k, number of digits or size of an integer. The assumption here is treating integers as fixed size machine words where arithmetic operations take O(1) time

### **A3. Why asymptotic analysis? (4 marks)**
Suppose two algorithms solve the same problem:
- Algorithm A: \(1000n\)
- Algorithm B: \(n^2\)
1. Which algorithm is faster for sufficiently small `n`?
2. At approximately what input size do their costs become equal?
3. Which algorithm eventually scales better?
4. Why does asymptotic analysis deliberately ignore constant factors?
Show your calculation.
~={green}***ANSWER***=~:
Asymptotic analysis is the mathematical analysis of growth in the computational resources required by an algorithm when input size n grows towards infinity, ignoring lower order terms and systemic coefficients. For small n algorithm B n^2 is faster. Both the algorithms have an equal cost for n equal to 1000. Algorithm A scales better because it has a linear growth compared to algorithm B which has a quadratic growth. Asymptotic analysis focuses on growth rate for large inputs, not machine-dependent constant factors. Systematic factors are deliberately ignored since for very large systems they generally do not matter much

### **A4. Best, average and worst case (4 marks)**
Consider linear search in an unsorted array of size `n`.
Explain the best-case, average-case, and worst-case number of comparisons.
State the assumptions required for your average-case result.
~={green}***ANSWER***=~:
Case analysis is an analysis of Performance of an algorithm based on inputs, input arrangement or input class. best case represents the input arrangement for which the least amount of computational work is done. Worst case represents the input arrangement for which the maximum amount of computational work is done. Average case represents the estimated work done across a probabilistic distribution of inputs. That is input distribution along with their likelihood. Now on to the problem for linear search. The best case would be O(1) where the very first element accessed at index 0 would be the target element. The worst case would be O(n) where the target element is either absent in the array or is present on the very last position/index. The average case requires an assumption that The likelihood of target element being present at any position is the same, in which case the average case of linear search is O(n).

### **A5. Asymptotic notation (6 marks)**
Define:
- Big-O
- Big-Ω
- Big-Θ
Then determine whether each statement is true or false. Justify every answer.
1. $3n^2+5n+10=O(n^2)$
2. $3n^2+5n+10=\Theta(n^2)$
3. $n^2=O(n^3)$
4. $n^2=\Omega(n^3)$
5. $(n\log n=O(n^2)$
6. If $f(n)=O(n^2)$, then $f(n)=\Theta(n^2)$.
~={green}***ANSWER***=~:
Asymptotic analysis uses asymptotic bounds to categorize an algorithm. 
- ~={yellow}**Big-O (Upper-Bound)**=~:
	- f(n) = O(g(n)) means there exist positive constants c and n₀
	  Such that for all n ≥ n₀
	  f(n) ≤ c . g(n)
	- This means, f(n) does not grow faster than g(n), beyond some point n₀, up to a constant factor. 
- **~={yellow}Big-Ω (Lower-Bound)=~**:
	- f(n) = Ω(g(n)) means there exist positive constants c and n₀
	  Such that for all n ≥ n₀:
	  (n) ≥ c · g(n)
	- This means, f(n) grows at least as fast as g(n). 
	   f(n) = Θ(g(n)) means f(n) = O(g(n)) and f(n) = Ω(g(n)) simultaneously.
- ~={yellow}**Big-Θ (Tight-Bound)**=~:
	- There exist constants c₁, c₂, n₀ such that for all n ≥ n₀:
	  c₁ · g(n) ≤ f(n) ≤ c₂ · g(n)
	- This means, f(n) grows at exactly the same rate as g(n), sandwiched between two constant multiples of it.
1. $3n^2+5n+10=O(n^2)$
	$3n^2+5n+10\le c*n^2$
	Since:
	$3n^2\le 3n^2$
	$5n\le 5n^2$
	$10\le 10n^2$
	we can say that:
	$3n^2+5n+10\le 18*n^2$
	Since: There exists a valid pair $(c=18,\ n_0=1)$ such that $f(n)\le c*g(n)$ for all $n\ge n_0$.
	We can say that the statement is Valid. 
2. $3n^2+5n+10=\Theta(n^2)$
	$c_1*n^2\le 3n^2+5n+10\le c_2*n^2$
	Since:
	$3n^2\le 3n^2+5n+10$
	$3n^2+5n+10\le 18n^2$
	we can say that:
	$3n^2\le 3n^2+5n+10\le 18n^2$
	Since: There exists a valid pair $(c_1=3,\ c_2=18,\ n_0=1)$ such that $c_1*g(n)\le f(n)\le c_2*g(n)$ for all $n\ge n_0$.
	We can say that the statement is valid. 
3. $n^2=O(n^3)$
	$n^2\le c*n^3$
	Since:
	$n^2\le n^3$
	we can say that:
	$n^2\le 1*n^3$
	Since: There exists a valid pair $(c=1,\ n_0=1)$ such that $f(n)\le c*g(n)$ for all $n\ge n_0$.
	We can say that the statement is valid.
4. $n^2=\Omega(n^3)$
	$n^2\ge c*n^3$
	Since:
	$n^2<n^3$
	we cannot find a valid positive constant $c$ for all sufficiently large $n$.
	Therefore: $n^2\ne\Omega(n^3)$.
5. $n\log n=O(n^2)$
	$n\log n\le c*n^2$
	Since:
	$\log n\le n$
	we can say that:
	$n\log n\le 1*n^2$
	Since: There exists a valid pair $(c=1,\ n_0=1)$ such that $f(n)\le c*g(n)$ for all $n\ge n_0$.
	We can say that the statement is valid.
6. If $f(n)=O(n^2)$, then $f(n)=\Theta(n^2)$.
	$c_1*n^2\le f(n)\le c_2*n^2$
	Since:
	$f(n)=O(n^2)$
	only guarantees the upper bound, it does not guarantee the lower bound.
	Therefore: The statement is FALSE.

---
# **SECTION B — LOOP ANALYSIS (25 MARKS)**
### **B1. Growth-rate ordering (4 marks)**
Arrange these in ascending order of asymptotic growth:
$n^2,\quad \log n,\quad 2^n,\quad n\log n,\quad \sqrt n,\quad n!,\quad n^3,\quad n,\quad 1$
Then explain why $n\log n$ grows slower than $n^2$.
~={green}***ANSWER***=~:
1. Ascending order of asymptotic growth  
	 $\boxed{ 1 < \log n < \sqrt n < n < n\log n < n^2 < n^3 < 2^n < n! }$
2. PROOF: Compare their ratio:  
   $\frac{n\log n}{n^2}=\frac{\log n}{n}$  
    As $n\to\infty$,  
    $\lim\_{n\to\infty}\frac{\log n}{n}=0$  
    Therefore,  
    $\boxed{n\log n = O(n^2)}$  
    **Conclusion:** $n^2$ grows faster because the ratio approaches zero as n increases.

### **B2. Independent loops (4 marks)**
```
def process(n):    
	for i in range(n):        
		print(i)    
	for j in range(n * n):        
		print(j)    
	for k in range(100):        
		print(k)
```
Determine:
1. Time complexity.
2. Auxiliary space complexity.
3. Why the three loop complexities should not be multiplied.

~={green}***ANSWER***=~: 
1. Time Complexity
   The loops execute sequentially:
	- First loop: n iterations → O(n)
	- Second loop: n^2 iterations → O(n^2)
	- Third loop: 100 iterations → O(1)
	Add the complexities:
	$T(n)=n+n^2+100$
	Keep the dominant term:
	$\boxed{O(n^2)}$
2. Auxiliary Space Complexity:
    Only three loop variables (`i`, `j`, `k`) are used. No additional data structures are created. 
    $\boxed{O(1)}$
3. Because the loops execute **independently and sequentially**, not nested inside one another.
	- Sequential loops → Add complexities.
	- Nested loops → Multiply complexities (when their iteration counts are independent).
	Therefore:
	$O(n)+O(n^2)+O(1)=\boxed{O(n^2)}$

### **B3. Nested loops with a dependent bound (5 marks)**
Analyze:
```
for i in range(n):    
	for j in range(i + 1):        
		print(i, j)
```
Determine:
1. The exact number of executions of `print`.
2. The summation representing the total work.
3. The final tight time complexity.
4. Why this is not \(\Theta(n^2)\) merely because you see two loops—you must derive it.

~={green}***ANSWER***=~:
1. Exact number of `print`executions
	The inner loop executes (i+1) times.
	Total executions: $1+2+3+\cdots+n$ 
	$\frac{n(n+1)}{2} = \frac{n^2}{2} + \frac{n}{2}$
2. Summation representing total work
	$T(n)=\sum_{i=0}^{n-1}(i+1) =\sum_{i=0}^{n-1}i + n$
3. Final tight time complexity
	$T(n)=\frac{n(n+1)}{2} =\frac{n^2+n}{2}$
	Dominant term is $n^2$.
	$\boxed{\Theta(n^2)}$
4. Two loops do not automatically imply $(\Theta(n^2))$. The inner loop depends on the outer loop's value. Its iterations increase from 1 to (n). Deriving the summation proves that total work is quadratic.

### **B4. Shrinking and growing variables — 6 marks**
Analyze both independently.
**Algorithm A**
```
i = n
while i > 1:    
	i //= 2
```
**Algorithm B**
```
i = 1
while i < n:    
	i *= 3
```
For each:
1. Derive the number of iterations.
2. State the tight time complexity.
3. Explain why the complexity is not \(O(n)\).

**Algorithm A — Shrinking variable**
1. **Number of iterations**
	After each iteration:
	$n \rightarrow \frac n2 \rightarrow \frac n4 \rightarrow \frac n8$
	After $k$ iterations:
	$i = \frac{n}{2^k}$
	Loop stops when:
	$\frac{n}{2^k} \leq 1$
	Therefore:
	$k \geq \log_2 n$
2. **Tight time complexity**: $\Theta(\log_2n)$
3. Because the variable is divided by 2 each iteration, not decremented by 1. It takes logarithmic rather than linear iterations.

**Algorithm B — Growing variable**
1. **Number of iterations**
	After each iteration:
	$1 \rightarrow 3 \rightarrow 9 \rightarrow 27$
	After $k$ iterations:
	$i = 3^k$
	Loop stops when:
	$3^k \geq n$
	Therefore:
	$k \geq \log_3 n$
2. **Tight time complexity**: $\Theta(\log_3 n)$
3. Because the variable is multiplied by 3 each iteration. It grows exponentially, requiring only logarithmically many iterations.
Both have logarithmic time complexity.

### **B5. Early termination — 6 marks**
```
def has_pair(arr, target):    
	n = len(arr)    
	for i in range(n):        
		for j in range(i + 1, n):            
			if arr[i] + arr[j] == target:                
				return True    
	return False
```
Determine:
1. Best-case time complexity.
2. Worst-case time complexity.
3. Auxiliary space complexity.
4. Why early termination does not automatically make an algorithm \(O(1)\).
5. What happens to the best-case complexity if the input guarantees that the first pair examined always satisfies the condition?

~={green}***ANSWERS***=~:
1. **Best-case time complexity**
	The first pair satisfies the condition, so the function returns immediately.
	Only one comparison is performed.
	$\boxed{\Theta(1)}$
2. **Worst-case time complexity**
	No pair satisfies the condition, so both loops run completely.
	Number of comparisons:
	$\sum_{i=0}^{n-1}(n-i-1) =\frac{n(n-1)}{2}$
	Therefore:
	$\boxed{\Theta(n^2)}$
3. **Auxiliary space complexity**
	Only a constant number of variables are used.
	$\boxed{\Theta(1)}$
4. Early termination only reduces execution when the condition is satisfied early. If the condition is never satisfied, the algorithm still examines every pair, resulting in $\Theta(n^2)$.
5. The algorithm performs exactly one comparison regardless of input size. $\Theta(1)$

---
# **SECTION C — RECURSION AND RECURRENCE RELATIONS**
### **C1. Recursion fundamentals — 4 marks**
Analyze:
```
def f(n):    
	if n <= 1:        
		return    
	f(n - 1)    
	print(n)
```
Answer:
1. Identify the base case.
2. Identify the recursive case.
3. What happens if the base case is removed?
4. Determine maximum recursion depth.
5. Determine tight time complexity.

~={green}***ANSWER***=~:
1. **Base case**
	`if n <= 1: return`
	Stops recursion when $n \leq 1$.
2. **Recursive case**
	`f(n - 1)`
	Each call reduces $n$ by 1.
3. **If the base case is removed**
	Recursion continues indefinitely until Python raises a `RecursionError` due to the recursion depth limit.
4. **Maximum recursion depth**
	Each call decreases $n$ by 1 until it reaches 1.
	Number of calls = $n$ (for $n \geq 1$).
	Therefore, maximum recursion depth is $\Theta(n)$.
5. **Tight time complexity**
	Recurrence:
	$T(n) = T(n-1) + \Theta(1)$
	Expanding:
	$T(n) = T(n-1) + c$
	$T(n) = T(n-2) + 2*c$
	$T(n) = T(n-3) + 3*c$
	$T(n) = T(n-k) + k*c$
	Since base case is achieved at $n=1$, 
	$T(n) = T(1) + (n-1)*c$
	Therefore, $\Theta(n)$.

### **C2. Recursion tracing — 4 marks**
Analyze:
```
def f(n):    
	if n == 0:        
		return 0    
	return n + f(n - 1)

print(f(3))
```
Answer:
1. List every function call in execution order.
2. Show the return values as recursion unwinds.
3. State the final output.
4. What is the maximum number of simultaneously active function calls?

~={green}***ANSWER***=~:
1. **Function calls in execution order**
	`f(3) → f(2) → f(1) → f(0)`
2. **Return values (recursion unwinding)**
	- $f(0) = 0$ (base case)
	- $f(1) = 1 + 0 = 1$
	- $f(2) = 2 + 1 = 3$
	- $f(3) = 3 + 3 = 6$
3. **Final output**: `6`
4. **Maximum simultaneously active function calls**
	Four calls: $f(3), f(2), f(1), f(0)$.
	Therefore, 4 calls.

### **C3. Solve recurrences using expansion — 6 marks**
Solve all three. Show the expansion, work at each level, and final tight complexity.
**A**: T(n)=T(n/2)+1
**B**: T(n)=2T(n/2)+n 
**C**: T(n)=T(n-1)+n 
Do not merely quote a theorem. Derive the results.
~={green}***ANSWER***=~:
- **A. $T(n)=T(n/2)+1$**  
    **Expansion:**
    - Level 0: $T(n)$
    - Level 1: $T(n/2)+1$
    - Level 2: $T(n/4)+1+1$
    - Level 3: $T(n/8)+1+1+1$
    - Level $k$: $T(n/2^k)+k$  
    **Work at each level:** $1$  
    **Number of levels:** $\frac{n}{2^k} = 1$  
        $n=2^k \Rightarrow k=\log_2 n$  
    **Total work:** (assuming $T(1)=\Theta(1)$)  
        $T(n)=T(1)+\log_2 n$ = $\Theta(\log_2 n)$
- **B. $T(n)=2T(n/2)+n$**  
    **Expansion:**
    - Level 0: $T(n)$
    - Level 1: $2T(n/2) + n$
    - Level 2: $4T(n/4) + 2n$
    - Level 3: $8T(n/8) + 3n$
    - Level $k$: $2^kT(n/2^k) + k \cdot n$  
    **Work at each level:** $n$  
    **Number of levels:** $\frac{n}{2^k}=1 \Rightarrow k=\log_2 n$  
    **Total work:** (assuming $T(1)=\Theta(1)$)  
        $T(n)=n\,T(1)+n\log_2 n$ = $\Theta(n \log n)$
- **C. $T(n)=T(n-1)+n$**  
    **Expansion:**
    - Level 0: $T(n)$
    - Level 1: $T(n-1) + n$
    - Level 2: $T(n-2) + (n + (n-1))$
    - Level 3: $T(n-3) + (n + (n-1) + (n-2))$
    - Level $k$: $T(n-k) + (n + (n-1) + (n-2) + ... + (n-k+1))$  
    **Work at each level:** Decreases by 1.  
    **Number of levels:** $n$  
    **Total work:** (assuming $T(0)=\Theta(1)$)  
        $T(n)=T(0) + (n+(n-1)+(n-2)+\cdots+1)$  
        Using the arithmetic series formula:  
        $T(n)=\frac{n^2}{2} + \frac{n}2 + T(0)$ = $\Theta(n^2)$

### **C4. Recursion structure — 5 marks**
Determine the recurrence and tight time complexity of each function.
**A**
```
def f(n):    
	if n <= 1:        
		return    
	f(n // 2)    
	f(n // 2)
```
**B**
```
def f(n):    
	if n <= 1:        
		return    
	f(n - 1)    
	f(n - 1)
```
**C**
```
def f(n):    
	if n <= 1:        
		return    
	for i in range(n):        
		print(i)    
	f(n // 2)
```
For each, explain how the number and size of recursive calls determine total work.
~={green}***ANSWER***=~:
- **A. `f(n)` makes two calls on `n//2` and does no other work**  
    **Recurrence:** $T(n)=2T(n/2)+1$, with $T(1)=\Theta(1)$  
    **Expansion:**
    - Level 0: $T(n)$
    - Level 1: $2T(n/2) + 1$
    - Level 2: $4T(n/4) + 2 + 1$
    - Level 3: $8T(n/8) + 4 + 2 + 1$
    - Level $k$: $2^kT(n/2^k) + (2^k - 1)$  
    **Number and size of calls:** 2 calls per level, each of size $n/2$. The call count doubles at every level while the size halves.  
    **Work at each level:** Level $i$ has $2^i$ calls, each doing $\Theta(1)$ work, so level $i$ costs $2^i$. The cost grows geometrically, so the last level dominates.  
    **Number of levels:** $\frac{n}{2^k}=1 \Rightarrow k=\log_2 n$  
    **Total work:** (assuming $T(1)=\Theta(1)$)  
        $T(n)=n\,T(1)+(n-1)$ = $\Theta(n)$  
        **Check (Master theorem, Case 1):** $a=2,\ b=2,\ f(n)=1=O(n^{1-\epsilon})$, so $T(n)=\Theta(n^{\log_2 2})=\Theta(n)$.
- **B. `f(n)` makes two calls on `n-1` and does no other work**  
    **Recurrence:** $T(n)=2T(n-1)+1$, with $T(1)=\Theta(1)$  
    **Expansion:**
    - Level 0: $T(n)$
    - Level 1: $2T(n-1) + 1$
    - Level 2: $4T(n-2) + 2 + 1$
    - Level 3: $8T(n-3) + 4 + 2 + 1$
    - Level $k$: $2^kT(n-k) + (2^k - 1)$  
    **Number and size of calls:** 2 calls per level, each of size only $n-1$. The call count doubles while the size shrinks by just 1.  
    **Work at each level:** Level $i$ has $2^i$ calls, each doing $\Theta(1)$ work, so level $i$ costs $2^i$. The cost is geometric, so the last level dominates.  
    **Number of levels:** $n-k=1 \Rightarrow k=n-1$  
    **Total work:** (assuming $T(1)=\Theta(1)$)  
        $T(n)=2^{n-1}T(1)+(2^{n-1}-1)$ = $\Theta(2^n)$  
        **Check:** The Master theorem does not apply because the subproblem size is $n-1$, not $n/b$. Verify by induction: $T(n)=2^n-1$ satisfies $T(n)=2T(n-1)+1$ when $T(1)=1$.
- **C. `f(n)` runs a loop of $n$ iterations, then makes one call on `n//2`**  
    **Recurrence:** $T(n)=T(n/2)+n$, with $T(1)=\Theta(1)$  
    **Expansion:**
    - Level 0: $T(n)$
    - Level 1: $T(n/2) + n$
    - Level 2: $T(n/4) + n/2 + n$
    - Level 3: $T(n/8) + n/4 + n/2 + n$
    - Level $k$: $T(n/2^k) + (n + n/2 + n/4 + \cdots + n/2^{k-1})$  
    **Number and size of calls:** 1 call per level, of size $n/2$. The call count stays at 1 while the size halves.  
    **Work at each level:** Level $i$ costs $n/2^i$, so the cost decreases geometrically and the first level dominates.  
    **Number of levels:** $\frac{n}{2^k}=1 \Rightarrow k=\log_2 n$  
    **Total work:** (assuming $T(1)=\Theta(1)$)  
        $T(n)=T(1)+n\left(1+\tfrac12+\tfrac14+\cdots\right) \le T(1)+2n$ = $\Theta(n)$  
        **Check (Master theorem, Case 3):** $a=1,\ b=2,\ f(n)=n=\Omega(n^{0+\epsilon})$, and the regularity condition holds since $f(n/2)=n/2\le \tfrac12 f(n)$. So $T(n)=\Theta(n)$.

| Function | Recurrence  | Calls × size | Dominant level | Complexity    |
| -------- | ----------- | ------------ | -------------- | ------------- |
| A        | $2T(n/2)+1$ | 2 × $n/2$    | Leaves         | $\Theta(n)$   |
| B        | $2T(n-1)+1$ | 2 × $(n-1)$  | Leaves         | $\Theta(2^n)$ |
| C        | $T(n/2)+n$  | 1 × $n/2$    | Root           | $\Theta(n)$   |
**Key principle:** The total work depends on how fast the call count grows compared with how fast the per-call work shrinks. In A and B the call count grows geometrically and the leaves dominate. The difference between $\Theta(n)$ and $\Theta(2^n)$ comes from the subproblem size: halving gives only $\log_2 n$ levels, but subtracting 1 gives $n$ levels. In C the call count stays at 1 and the work per level shrinks geometrically, so the root dominates.

### **C5. Combining loops and recursion — 6 marks**
Analyze:
```
def f(n):
    if n <= 1:
        return

    for i in range(n * n):
        print(i)

    f(n // 2)
    f(n // 2)
```
Determine:
1. The recurrence relation.
2. Recursion-tree depth.
3. Work performed at each level.
4. Total time complexity.
5. Auxiliary space complexity due to recursion.
6. Why recursion-tree depth and total number of recursive calls are different quantities.

~={green}***ANSWER***=~:
`f(n)` runs a loop of $n^2$ iterations, then makes two calls on `n//2`**
**1. Recurrence:** $T(n)=2T(n/2)+n^2$, with $T(1)=\Theta(1)$
**Expansion:**
- Level 0: $T(n)$
- Level 1: $2T(n/2) + n^2$
- Level 2: $4T(n/4) + 2\left(\tfrac{n}{2}\right)^2 + n^2 = 4T(n/4) + \tfrac{n^2}{2} + n^2$
- Level 3: $8T(n/8) + \tfrac{n^2}{4} + \tfrac{n^2}{2} + n^2$
- Level $k$: $2^kT(n/2^k) + n^2\left(1 + \tfrac12 + \tfrac14 + \cdots + \tfrac{1}{2^{k-1}}\right)$
 **Number and size of calls:** 2 calls per level, each of size $n/2$. The call count doubles while the size halves.
**2. Recursion-tree depth:** $\frac{n}{2^k}=1 \Rightarrow k=\log_2 n$. The tree has $\log_2 n + 1$ levels (levels $0$ to $\log_2 n$), so depth $=\Theta(\log n)$.
**3. Work at each level:** Level $i$ has $2^i$ calls, each of size $n/2^i$ doing $(n/2^i)^2$ loop iterations.  
$2^i \cdot \frac{n^2}{4^i} = \frac{n^2}{2^i}$  
The work per level decreases geometrically (ratio $\tfrac12$), so the root level dominates. The leaf level has $n$ calls doing $\Theta(1)$ each, which costs $\Theta(n)$, negligible next to $n^2$.
**4. Total work:** (assuming $T(1)=\Theta(1)$)  
$T(n)=n\,T(1)+n^2\left(1+\tfrac12+\tfrac14+\cdots\right) \le n\,T(1)+2n^2$ = $\Theta(n^2)$  
**Check (direct bounds, no Master theorem):**  
- **Lower bound:** The root call alone performs $n^2$ loop iterations, and all other work is nonnegative. So $T(n)\ge n^2$, which gives $T(n)=\Omega(n^2)$.  
- **Upper bound:** Summing the levels $0$ to $\log_2 n - 1$ gives a finite geometric series:  
$\sum_{i=0}^{\log_2 n - 1}\frac{n^2}{2^i} = n^2\cdot\frac{1-2^{-\log_2 n}}{1-\tfrac12} = 2n^2\left(1-\tfrac1n\right) = 2n^2-2n$  
Adding the leaf level ($n$ leaves, each $\Theta(1)$) gives $T(n)\le 2n^2-2n+c\,n=O(n^2)$.  
- **Combined:** $n^2\le T(n)\le 2n^2+O(n)$, therefore $T(n)=\Theta(n^2)$.   
**5. Auxiliary space:** Recursion uses one stack frame per active call. The deepest chain of active calls has length $\log_2 n + 1$, and each frame uses $\Theta(1)$ space (the loop variable and parameter). The second call `f(n // 2)` only starts after the first returns, so the two sibling subtrees never occupy the stack at the same time.  
    Space $=\Theta(\log n)$
**6. Depth versus total calls:**
- **Depth** is the length of the longest root-to-leaf path, which is the number of nested calls alive at one moment. Here it is $\log_2 n$, because each call halves $n$.
- **Total calls** is the number of nodes in the whole tree. Here it is $\sum_{i=0}^{\log_2 n} 2^i = 2n-1 = \Theta(n)$, because each level doubles the count.
- Depth determines stack space ($\Theta(\log n)$). Total calls, weighted by the work per call, determines time.
- Here the total call count is $\Theta(n)$, yet the time is $\Theta(n^2)$, because the calls are not equal in cost. The root alone does $n^2$ work, so total time cannot be read off the call count.


# **SECTION D — SPACE COMPLEXITY**
### **D1. Input vs auxiliary vs total space — 5 marks**
Consider:
```
def process(arr):
    n = len(arr)
    second = [0] * n
    lookup = {i: i for i in range(n)}
    x = 10
    y = 20
    z = 30
```
Assume `arr` contains `n` elements.
Determine:
1. Input space.
2. Auxiliary space.
3. Total space.
4. Explain which objects contribute to each category.
~={green}***ANSWER***=~:
`process(arr)` allocates a list, a dict, and three integers**    
**1. Input space:** $\Theta(n)$, for `arr` holding $n$ elements.    
**2. Auxiliary space:** $\Theta(n)$    
- `second = [0] * n` → $\Theta(n)$
- `lookup` with $n$ key-value pairs → $\Theta(n)$
- `n, x, y, z` → $\Theta(1)$
- Sum: $n + n + O(1)$ = $\Theta(n)$    
**3. Total space:** Input + auxiliary = $\Theta(n)+\Theta(n)$ = $\Theta(n)$
**4. Which objects contribute:**    

| Object             | Category  | Space       |
| ------------------ | --------- | ----------- |
| `arr`              | Input     | $\Theta(n)$ |
| `second`           | Auxiliary | $\Theta(n)$ |
| `lookup`           | Auxiliary | $\Theta(n)$ |
| `n`, `x`, `y`, `z` | Auxiliary | $\Theta(1)$ |

The `range(n)` inside the dict comprehension is lazy and uses $\Theta(1)$.

### **D2. Recursion stack — 5 marks**
Consider:
```
def f(n):
    if n <= 0:
        return
    f(n - 1)
```
Determine:
1. Time complexity.
2. Maximum recursion depth.
3. Auxiliary space complexity.
4. Why the space complexity is not Θ(1), despite the function creating no list, dictionary, or other explicit data structure.
~={green}***ANSWER***=~:
**`f(n)` makes one call on `n-1` and does no other work**    
**Recurrence:** $T(n)=T(n-1)+1$, with $T(0)=\Theta(1)$    
**1. Time complexity:** $T(n)=T(0)+n$ = $\Theta(n)$    
**2. Maximum recursion depth:** $n-k=0 \Rightarrow k=n$. The chain is $f(n), f(n-1), \dots, f(0)$, so $n+1$ frames are alive at the deepest point. Depth $=\Theta(n)$.    
**3. Auxiliary space:** $\Theta(1)$ per frame $\times\ (n+1)$ frames = $\Theta(n)$    
**4. Why not $\Theta(1)$:** Each pending call holds a stack frame (parameter `n`, return address, local state) until its callee returns. No call returns before the deepest call is reached, so all $n+1$ frames coexist. Space is counted for every allocation, not only explicit data structures. CPython does not perform tail-call optimization, so the frames are not reused. It also enforces a recursion limit (default about 1000), so large $n$ raises `RecursionError`.

### **D3. Output space and recursion — 5 marks**
Consider:
```
def build(n):
    result = []

    def helper(k):
        if k == 0:
            return
        helper(k - 1)

    helper(n)
    result.extend([0] * n)
    return result
```
Determine:
1. Output space.
2. Recursion stack space.
3. Auxiliary space excluding the output.
4. Total space complexity.
5. Explain why excluding output space changes the auxiliary-space analysis but does not make the returned list disappear from total space.
~={green}***ANSWER***=~:
**`build(n)` runs a recursive helper, then builds a list of $n$ zeros**    
**1. Output space:** The returned `result` has $n$ elements, so $\Theta(n)$.    
**2. Recursion stack space:** `helper(n)` has depth $n+1$, with $\Theta(1)$ per frame = $\Theta(n)$. These frames are released when `helper` returns, before `result.extend` runs.    
**3. Auxiliary space excluding output:**
- Stack: $\Theta(n)$
- `[0] * n` temporary passed to `extend`: $\Theta(n)$, which is temporary but still real
- Peak is $\Theta(n)$, because the stack is freed before the temporary list is created, so the two do not add up. Even if they did, the sum would still be $\Theta(n)$.
- Auxiliary (excluding output) = $\Theta(n)$    
**4. Total space:** Peak auxiliary + output = $\Theta(n)+\Theta(n)$ = $\Theta(n)$    
**5. Why excluding output changes the analysis but not the total:** Auxiliary space is a convention that measures extra working memory and treats the returned object as a required product of the function, not scratch space. Excluding it changes which objects are counted in the auxiliary figure. The list still exists in memory and still occupies $\Theta(n)$, so it remains in total space. Dropping it from the accounting does not remove it from memory.
**Summary**

|Problem|Input|Auxiliary|Output|Total|
|---|---|---|---|---|
|D1|$\Theta(n)$|$\Theta(n)$|none|$\Theta(n)$|
|D2|$\Theta(1)$|$\Theta(n)$|none|$\Theta(n)$|
|D3|$\Theta(1)$|$\Theta(n)$|$\Theta(n)$|$\Theta(n)$|
**Key principle:** Recursion depth, not the number of explicit data structures, determines stack space. All three results are $\Theta(n)$ but come from different sources: lists and a dict in D1, stack frames in D2, and stack frames plus a temporary list plus the output in D3.

# **SECTION E — AMORTISED ANALYSIS**
### **E1. Worst-case vs amortized cost — 3 marks**
Consider Python-style dynamic-array append.
A dynamic array has:
- A fixed capacity.
- An append operation that takes Θ(1) when space is available.
- When full, it allocates a new array with twice the capacity and copies all existing elements.
Answer:
1. What is the worst-case time complexity of a single append?
2. What is the amortized time complexity per append over a long sequence?
3. Why are these two complexities different?
~={green}**ANSWER**=~:
The worst-case time complexity of a single append in an Python dynamic array is O(n) This occurs due to Python having to resize the data structure and copy n elements from old memory block to the new memory block in memory.
The amortized time complexity  represents the average cost of operation over a sequence of m operations instead of worst case time complexity of the sequence. And for list the amortized time complexity of append over a long sequence is O(1). 
The two complexities represent different things. Worst case time complexity represents the input arrangement for which maximum amount of work is done. In the above case for the sequence, the worst case time complexity represents the maximum amount of work done due to reallocation whereas the amortized time complexity represents the average cost of operation insert over a sequence of operations

### **E2. Aggregate analysis — 4 marks**
Assume an initially empty dynamic array has capacity 1 and doubles its capacity whenever it becomes full.
You perform `n` append operations.
For your analysis, assume:
- Every ordinary append costs 1 unit.
- Resizing an array of capacity `c` costs `c` units to copy its existing elements.
- Allocating the new array has no additional cost.
Determine:
1. The total cost of all ordinary appends.
2. The total copying cost across all resizing operations.
3. The total cost of all `n` operations.
4. The amortized cost per append.
Show the geometric series explicitly. Do not merely state the final complexity.
~={green}***ANSWER***=~:
**Dynamic array: `n` appends, capacity 1, doubling when full**
**Resize trigger:** A resize happens just before append $i$ when the array is full. The array is full when $i-1 = 2^j$ for $j=0,1,2,\dots$. The resize copies $c=2^j$ elements.
- Append 2: copies 1 (capacity 1 → 2)
- Append 3: copies 2 (capacity 2 → 4)
- Append 5: copies 4 (capacity 4 → 8)
- Append 9: copies 8 (capacity 8 → 16)
- Resize $j$: copies $2^j$
**Number of resizes:** Resize $j$ occurs only if $2^j \le n-1$, so $j=0,\dots,m$ where $m=\lfloor\log_2(n-1)\rfloor$. There are $\Theta(\log n)$ resizes.
**1. Total cost of ordinary appends:** Each of the $n$ appends costs 1.  
$\sum_{i=1}^{n} 1 = n$
**2. Total copying cost:**  
$C(n)=1+2+4+\cdots+2^m=\sum_{j=0}^{m}2^j=\frac{2^{m+1}-1}{2-1}=2^{m+1}-1$
- Bounds on $m$: $2^m \le n-1 < 2^{m+1}$
- Upper bound: $C(n)=2^{m+1}-1 \le 2(n-1)-1 = 2n-3 < 2n$
- Lower bound: $C(n)=2^{m+1}-1 \ge (n-1)-1+1 = n-1$ (since $2^{m+1}>n-1$, so $2^{m+1}\ge n$)
- So $n-1 \le C(n) \le 2n-3$, which gives $C(n)=\Theta(n)$
- Exact case $n=2^k$: resizes copy $1,2,\dots,2^{k-1}$, so $C(n)=2^k-1=n-1$
**3. Total cost of all `n` operations:**  
$T(n)=n + C(n)$
- Upper bound: $T(n)\le n+(2n-3)=3n-3$
- Lower bound: $T(n)\ge n+(n-1)=2n-1$
- $T(n)=\Theta(n)$
- Exact case $n=2^k$: $T(n)=n+(n-1)=2n-1$
**4. Amortized cost per append:**  
$\frac{T(n)}{n}\le\frac{3n-3}{n}<3$ and $\frac{T(n)}{n}\ge\frac{2n-1}{n}\ge 1$  
Amortized cost = $\Theta(1)$ (at most 3 units per append).

### **E3. Hash-table resizing — 3 marks**
A hash table doubles its capacity whenever its load factor reaches a fixed threshold. Assume hash operations take expected Θ(1) time when no resize occurs.
Answer:
1. What is the expected amortized insertion complexity?
2. Why can an individual insertion still take Θ(n) time?
3. What assumption is needed when claiming expected Θ(1) hash-table insertion?

~={green}**ANSWER**=~:
**Hash-table resizing: capacity doubles when load factor reaches threshold $\alpha$**
**1. Expected amortized insertion:** $\Theta(1)$
- Resizes occur when the table holds $\alpha m_0,\ 2\alpha m_0,\ 4\alpha m_0,\dots$ elements (capacity $m_0, 2m_0, 4m_0,\dots$), and each resize rehashes all current elements.
- Total rehash cost for $n$ inserts: $\alpha m_0(1+2+4+\cdots+2^j)=\Theta(n)$, a geometric series dominated by its last term, which is below $n$.
- Total cost $=n\cdot\Theta(1)+\Theta(n)=\Theta(n)$, so amortized cost per insert $=\Theta(1)$.
**2. Why one insertion can take $\Theta(n)$:** The insertion that pushes the load factor to the threshold triggers a resize. All $n$ stored elements must be rehashed into the new, larger table, because their positions depend on the capacity. That single insertion costs $\Theta(n)$. This is rare, and its cost is spread over the $\Theta(n)$ cheap insertions before it.
**3. Assumption needed:**
- **Hash quality:** The hash function distributes keys roughly uniformly (simple uniform hashing, or a randomly chosen universal hash function), so expected chain length or probe count is $O(1)$ at a bounded load factor.
- **Bounded load factor:** The threshold is a constant, so the load factor never exceeds it.
- Without uniformity (for example, adversarial keys all colliding), a single operation can take $\Theta(n)$ even with no resize, and expected $\Theta(1)$ fails.

# **Section F — Constraint Reading**
### **F1. Small input — 5 marks**
A problem has:
- \(1 \leq n \leq 20\)
- Each element is an integer.
- You need to determine whether some subset satisfies a given condition.
Answer:
1. Name three plausible time complexities that might be feasible.
2. Is \(O(2^n)\) automatically unacceptable here? Explain.
3. Would \(O(n!)\) necessarily be impossible? Explain the role of the actual upper bound.
4. What family of algorithmic approaches should you consider for this input size?
~={green}ANSWER=~:
**Small input: $1\le n\le 20$, decide whether some subset satisfies a condition**
**1. Three plausible feasible complexities:**
- $O(2^n)$: $2^{20}=1{,}048{,}576\approx10^6$ subsets
- $O(n\cdot 2^n)$: $20\cdot 2^{20}\approx2\times10^7$ (check each subset in $O(n)$)
- $O(2^{n/2}\cdot n)$ via meet-in-the-middle, or $O(3^{n/2})$-style pruned search. Also feasible: $O(n^2\cdot 2^n)\approx4\times10^8$ if the budget is generous, though it is borderline.
**2. Is $O(2^n)$ automatically unacceptable?** No.
- "Exponential" is not a verdict. Feasibility depends on the actual bound, not the asymptotic class.
- At $n=20$, $2^n\approx10^6$ elementary steps, well under the typical budget of about $10^8$ simple operations per second-scale limit.
- Subset enumeration is in fact the intended solution for the subset question here: the search space is exactly $2^n$ subsets.
- Caveat: the per-subset check matters. $O(n)$ per subset gives $\approx2\times10^7$, fine. $O(n^2)$ or more starts to approach the limit, so incremental evaluation (Gray code, or reusing the sum of a smaller mask) is worth using.
**3. Would $O(n!)$ necessarily be impossible?** Not necessarily, but at $n=20$ it is.
- $20!\approx2.4\times10^{18}$, far beyond $10^8$–$10^9$ operations. So full permutation enumeration is infeasible at the upper bound.
- The role of the upper bound: feasibility is decided by plugging the worst-case $n$ into the cost. $n!$ is fine at $n\le10$ ($10!=3{,}628{,}800$) and borderline at $n=11$ ($\approx4\times10^7$) or $12$ ($\approx4.8\times10^8$), but not at 20.
- Also, the question is about subsets, so permutations are the wrong search space: order does not matter, which is a $2^n$ problem rather than an $n!$ problem.
**4. Algorithmic families to consider:**
- **Brute force with bitmask enumeration:** loop masks $0$ to $2^n-1$.
- **Backtracking / recursion** (include or exclude each element), with pruning when the condition can no longer be met.
- **Meet-in-the-middle:** split into two halves of 10, enumerate $2^{10}$ subsets each, combine with sorting or a hash set. Cost $\approx O(2^{n/2}\cdot n)$.
- If the condition is a target sum with small values, pseudo-polynomial DP is also an option, but it is not needed at this $n$.

### **F2. Pair problem — 5 marks**
A problem has:
- \(1 \leq n \leq 10^5\)
- You must determine whether any two elements sum to a target.
- A straightforward approach checks every pair.
Answer:
1. Give the time complexity of checking every pair.
2. Is that approach likely to be feasible? Justify using the constraint.
3. Name two alternative approaches and their expected time complexities.
4. Which approach would you initially investigate, and why?
Do not write code. Focus on the constraint-driven decision.
~={green}**ANSWER**=~:
**Two-sum: $1\le n\le 10^5$, decide whether any two elements sum to a target**
**1. Time complexity of checking every pair:** $\binom{n}{2}=\frac{n(n-1)}{2}$ pairs at $\Theta(1)$ each, so $\Theta(n^2)$.
**2. Feasible?** Almost certainly not.
- At $n=10^5$: $\frac{n(n-1)}{2}\approx5\times10^9$ pair checks.
- A typical budget is about $10^8$ simple operations per second-scale limit (an estimate, since it depends on language and judge). Pure Python manages roughly $10^7$ per second, so this is about 50 times over budget even in a fast compiled language, and far worse in Python.
- The constraint is the signal: $n=10^5$ rules out $\Theta(n^2)$ and points to $O(n\log n)$ or $O(n)$.
**3. Two alternatives:**
- **Hash set / hash map:** for each element $x$, check whether $\text{target}-x$ was already seen, then insert $x$. Expected $\Theta(n)$ time, $\Theta(n)$ extra space. Expected, not worst-case, because it relies on the hashing assumption discussed earlier.
- **Sort + two pointers:** sort, then move one pointer from each end inward based on whether the current sum is below or above the target. $\Theta(n\log n)$ for the sort plus $\Theta(n)$ for the scan, so $\Theta(n\log n)$ total. Extra space is $O(1)$ to $O(n)$ depending on the sort.
- (Also valid: sort + binary search per element, $\Theta(n\log n)$.)
**4. Initial choice:** The hash-set approach.
- It is the lowest complexity ($\Theta(n)$ expected) and the simplest to get right in one pass.
- It does not need the original order destroyed. Sorting would lose indices if they are required.
- Details to check before committing: whether the two elements must be at distinct positions (the seen-before ordering handles this), whether duplicates matter (for example $x+x=\text{target}$ needs two copies), and whether memory for $10^5$ entries is acceptable. It is, at roughly a few MB.
- Fall back to sort + two pointers if worst-case guarantees matter more than expected time, or if memory must be $O(1)$ extra.

### **F3. Huge numeric bound — 5 marks**
A problem asks whether a positive integer \(x\) is prime, with:
\[ 1 \leq x \leq 10^9 \]
Answer:
1. Why is an \(O(x)\) algorithm generally unsuitable?
2. Give the time complexity of trial division up to \(\sqrt{x}\).
3. Estimate the maximum number of trial divisors that need to be checked when \(x=10^9\).
4. Name one more efficient family of approaches you could investigate if the problem involved many primality queries.
5. Explain why the magnitude of the values and the number of input elements are different constraint dimensions.
**Primality: $1\le x\le 10^9$, decide whether $x$ is prime**
**1. Why $O(x)$ is unsuitable:** At $x=10^9$ it needs about $10^9$ divisibility checks. That is roughly 10 times over a typical $10^8$ operations budget (an estimate, since it depends on language and judge), and in pure Python (about $10^7$ operations per second) it takes on the order of 100 seconds. The constraint is on the _value_ of $x$, so a loop that runs $x$ times scales with the magnitude directly.
**2. Trial division up to $\sqrt{x}$:** $O(\sqrt{x})$ divisions, each $\Theta(1)$ for machine-sized integers.
- Correctness: if $x=ab$ with $1<a\le b$, then $a\le\sqrt{x}$, so any composite has a divisor at most $\sqrt{x}$.
**3. Maximum trial divisors at $x=10^9$:**
- $\sqrt{10^9}\approx31{,}623$ (naive: every integer $2$ to $31{,}623$, about $3.2\times10^4$ checks)
- Test only $2$ and odd numbers: about $1.6\times10^4$
- Test only $2$, $3$, and numbers of the form $6k\pm1$: about $1.05\times10^4$
- All of these are trivial for a single query.
**4. Families for many primality queries:**
- **Sieve of Eratosthenes** (precompute primes up to a bound $N$): $O(N\log\log N)$ preprocessing, then $O(1)$ lookup per query. This is practical only if $N$ is modest, roughly up to $10^7$ to $10^8$.
- **Sieve primes up to $\sqrt{10^9}\approx31{,}623$, then divide only by primes:** about $3{,}400$ primes, so roughly $3.4\times10^3$ checks per query instead of $3\times10^4$.
- **Miller–Rabin** (probabilistic, or deterministic with fixed witness sets for bounded $x$): $O(k\log^2 x)$ per query, which handles $x$ far beyond what $\sqrt{x}$ division can.
**5. Magnitude versus number of elements:**
- **Number of elements ($n$):** how many items the input contains. It controls how many times you do per-element work.
- **Magnitude ($x$, or values $a_i$):** how large each number is. It controls the cost _within_ one element's work when the algorithm loops over the value.
- They are independent. A single input of size $n=1$ with $x=10^9$ still breaks an $O(x)$ loop, while $n=10^5$ elements that are all below $100$ are cheap.
- A related point: input _size_ in bits is $\log_2 x\approx30$ here, so $O(\sqrt{x})=O(2^{(\log_2 x)/2})$ is exponential in the bit length. This is why trial division is called pseudo-polynomial in $x$ but not polynomial in the input size.
- With both together, $q$ queries of trial division cost $O(q\sqrt{x_{\max}})$, so both dimensions enter the budget.

# RESULTS



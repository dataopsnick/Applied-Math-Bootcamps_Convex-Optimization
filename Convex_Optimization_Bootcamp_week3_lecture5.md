# Duality in Optimization: A Deep Dive
## Week 3, Lecture 5: Convex Sets, Functions, and Separation Theorems

### Learning Objectives
By the end of this lecture, students will be able to:
1. Recognize and construct convex sets using various characterizations
2. Understand and apply properties of convex functions
3. Use Jensen's inequality and its applications to optimization
4. Apply separation theorems to prove duality results
5. Construct supporting hyperplanes and interpret their geometric meaning
6. Connect convex analysis to optimization theory and duality

---

## 1. Why Convex Analysis?

### 1.1 The Limitations of Lagrangian Duality

From Weeks 1-2, we studied **Lagrangian duality** for constrained optimization:
$$\begin{align}
\text{minimize} \quad & f(x) \\
\text{subject to} \quad & g_i(x) \leq 0, \quad h_j(x) = 0
\end{align}$$

**Limitations:**
1. **Format dependence:** Requires explicit constraints
2. **Non-uniqueness:** Same problem can have different Lagrangian formulations
3. **Scope:** What about problems like $\min\{f(x) + g(Ax)\}$?

### 1.2 Towards Fenchel Duality

**Fenchel duality** provides a more general framework based on:
- **Conjugate functions** (dual of any convex function)
- **Geometric separation** (supporting hyperplanes)
- **Perturbation theory** (how optimal value changes with problem data)

**Key Insight:** Every convex function has a "natural dual" via the **Fenchel conjugate**.

### 1.3 The Convex Analysis Toolkit

To understand Fenchel duality, we need:
1. **Convex sets:** Domain of definition
2. **Convex functions:** Objects being dualized  
3. **Separation theorems:** Geometric foundation of duality
4. **Conjugate functions:** The duality transformation itself

---

## 2. Convex Sets

### 2.1 Basic Definitions

**Definition 2.1 (Convex Set):** A set $C \subseteq \mathbb{R}^n$ is **convex** if for all $x, y \in C$ and all $\lambda \in [0,1]$:
$$\lambda x + (1-\lambda) y \in C$$

**Geometric Interpretation:** Any line segment between two points in $C$ lies entirely within $C$.

**Definition 2.2 (Convex Hull):** The **convex hull** of a set $S$ is:
$$\text{conv}(S) = \left\{\sum_{i=1}^k \lambda_i x_i : x_i \in S, \lambda_i \geq 0, \sum_{i=1}^k \lambda_i = 1, k \geq 1\right\}$$

### 2.2 Examples of Convex Sets

**Basic Examples:**
1. **Hyperplanes:** $\{x : a^T x = b\}$ for $a \neq 0$
2. **Halfspaces:** $\{x : a^T x \leq b\}$ for $a \neq 0$  
3. **Balls:** $\{x : \|x - x_c\|_p \leq r\}$ for $p \geq 1$
4. **Ellipsoids:** $\{x : (x-x_c)^T P^{-1} (x-x_c) \leq 1\}$ for $P \succ 0$

**Advanced Examples:**
5. **Positive semidefinite cone:** $\mathbb{S}_+^n = \{X \in \mathbb{S}^n : X \succeq 0\}$
6. **Probability simplex:** $\Delta_n = \{x \in \mathbb{R}^n : x_i \geq 0, \sum_i x_i = 1\}$
7. **Second-order cone:** $\{(x, t) : \|x\|_2 \leq t\}$

### 2.3 Operations Preserving Convexity

**Theorem 2.1 (Convexity Preservation):** The following operations preserve convexity:

1. **Intersection:** If $C_1, C_2$ are convex, then $C_1 \cap C_2$ is convex
2. **Minkowski sum:** $C_1 + C_2 = \{x + y : x \in C_1, y \in C_2\}$
3. **Affine transformation:** $f(C) = \{Ax + b : x \in C\}$ for $A \in \mathbb{R}^{m \times n}$, $b \in \mathbb{R}^m$
4. **Cartesian product:** $C_1 \times C_2 = \{(x,y) : x \in C_1, y \in C_2\}$
5. **Conic hull:** $\{\lambda x : x \in C, \lambda \geq 0\}$

**Proof of Intersection:** Let $x, y \in C_1 \cap C_2$ and $\lambda \in [0,1]$. Then:
- $x, y \in C_1$ and $C_1$ convex ⇒ $\lambda x + (1-\lambda)y \in C_1$
- $x, y \in C_2$ and $C_2$ convex ⇒ $\lambda x + (1-\lambda)y \in C_2$
- Therefore $\lambda x + (1-\lambda)y \in C_1 \cap C_2$

### 2.4 Interior and Closure

**Definition 2.3:** For a convex set $C$:
- **Interior:** $\text{int}(C) = \{x \in C : \exists \epsilon > 0, B(x,\epsilon) \subset C\}$
- **Relative interior:** $\text{relint}(C) = \{x \in C : \exists \epsilon > 0, B(x,\epsilon) \cap \text{aff}(C) \subset C\}$
- **Closure:** $\text{cl}(C) = \{x : \exists x_k \in C, x_k \to x\}$

**Key Property:** For convex sets, $\text{relint}(C) \neq \emptyset$ unless $C = \emptyset$.

---

## 3. Convex Functions

### 3.1 Definition and Basic Properties

**Definition 3.1 (Convex Function):** A function $f: \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}$ is **convex** if its **domain** $\text{dom } f = \{x : f(x) < +\infty\}$ is convex and for all $x, y \in \text{dom } f$ and $\lambda \in [0,1]$:
$$f(\lambda x + (1-\lambda) y) \leq \lambda f(x) + (1-\lambda) f(y)$$

**Definition 3.2 (Strictly Convex):** $f$ is **strictly convex** if the inequality is strict for $x \neq y$ and $\lambda \in (0,1)$.

**Definition 3.3 (Strongly Convex):** $f$ is **$\mu$-strongly convex** if $f(x) - \frac{\mu}{2}\|x\|^2$ is convex.

### 3.2 Examples of Convex Functions

**Basic Examples:**
1. **Affine functions:** $f(x) = a^T x + b$
2. **Quadratic forms:** $f(x) = \frac{1}{2}x^T P x + q^T x + r$ for $P \succeq 0$
3. **Norms:** $f(x) = \|x\|_p$ for $p \geq 1$
4. **Exponential:** $f(x) = e^{ax}$ for any $a$
5. **Logarithmic:** $f(x) = -\log x$ on $(0,\infty)$

**Advanced Examples:**
6. **Log-sum-exp:** $f(x) = \log(\sum_{i=1}^n e^{x_i})$
7. **Matrix log-determinant:** $f(X) = -\log \det(X)$ on $\mathbb{S}_{++}^n$
8. **Support function:** $f(x) = \sup_{y \in C} y^T x$ for convex $C$

### 3.3 Operations Preserving Convexity

**Theorem 3.1:** The following operations preserve convexity:

1. **Non-negative combination:** $\alpha f + \beta g$ for $\alpha, \beta \geq 0$
2. **Pointwise maximum:** $f(x) = \max\{f_1(x), \ldots, f_m(x)\}$
3. **Pointwise supremum:** $f(x) = \sup_{y \in \mathcal{Y}} g(x, y)$ (if $g(\cdot, y)$ convex for each $y$)
4. **Composition with affine:** $f(Ax + b)$ for convex $f$
5. **Perspective:** $g(x, t) = tf(x/t)$ for $t > 0$ and convex $f$

### 3.4 Jensen's Inequality

**Theorem 3.2 (Jensen's Inequality):** If $f$ is convex and $\lambda_i \geq 0$ with $\sum_{i=1}^k \lambda_i = 1$, then:
$$f\left(\sum_{i=1}^k \lambda_i x_i\right) \leq \sum_{i=1}^k \lambda_i f(x_i)$$

**Continuous Version:** If $f$ is convex and $\mu$ is a probability measure, then:
$$f\left(\int x \, d\mu(x)\right) \leq \int f(x) \, d\mu(x)$$

**Application to Optimization:** Jensen's inequality is fundamental to:
- **Weak duality** (as we saw in Lectures 3-4)
- **Convex relaxations**
- **Variational inequalities**

---

## 4. First and Second-Order Characterizations

### 4.1 First-Order Characterization

**Theorem 4.1:** If $f$ is differentiable, then $f$ is convex if and only if $\text{dom } f$ is convex and:
$$f(y) \geq f(x) + \nabla f(x)^T (y - x) \quad \forall x, y \in \text{dom } f$$

**Geometric Interpretation:** The graph of $f$ lies above all its tangent hyperplanes.

**Proof Sketch:**
- **($\Rightarrow$)** Use convexity and take limit as $\lambda \to 0$ in $f(x + \lambda(y-x)) \leq \lambda f(y) + (1-\lambda)f(x)$
- **($\Leftarrow$)** For any $x, y$ and $\lambda \in [0,1]$, apply the condition twice

**Corollary 4.1:** If $f$ is convex and differentiable, then $x^*$ is a global minimum if and only if $\nabla f(x^*) = 0$.

### 4.2 Second-Order Characterization

**Theorem 4.2:** If $f$ is twice differentiable, then $f$ is convex if and only if $\text{dom } f$ is convex and:
$$\nabla^2 f(x) \succeq 0 \quad \forall x \in \text{dom } f$$

**Proof:** Use Taylor expansion and the first-order characterization.

**Example 4.1:** For $f(x) = x^T P x$, we have $\nabla^2 f(x) = 2P$. Thus $f$ is convex ⟺ $P \succeq 0$.

---

## 5. Separation Theorems

### 5.1 The Fundamental Separation Theorem

**Theorem 5.1 (Separating Hyperplane Theorem):** Let $A$ and $B$ be non-empty disjoint convex sets in $\mathbb{R}^n$. Then there exists $a \neq 0$ and $b$ such that:
$$a^T x \leq b \leq a^T y \quad \forall x \in A, \forall y \in B$$

**Geometric Interpretation:** Convex sets can be separated by a hyperplane.

**Proof Idea:**
1. Consider the set $C = A - B = \{x - y : x \in A, y \in B\}$
2. Show $C$ is convex and $0 \notin C$
3. Find the point in $C$ closest to origin (this exists by compactness arguments)
4. The separating hyperplane is perpendicular to this closest point

### 5.2 Strong Separation

**Theorem 5.2 (Strong Separation):** Let $A$ and $B$ be non-empty disjoint convex sets where one is compact and the other is closed. Then there exists $a \neq 0$ and $b$ such that:
$$a^T x < b < a^T y \quad \forall x \in A, \forall y \in B$$

**Difference:** Strong separation has **strict inequalities**.

### 5.3 Supporting Hyperplanes

**Definition 5.1 (Supporting Hyperplane):** Let $C$ be a convex set and $x_0 \in \text{boundary}(C)$. A hyperplane $\{x : a^T x = a^T x_0\}$ is **supporting** to $C$ at $x_0$ if:
$$a^T x \leq a^T x_0 \quad \forall x \in C$$

**Theorem 5.3 (Supporting Hyperplane Theorem):** For any convex set $C$ and any boundary point $x_0 \in \partial C$, there exists a supporting hyperplane to $C$ at $x_0$.

**Proof:** Apply separating hyperplane theorem to $\{x_0\}$ and $C \setminus \{x_0\}$.

### 5.4 Connection to Optimization

**Key Insight:** Supporting hyperplanes are intimately connected to **optimality conditions**.

**Theorem 5.4:** Let $f$ be convex and $x^*$ a global minimum. Then:
$$0 \in \partial f(x^*)$$

where $\partial f(x^*)$ is the **subdifferential** (set of all subgradients).

This connects separation theory to optimization via the **subdifferential calculus**.

---

## 6. Applications to Duality Theory

### 6.1 Geometric Foundation of Duality

The separation theorems provide the **geometric foundation** for all duality theories:

1. **Lagrangian Duality:** Separates the epigraph of the optimal value function
2. **Fenchel Duality:** Based on supporting hyperplanes to convex functions
3. **Linear Programming Duality:** Separates primal and dual feasible regions

### 6.2 The Optimal Value Function Revisited

Consider the problem:
$$p(u) = \inf \{f(x) : g(x) \leq u\}$$

**Key Observation:** The function $p(u)$ is convex in $u$ (even if the original problem is non-convex!).

**Supporting Hyperplane Interpretation:** If $(\lambda^*, u^*)$ is a supporting hyperplane to the epigraph of $p$ at $(0, p(0))$, then:
$$p(u) \geq p(0) - \lambda^{*T} u$$

This gives us the **dual bound:** $p(0) \geq p(u) + \lambda^{*T} u$ for all $u$.

### 6.3 Preview: From Separation to Conjugacy

The supporting hyperplane theorem leads naturally to the **Fenchel conjugate**:

$$f^*(y) = \sup_x \{y^T x - f(x)\}$$

**Geometric Meaning:** $f^*(y)$ is the $y$-intercept of the supporting hyperplane with slope $y$.

This will be our main topic in Lecture 6!

---

## 7. Computational Aspects

### 7.1 Checking Convexity

**For Sets:**
- **Polytopes:** Check that each defining inequality represents a halfspace
- **Quadratic sets:** $\{x : x^T P x + 2q^T x + r \leq 0\}$ is convex ⟺ $P \succeq 0$
- **General:** Often use preservation operations

**For Functions:**
- **Quadratic:** Check $\nabla^2 f(x) \succeq 0$
- **Composite:** Use composition rules
- **Pointwise maximum:** Check convexity of each component

### 7.2 Computing Separating Hyperplanes

**Algorithm for Two Polytopes:**
```
Given: A = {x : A₁x ≤ b₁}, B = {x : A₂x ≤ b₂}

1. Solve: minimize ‖x - y‖²
         subject to x ∈ A, y ∈ B

2. If optimal value > 0: 
   separating hyperplane is a^T x = b where a = x* - y*
   
3. If optimal value = 0:
   sets intersect (A ∩ B ≠ ∅)
```

### 7.3 Applications in Algorithm Design

**Interior-Point Methods:** Use barrier functions to stay away from boundary
**Cutting-Plane Methods:** Generate separating hyperplanes iteratively  
**Bundle Methods:** Collect subgradients (supporting hyperplanes) to approximate functions

---

## Exercises

### Basic Problems

**Exercise 5.1:** Determine which of the following sets are convex:
a) $\{x \in \mathbb{R}^2 : x_1^2 + x_2^2 \leq 1, x_1 x_2 \geq 0\}$
b) $\{x \in \mathbb{R}^2 : x_1 x_2 \geq 1, x_1, x_2 > 0\}$  
c) $\{x \in \mathbb{R}^n : \|x\|_0 \leq k\}$ (number of nonzeros ≤ k)
d) $\{(x,t) \in \mathbb{R}^{n+1} : \|x\|_2 \leq t\}$

**Exercise 5.2:** Determine which functions are convex:
a) $f(x) = |x|^p$ for $p \geq 1$
b) $f(x) = x^3$ on $\mathbb{R}$
c) $f(x) = x^3$ on $[0, \infty)$
d) $f(x,y) = xy$ on $\{(x,y) : x,y > 0\}$
e) $f(X) = \text{tr}(X^{-1})$ on $\mathbb{S}_{++}^n$

**Exercise 5.3:** Show that the following operations preserve convexity of sets:
a) Intersection  
b) Affine transformation
c) Cartesian product

### Intermediate Problems

**Exercise 5.4:** **Jensen's Inequality Applications**
a) Prove that the arithmetic mean exceeds the geometric mean using Jensen's inequality
b) Show that $\log(\text{tr}(e^X)) \geq \text{tr}(X)$ for $X \in \mathbb{S}^n$ using Jensen's inequality
c) Prove that the log-sum-exp function is convex

**Exercise 5.5:** **Separation in Portfolio Theory**
Consider two portfolio sets:
- $A = \{x : \mu^T x \geq r_1, \mathbf{1}^T x = 1, x \geq 0\}$
- $B = \{x : \mu^T x \geq r_2, \mathbf{1}^T x = 1, x \geq 0\}$

where $r_1 < r_2$. Find the separating hyperplane between $A \setminus B$ and $B \setminus A$.

**Exercise 5.6:** **Convex Hulls and Optimization**
a) Show that $\text{conv}(S)$ is the intersection of all convex sets containing $S$
b) For finite $S = \{x_1, \ldots, x_k\}$, the optimization problem minimize $c^T x$ subject to $x \in \text{conv}(S)$ can be written as an LP
c) Formulate this LP explicitly

### Theoretical Problems

**Exercise 5.7:** **Supporting Hyperplane Construction**
For the convex function $f(x) = \|x\|_2$:
a) Find all supporting hyperplanes at $x = 0$
b) Find the supporting hyperplane at any $x \neq 0$  
c) Show that the subdifferential $\partial f(0) = \{g : \|g\|_2 \leq 1\}$

**Exercise 5.8:** **Strong vs Weak Separation**
a) Give an example where weak separation is possible but strong separation fails
b) Show that if $A$ is compact, $B$ is closed, and $A \cap B = \emptyset$, then strong separation is possible
c) What if both $A$ and $B$ are closed but neither is compact?

**Exercise 5.9:** **Convexity of Optimal Value Functions**
Consider $p(u) = \inf\{f(x) : g(x) \leq u\}$ where $f$ and $g$ are not necessarily convex.
a) Show that $p(u)$ is convex in $u$
b) Give an example where $f$ and $g$ are non-convex but $p$ is still convex  
c) Interpret this result in terms of duality theory

**Exercise 5.10:** **Recession Cones and Unboundedness**
For a convex set $C$, define its **recession cone**:
$$\text{rec}(C) = \{d : x + td \in C \text{ for all } x \in C \text{ and } t \geq 0\}$$

a) Show that $\text{rec}(C)$ is a convex cone
b) Show that $C$ is bounded if and only if $\text{rec}(C) = \{0\}$
c) For the feasible region of an LP, relate $\text{rec}(C)$ to the existence of unbounded optimal solutions

---

## Further Reading

1. **Rockafellar, R.T.** *Convex Analysis*, Chapters 1-18
2. **Boyd, S. & Vandenberghe, L.** *Convex Optimization*, Chapters 2-3
3. **Bertsekas, D.P.** *Convex Optimization Theory*, Chapters 1-3

---

## Preparation for Next Lecture

**Coming Up: Conjugate Functions and Subdifferentials**

We'll build on today's foundation to introduce:

1. **Fenchel Conjugate:** The "natural dual" of any convex function
2. **Subdifferentials:** Generalized gradients for non-smooth functions  
3. **Conjugate Calculus:** Rules for computing conjugates
4. **Moreau's Theorem:** The fundamental duality relationship

**Key Questions:**
- How do we define the "dual" of a function that isn't arising from a constrained optimization problem?
- What is the relationship between supporting hyperplanes and gradients?
- How does the Fenchel conjugate generalize Lagrangian duality?

**Next Time:** We'll see how separation theorems lead naturally to conjugate functions, setting the stage for Fenchel duality theory in Week 3, Lecture 6!
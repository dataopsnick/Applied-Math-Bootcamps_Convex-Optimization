# Duality in Optimization: A Deep Dive
## Week 3, Lecture 6: Conjugate Functions and Subdifferentials

### Learning Objectives
By the end of this lecture, students will be able to:
1. Compute Fenchel conjugates of common functions
2. Understand and apply the geometric interpretation of conjugate functions
3. Use subdifferentials to characterize optimality in non-smooth optimization
4. Apply subdifferential calculus rules to composite functions
5. Connect conjugate functions to supporting hyperplanes and duality
6. Understand Moreau's theorem and the bidual relationship

---

## 1. From Supporting Hyperplanes to Conjugate Functions

### 1.1 Motivation: The Dual of a Function

In Lecture 5, we saw that supporting hyperplanes are fundamental to convex analysis. Now we ask:

**Can we associate a "dual function" to any convex function $f$?**

**Geometric Intuition:** For each slope $y$, find the supporting hyperplane of $f$ with that slope, and record its $y$-intercept.

**Mathematical Formulation:** The **Fenchel conjugate** captures this idea precisely.

### 1.2 The Key Insight

For a convex function $f$, each supporting hyperplane at point $x$ can be written as:
$$\text{graph}(f) \text{ lies above } \{(u, t) : t = y^T u + b\}$$

where $y = \nabla f(x)$ (if $f$ is differentiable) and $b = f(x) - y^T x$.

**Rearranging:** $b = f(x) - y^T x$ means the $y$-intercept is $f(x) - y^T x$.

**Taking the supremum:** To find the "best" (highest) $y$-intercept for slope $y$:
$$f^*(y) = \sup_x \{y^T x - f(x)\}$$

This is the **Fenchel conjugate**!

---

## 2. The Fenchel Conjugate

### 2.1 Definition

**Definition 2.1 (Fenchel Conjugate):** For a function $f: \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}$, the **Fenchel conjugate** (or **convex conjugate**) is:
$$f^*(y) = \sup_{x \in \mathbb{R}^n} \{y^T x - f(x)\}$$

**Domain:** $\text{dom } f^* = \{y : f^*(y) < +\infty\}$

**Alternative Names:** Legendre transform, Legendre-Fenchel transform

### 2.2 Geometric Interpretation

**For each $y$:** $f^*(y)$ is the maximum "gap" between the linear function $y^T x$ and $f(x)$

**Graphically:** 
- Consider all lines with slope $y$: $\{(x,t) : t = y^T x + c\}$
- Find the largest $c$ such that the line lies below $\text{epi}(f)$
- Then $f^*(y) = c$

**Supporting Hyperplane View:** $f^*(y)$ is the $y$-intercept of the supporting hyperplane to $\text{epi}(f)$ with normal vector $(y, -1)$.

### 2.3 Basic Properties

**Theorem 2.1 (Properties of Conjugate):** For any function $f$:

1. **Always convex:** $f^*$ is convex (even if $f$ is not!)
2. **Always closed:** $f^*$ is lower semicontinuous
3. **Fenchel-Young inequality:** $f(x) + f^*(y) \geq y^T x$ for all $x, y$

**Proof of Convexity:** $f^*(y)$ is the pointwise supremum of affine functions $g_x(y) = y^T x - f(x)$. Since affine functions are convex, their pointwise supremum is convex.

**Proof of Fenchel-Young:** By definition, $f^*(y) \geq y^T x - f(x)$ for all $x$.

### 2.4 Examples of Conjugate Functions

**Example 2.1 (Quadratic Function):** Let $f(x) = \frac{1}{2}x^T Q x$ where $Q \succ 0$.

$$f^*(y) = \sup_x \left\{y^T x - \frac{1}{2}x^T Q x\right\}$$

Taking the derivative: $\frac{d}{dx}[y^T x - \frac{1}{2}x^T Q x] = y - Qx = 0 \Rightarrow x^* = Q^{-1}y$

Therefore: $f^*(y) = y^T Q^{-1} y - \frac{1}{2}y^T Q^{-1} Q Q^{-1} y = \frac{1}{2}y^T Q^{-1} y$

**Example 2.2 (Norm Functions):** 

For $f(x) = \|x\|_p$ where $p > 1$:
$$f^*(y) = \begin{cases}
0 & \text{if } \|y\|_q \leq 1 \\
+\infty & \text{otherwise}
\end{cases}$$
where $\frac{1}{p} + \frac{1}{q} = 1$ (Hölder conjugates).

**Proof Idea:** Use Hölder's inequality: $y^T x \leq \|y\|_q \|x\|_p$.

**Example 2.3 (Exponential Function):** Let $f(x) = e^x$ on $\mathbb{R}$.

$$f^*(y) = \sup_x \{yx - e^x\}$$

Taking derivative: $y - e^x = 0 \Rightarrow x^* = \log y$ (for $y > 0$)

Therefore: $f^*(y) = \begin{cases}
y \log y - y & \text{if } y > 0 \\
0 & \text{if } y = 0 \\
+\infty & \text{if } y < 0
\end{cases}$

**Example 2.4 (Indicator Function):** Let $f(x) = I_C(x)$ where $C$ is convex.

$$f^*(y) = \sup_{x \in C} y^T x = \sigma_C(y)$$

This is the **support function** of $C$!

---

## 3. Subdifferentials

### 3.1 Definition and Motivation

**Problem:** For non-smooth convex functions, gradients don't exist everywhere.

**Example:** $f(x) = |x|$ is not differentiable at $x = 0$.

**Solution:** Generalize the derivative concept using **subdifferentials**.

**Definition 3.1 (Subdifferential):** For a convex function $f$ and point $x \in \text{dom } f$, the **subdifferential** is:
$$\partial f(x) = \{g \in \mathbb{R}^n : f(y) \geq f(x) + g^T(y - x) \text{ for all } y\}$$

**Elements:** $g \in \partial f(x)$ are called **subgradients**.

### 3.2 Geometric Interpretation

**Subgradients** are slopes of **supporting hyperplanes** to the epigraph of $f$ at $(x, f(x))$.

**Key Insight:** 
- If $f$ is differentiable at $x$: $\partial f(x) = \{\nabla f(x)\}$ (singleton)
- If $f$ is not differentiable at $x$: $\partial f(x)$ contains multiple subgradients

**Visual:** The subdifferential captures all possible "slopes" of the function at a point.

### 3.3 Examples of Subdifferentials

**Example 3.1 (Absolute Value):** For $f(x) = |x|$:
$$\partial f(x) = \begin{cases}
\{-1\} & \text{if } x < 0 \\
[-1, 1] & \text{if } x = 0 \\
\{1\} & \text{if } x > 0
\end{cases}$$

**Example 3.2 (Max Function):** For $f(x) = \max\{x_1, x_2\}$:
$$\partial f(x) = \begin{cases}
\{(1, 0)\} & \text{if } x_1 > x_2 \\
\{(0, 1)\} & \text{if } x_1 < x_2 \\
\text{conv}\{(1,0), (0,1)\} & \text{if } x_1 = x_2
\end{cases}$$

**Example 3.3 (Norm Functions):** For $f(x) = \|x\|_2$:
$$\partial f(x) = \begin{cases}
\left\{\frac{x}{\|x\|_2}\right\} & \text{if } x \neq 0 \\
\{g : \|g\|_2 \leq 1\} & \text{if } x = 0
\end{cases}$$

### 3.4 Properties of Subdifferentials

**Theorem 3.1 (Basic Properties):**

1. **Non-empty:** If $x \in \text{int}(\text{dom } f)$, then $\partial f(x) \neq \emptyset$
2. **Convex and closed:** $\partial f(x)$ is always a convex, closed set
3. **Bounded:** If $x \in \text{int}(\text{dom } f)$, then $\partial f(x)$ is bounded
4. **Optimality:** $x^*$ minimizes $f$ if and only if $0 \in \partial f(x^*)$

**Proof of Optimality:** 
- ($\Rightarrow$) If $x^*$ minimizes $f$, then $f(y) \geq f(x^*)$ for all $y$, so $0 \in \partial f(x^*)$
- ($\Leftarrow$) If $0 \in \partial f(x^*)$, then $f(y) \geq f(x^*) + 0^T(y - x^*) = f(x^*)$ for all $y$

---

## 4. The Connection: Conjugates and Subdifferentials

### 4.1 The Fundamental Relationship

**Theorem 4.1 (Conjugate-Subdifferential Relationship):** For a convex function $f$:
$$y \in \partial f(x) \iff x \in \partial f^*(y) \iff f(x) + f^*(y) = y^T x$$

**Geometric Meaning:** $(x, y)$ are "conjugate points" where the Fenchel-Young inequality becomes an equality.

**Proof:** 
- $y \in \partial f(x)$ means $f(z) \geq f(x) + y^T(z - x)$ for all $z$
- Rearranging: $y^T x - f(x) \geq y^T z - f(z)$ for all $z$
- Taking supremum over $z$: $y^T x - f(x) \geq f^*(y)$
- But Fenchel-Young gives: $f^*(y) \geq y^T x - f(x)$
- Therefore: $f^*(y) = y^T x - f(x)$, i.e., $f(x) + f^*(y) = y^T x$

### 4.2 Computing Conjugates via Subdifferentials

**Recipe for Computing $f^*$:**
1. For given $y$, solve $y \in \partial f(x)$ to find $x(y)$
2. Then $f^*(y) = y^T x(y) - f(x(y))$

**Example 4.1:** For $f(x) = \frac{1}{2}x^2$:
- $\partial f(x) = \{x\}$, so $y \in \partial f(x)$ means $y = x$
- Therefore $x(y) = y$ and $f^*(y) = y \cdot y - \frac{1}{2}y^2 = \frac{1}{2}y^2$

### 4.3 Moreau's Theorem (The Bidual)

**Definition 4.1 (Bidual):** The **bidual** or **biconjugate** is $f^{**} = (f^*)^*$.

**Theorem 4.2 (Moreau's Theorem):** For any function $f$:
$$f^{**} = \text{cl conv}(f)$$

where $\text{cl conv}(f)$ is the **closed convex hull** of $f$.

**Corollary 4.1:** If $f$ is convex and lower semicontinuous, then $f^{**} = f$.

**Interpretation:** The conjugate operation "convexifies" and "closes" functions.

---

## 5. Subdifferential Calculus

### 5.1 Sum Rule

**Theorem 5.1 (Sum Rule):** If $f$ and $g$ are convex and there exists a point where both are finite and one is continuous, then:
$$\partial(f + g)(x) = \partial f(x) + \partial g(x)$$

**Warning:** The qualification condition is essential! Without it, the rule can fail.

**Example:** Let $f(x) = x$ and $g(x) = -x$ on $\mathbb{R}$. Then $(f + g)(x) = 0$, so $\partial(f + g)(x) = \{0\}$. But $\partial f(x) + \partial g(x) = \{1\} + \{-1\} = \{0\}$. Here it works, but consider...

**Counterexample:** Let $f(x) = I_{[0,\infty)}(x)$ and $g(x) = I_{(-\infty,0]}(x)$. Then $(f + g)(x) = I_{\{0\}}(x)$, but the domains don't have relative interior overlap.

### 5.2 Chain Rule

**Theorem 5.2 (Chain Rule):** Let $g: \mathbb{R}^n \to \mathbb{R}^m$ be affine: $g(x) = Ax + b$. Then:
$$\partial(f \circ g)(x) = A^T \partial f(g(x))$$

**Example:** For $f(x) = \|x\|_2$ and $g(x) = Ax$:
$$\partial \|Ax\|_2 = A^T \partial \|Ax\|_2 = A^T \frac{Ax}{\|Ax\|_2} \quad (\text{if } Ax \neq 0)$$

### 5.3 Max Rule

**Theorem 5.3 (Max Rule):** For $f(x) = \max_{i \in I} f_i(x)$ where $I$ is finite:
$$\partial f(x) = \text{conv}\left\{\bigcup_{i \in I(x)} \partial f_i(x)\right\}$$

where $I(x) = \{i : f_i(x) = f(x)\}$ is the **active index set**.

**Example:** For $f(x_1, x_2) = \max\{x_1, x_2\}$:
- If $x_1 > x_2$: $\partial f(x) = \{(1, 0)\}$
- If $x_1 < x_2$: $\partial f(x) = \{(0, 1)\}$  
- If $x_1 = x_2$: $\partial f(x) = \text{conv}\{(1,0), (0,1)\} = \{(\lambda, 1-\lambda) : \lambda \in [0,1]\}$

---

## 6. Applications and Algorithms

### 6.1 Non-smooth Optimization

**Subgradient Method:**
```
Input: convex function f, starting point x₀
For k = 0, 1, 2, ...
  1. Choose gₖ ∈ ∂f(xₖ)
  2. xₖ₊₁ = xₖ - αₖ gₖ    (step size αₖ > 0)
```

**Convergence:** Under appropriate step size rules, $f(x_k) \to f^*$.

### 6.2 Proximal Operators

**Definition 6.1 (Proximal Operator):** For a convex function $f$:
$$\text{prox}_f(x) = \arg\min_z \left\{f(z) + \frac{1}{2}\|z - x\|^2\right\}$$

**Connection to Subdifferentials:** 
$$z = \text{prox}_f(x) \iff x - z \in \partial f(z)$$

**Examples:**
- $\text{prox}_{I_C}(x) = \text{proj}_C(x)$ (projection onto $C$)
- $\text{prox}_{\|\cdot\|_1}(x) = \text{sign}(x) \max\{|x| - 1, 0\}$ (soft thresholding)

### 6.3 Conjugate Computation Techniques

**Method 1: Direct Optimization**
For simple $f$, solve $\sup_x \{y^T x - f(x)\}$ analytically.

**Method 2: Subdifferential Inversion**
Solve $y \in \partial f(x)$ for $x(y)$, then $f^*(y) = y^T x(y) - f(x(y))$.

**Method 3: Conjugate Rules**
Use properties like:
- $(f + g)^* = f^* \square g^*$ (infimal convolution, when applicable)
- $(\alpha f)^*(y) = \alpha f^*(y/\alpha)$ for $\alpha > 0$
- $(f \circ A)^*(y) = f^*(A^T y)$ for linear $A$

---

## 7. Examples and Computations

### 7.1 Computing Complex Conjugates

**Example 7.1 (Log-Sum-Exp):** For $f(x) = \log(\sum_{i=1}^n e^{x_i})$:

The subdifferential condition $y \in \partial f(x)$ gives:
$$y_i = \frac{e^{x_i}}{\sum_{j=1}^n e^{x_j}}$$

This means $y$ is on the probability simplex: $y \geq 0$, $\sum_i y_i = 1$.

For such $y$, solving for $x$: $x_i = \log y_i + c$ where $c$ is chosen so the constraint is satisfied.

After calculation: $f^*(y) = \sum_{i=1}^n y_i \log y_i$ (negative entropy) if $y$ is on the simplex, $+\infty$ otherwise.

**Example 7.2 (Matrix Functions):** For $f(X) = -\log \det(X)$ on $\mathbb{S}_{++}^n$:

Using matrix calculus: $\nabla f(X) = -X^{-1}$

The subdifferential condition $Y \in \partial f(X)$ gives $Y = -X^{-1}$, so $X = -Y^{-1}$.

Therefore: $f^*(Y) = -\log \det(-Y^{-1}) - \text{tr}(Y \cdot (-Y^{-1})) = \log \det(-Y) + n$ for $Y \prec 0$.

### 7.2 Computational Challenges

**Challenge 1:** Not all conjugates have closed form
**Challenge 2:** Subdifferential calculus rules have qualification conditions
**Challenge 3:** Numerical computation of conjugates can be unstable

**Solutions:**
- Approximation methods (sampling, discretization)
- Specialized algorithms for specific function classes
- Dual methods that avoid explicit conjugate computation

---

## 8. Preview: Connection to Fenchel Duality

### 8.1 The Setup

Consider the **primal problem:**
$$p^* = \inf_x \{f(x) + g(Ax)\}$$

where $f$ and $g$ are convex.

**Key Insight:** We can use conjugate functions to construct a dual problem without explicit constraints!

### 8.2 The Fenchel Dual

The **Fenchel dual problem** is:
$$d^* = \sup_y \{-f^*(-A^T y) - g^*(y)\}$$

**Connection:** This generalizes Lagrangian duality to problems without explicit constraint format.

### 8.3 The Duality Relationship

**Weak Duality:** Always $d^* \leq p^*$

**Strong Duality:** Under regularity conditions (related to the qualification conditions we've seen), $d^* = p^*$.

**Next Lecture:** We'll develop this theory completely and see how it unifies all duality concepts!

---

## Exercises

### Basic Problems

**Exercise 6.1:** Compute the conjugates of:
a) $f(x) = ax + b$ (affine function)
b) $f(x) = \frac{1}{2}x^2 + qx + r$ (quadratic)  
c) $f(x) = |x|$ (absolute value)
d) $f(x) = e^{ax}$ for $a \neq 0$

**Exercise 6.2:** Find the subdifferentials of:
a) $f(x) = |x_1| + |x_2|$ (ℓ₁ norm)
b) $f(x) = \max\{0, x\}$ (ReLU function)
c) $f(x_1, x_2) = \max\{x_1, x_2, 0\}$
d) $f(x) = I_{[0,1]}(x)$ (indicator of [0,1])

**Exercise 6.3:** For $f(x) = \frac{1}{2}\|x\|^2$, verify that $f^* = f$ by direct computation.

### Intermediate Problems

**Exercise 6.4:** **Support Functions**
For a convex set $C$, its support function is $\sigma_C(y) = \sup_{x \in C} y^T x$.
a) Show that $\sigma_C = (I_C)^*$ where $I_C$ is the indicator of $C$
b) Compute $\sigma_C$ for $C = \{x : \|x\|_2 \leq 1\}$
c) Show that $C = \{x : y^T x \leq \sigma_C(y) \text{ for all } y\}$

**Exercise 6.5:** **Moreau Envelope**
The Moreau envelope of $f$ is $f_\lambda(x) = \inf_z \{f(z) + \frac{1}{2\lambda}\|z - x\|^2\}$.
a) Show that $f_\lambda$ is convex and differentiable with $\nabla f_\lambda(x) = \frac{1}{\lambda}(x - \text{prox}_{\lambda f}(x))$
b) Compute $f_\lambda$ explicitly when $f(x) = |x|$
c) Show that $f_\lambda \to f$ pointwise as $\lambda \to 0^+$

**Exercise 6.6:** **Conjugate of Composition**
For $f(x) = g(\|x\|_2)$ where $g: [0,\infty) \to \mathbb{R}$ is convex and increasing:
a) Show that $f^*(y) = g^*(\|y\|_2)$
b) Apply this to compute $(x \mapsto \|x\|_p)^*$ for $p > 1$
c) What happens when $p = 1$?

### Theoretical Problems

**Exercise 6.7:** **Bidual Theorem Proof**
Prove Moreau's theorem: $f^{**} = \text{cl conv}(f)$ for any function $f$.
Hint: Show both $f^{**} \leq \text{cl conv}(f)$ and $f^{**} \geq \text{cl conv}(f)$.

**Exercise 6.8:** **Subdifferential Sum Rule**
a) Give an example where $\partial(f + g)(x) \neq \partial f(x) + \partial g(x)$
b) Prove the sum rule under the assumption that $\text{ri}(\text{dom } f) \cap \text{ri}(\text{dom } g) \neq \emptyset$
c) Show this condition is necessary by constructing a counterexample when it fails

**Exercise 6.9:** **Conjugate Duality**
For convex $f$ and $g$, define the **infimal convolution**: $(f \square g)(x) = \inf_z \{f(z) + g(x - z)\}$.
a) Show that $(f \square g)^* = f^* + g^*$
b) Use this to prove that $(\alpha f)^*(y) = \alpha f^*(y/\alpha)$ for $\alpha > 0$
c) Find conditions under which $(f + g)^* = f^* \square g^*$

**Exercise 6.10:** **Non-convex Extensions**
a) For non-convex $f$, show that $f^{**} \leq f$ always
b) Give an example where $f^{**} < f$ strictly
c) Interpret this geometrically: what does $f^{**}$ represent for non-convex $f$?

---

## Further Reading

1. **Rockafellar, R.T.** *Convex Analysis*, Chapters 12, 23-26
2. **Borwein, J.M. & Lewis, A.S.** *Convex Analysis and Nonlinear Optimization*, Chapters 2-4
3. **Bauschke, H.H. & Combettes, P.L.** *Convex Analysis and Monotone Operator Theory in Hilbert Spaces*, Chapters 13-16

---

## Preparation for Next Lecture

**Coming Up: Fenchel Duality Theorem**

Building on today's foundation, we'll develop:

1. **Fenchel Duality Theorem:** The general duality framework using conjugates
2. **Constraint Qualifications:** When strong duality holds for Fenchel duality
3. **Applications:** How this unifies Lagrangian duality, LP duality, and more
4. **Algorithms:** Primal-dual methods based on Fenchel duality

**Key Questions:**
- How does Fenchel duality generalize everything we've learned?
- What are the constraint qualifications for strong Fenchel duality?
- How do we solve optimization problems using Fenchel duality?

**Next Time:** We'll see the complete picture of how conjugate functions provide the ultimate foundation for all duality theory in optimization!
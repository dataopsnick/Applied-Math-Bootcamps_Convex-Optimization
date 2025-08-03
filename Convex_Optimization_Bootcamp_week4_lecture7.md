# Duality in Optimization: A Deep Dive
## Week 4, Lecture 7: Fenchel Duality Theory

### Learning Objectives
By the end of this lecture, students will be able to:
1. State and apply the Fenchel duality theorem
2. Understand how Fenchel duality generalizes Lagrangian duality
3. Derive dual problems using conjugate functions
4. Apply constraint qualifications for strong Fenchel duality
5. Connect Fenchel duality to perturbation theory and sensitivity analysis
6. Solve optimization problems using Fenchel duality methods

---

## 1. The Ultimate Generalization: Why Fenchel Duality?

### 1.1 Limitations of Previous Approaches

**Lagrangian Duality** (Weeks 1-2): Great for constrained optimization
$$\min f(x) \text{ s.t. } g_i(x) \leq 0, h_j(x) = 0$$

**Limitations:**
1. **Format dependence:** Requires explicit constraint format
2. **Artificial constraints:** Sometimes we force problems into this format
3. **Limited scope:** What about $\min_x \{f(x) + g(Ax) + h(Bx)\}$?

### 1.2 The Fenchel Framework

**Key Insight:** Many optimization problems can be written as:
$$\inf_{x \in X} \{f(x) + g(Lx)\}$$

where:
- $f: X \to \mathbb{R} \cup \{+\infty\}$ and $g: Y \to \mathbb{R} \cup \{+\infty\}$ are convex
- $L: X \to Y$ is a linear operator
- $X, Y$ are Banach spaces (often just $\mathbb{R}^n, \mathbb{R}^m$)

**Examples:**
1. **Unconstrained:** $f(x) + 0 \cdot x$ (take $g \equiv 0$, $L = 0$)
2. **Constrained:** $f(x) + I_C(x)$ (take $g = I_C$, $L = \text{identity}$)
3. **Composite:** $f(x) + g(Ax)$ (exactly this format!)
4. **Regularized:** $\|Ax - b\|^2 + \lambda\|x\|_1$ (split into $f$ and $g$ parts)

### 1.3 The Power of Conjugate Functions

**From Week 3, Lecture 6:** We learned that every convex function $h$ has a "natural dual" $h^*$.

**Fenchel's Insight:** Use conjugate functions to construct duals without explicit Lagrangian formulation!

**Preview:** The dual problem will be:
$$\sup_{y^* \in Y^*} \{-f^*(-L^* y^*) - g^*(y^*)\}$$

where $L^*$ is the adjoint of $L$.

---

## 2. The Fenchel Duality Theorem

### 2.1 Problem Setup

**Primal Problem:**
$$p = \inf_{x \in X} \{f(x) + g(Lx)\} \tag{P}$$

**Dual Problem:**
$$d = \sup_{y^* \in Y^*} \{-f^*(-L^* y^*) - g^*(y^*)\} \tag{D}$$

where:
- $f: X \to \mathbb{R} \cup \{+\infty\}$, $g: Y \to \mathbb{R} \cup \{+\infty\}$ are convex
- $L: X \to Y$ is continuous linear
- $L^*: Y^* \to X^*$ is the adjoint: $\langle Lx, y^* \rangle = \langle x, L^* y^* \rangle$

### 2.2 The Main Theorem

**Theorem 2.1 (Fenchel Duality Theorem):** We always have **weak duality**: $d \leq p$.

If a **constraint qualification** holds, then we have **strong duality**: $d = p$, and the supremum in (D) is attained.

### 2.3 Proof of Weak Duality

For any $x \in X$ and $y^* \in Y^*$:

$$\begin{align}
f(x) + g(Lx) &\geq f(x) + \langle y^*, Lx \rangle - g^*(y^*) \tag{Fenchel-Young}\\
&= f(x) + \langle L^* y^*, x \rangle - g^*(y^*) \tag{adjoint property}\\
&\geq -f^*(-L^* y^*) - g^*(y^*) \tag{Fenchel-Young again}
\end{align}$$

Taking $\inf$ over $x$ on the left and $\sup$ over $y^*$ on the right:
$$p = \inf_x \{f(x) + g(Lx)\} \geq \sup_{y^*} \{-f^*(-L^* y^*) - g^*(y^*)\} = d$$

**Remark:** This proof is remarkably clean compared to Lagrangian duality proofs!

### 2.4 Constraint Qualifications for Strong Duality

**Theorem 2.2 (Strong Duality Conditions):** Strong duality $d = p$ holds if any of the following holds:

1. **Slater-type condition:** $0 \in \text{core}(\text{dom } g - L(\text{dom } f))$
   
2. **Continuity condition:** $L(\text{dom } f) \cap \text{cont}(g) \neq \emptyset$
   
3. **Finite-dimensional + interior:** $X, Y$ finite-dimensional and $0 \in \text{int}(\text{dom } g - L(\text{dom } f))$

**Most Practical:** Condition 3 is often easiest to verify.

---

## 3. Examples: Recovering Classical Duality

### 3.1 Linear Programming

**Primal LP:**
$$\min \{c^T x : Ax = b, x \geq 0\}$$

**Fenchel Formulation:** 
- $f(x) = c^T x + I_{\mathbb{R}_+^n}(x)$ (linear + non-negativity)
- $g(y) = I_{\{b\}}(y)$ (equality constraint)
- $L = A$

**Computing the dual:**
- $f^*(z) = (c^T x + I_{\mathbb{R}_+^n}(x))^*(z) = I_{\mathbb{R}_-^n}(z - c)$ (if $z - c \leq 0$, else $+\infty$)
- $g^*(y^*) = I_{\{b\}}^*(y^*) = b^T y^*$ (support function of singleton)
- $L^* = A^T$

**Dual Problem:**
$$\max_{y^*} \{-I_{\mathbb{R}_-^n}(-A^T y^* - c) - b^T y^*\}$$

This is feasible only when $-A^T y^* - c \leq 0$, i.e., $A^T y^* \geq -c$.

**Standard Form:** $\max \{-b^T y^* : A^T y^* \geq -c\} = \max \{b^T \nu : A^T \nu \leq c\}$

This is exactly the **standard LP dual**!

### 3.2 Quadratic Programming

**Problem:**
$$\min \left\{\frac{1}{2}x^T Q x + c^T x : Ax = b\right\}$$

where $Q \succeq 0$.

**Fenchel Formulation:**
- $f(x) = \frac{1}{2}x^T Q x + c^T x$
- $g(y) = I_{\{b\}}(y)$  
- $L = A$

**Computing Conjugates:**
- $f^*(z) = \frac{1}{2}(z-c)^T Q^{\dagger} (z-c) + \text{const}$ (where $Q^{\dagger}$ is pseudoinverse)
- $g^*(y^*) = b^T y^*$

**Dual Problem:** After simplification:
$$\max_{y^*} \left\{-\frac{1}{2}(A^T y^* + c)^T Q^{\dagger} (A^T y^* + c) + b^T y^*\right\}$$

When $Q \succ 0$, this gives the same dual as Lagrangian methods!

### 3.3 Constrained Optimization (General)

**Problem:**
$$\min \{f(x) : g_i(x) \leq 0, i = 1, \ldots, m\}$$

**Fenchel Formulation:**
- Split as $f(x) + G(g_1(x), \ldots, g_m(x))$ where $G(u) = I_{\mathbb{R}_-^m}(u)$
- $L x = (g_1(x), \ldots, g_m(x))$

**Dual:** Involves $G^*(y^*) = I_{\mathbb{R}_+^m}(y^*)$ (support function of $\mathbb{R}_-^m$)

**Result:** Recovers exactly the Lagrangian dual!

**Key Insight:** Fenchel duality **unifies all classical duality theories**.

---

## 4. Perturbation Theory and Sensitivity

### 4.1 The Perturbation Function

Consider the **perturbed problem:**
$$p(u) = \inf_{x \in X} \{f(x) + g(Lx - u)\}$$

The original problem is $p = p(0)$.

**Key Properties:**
1. $p(u)$ is convex in $u$ (even if $f, g$ are not!)
2. Supporting hyperplanes to $\text{epi}(p)$ give dual information
3. $p^*(y^*) = -d$ where $d$ is the Fenchel dual value

### 4.2 Sensitivity Interpretation

**Theorem 4.1:** If strong duality holds and $y^*$ is dual optimal, then:
$$\frac{\partial p}{\partial u}\bigg|_{u=0} = y^*$$

**Economic Interpretation:** $y^*$ gives the **marginal value** of perturbing the constraint $Lx = 0$.

**Example:** For $\min \{f(x) : g(x) \leq u\}$, if the dual optimal is $\lambda^*$, then $\frac{\partial p}{\partial u} = -\lambda^*$.

This matches our Lagrangian interpretation!

### 4.3 Connection to Conjugate Functions

**Fundamental Relationship:**
$$p^*(y^*) = \sup_u \{y^{*T} u - p(u)\} = -\inf_u \{p(u) - y^{*T} u\} = -d$$

**Geometric Meaning:** The Fenchel dual value $d$ is the negative of the conjugate of the perturbation function at $y^*$.

---

## 5. Advanced Applications

### 5.1 Machine Learning: Support Vector Machines

**Primal SVM:**
$$\min_{w,b,\xi} \left\{\frac{1}{2}\|w\|^2 + C\sum_{i=1}^n \xi_i : y_i(w^T x_i + b) \geq 1 - \xi_i, \xi_i \geq 0\right\}$$

**Fenchel Reformulation:** Write as $\min \{f(w,b) + g(h(w,b))\}$ where:
- $f(w,b) = \frac{1}{2}\|w\|^2$  
- $g(\xi) = C\sum_{i=1}^n \xi_i + I_{\mathbb{R}_+^n}(\xi)$
- $h(w,b) = (1 - y_1(w^T x_1 + b), \ldots, 1 - y_n(w^T x_n + b))$

**Fenchel Dual:** After computation, this yields the **standard SVM dual**:
$$\max_{\alpha} \left\{\sum_{i=1}^n \alpha_i - \frac{1}{2}\sum_{i,j} \alpha_i \alpha_j y_i y_j x_i^T x_j : 0 \leq \alpha_i \leq C\right\}$$

### 5.2 Signal Processing: Total Variation Denoising

**Problem:** Denoise signal $b$ by solving:
$$\min_x \left\{\frac{1}{2}\|x - b\|^2 + \lambda \|Dx\|_1\right\}$$

where $D$ is the discrete difference operator.

**Fenchel Form:** $f(x) = \frac{1}{2}\|x - b\|^2$, $g(y) = \lambda\|y\|_1$, $L = D$.

**Dual Problem:**
$$\max_z \left\{-\frac{1}{2}\|D^T z - b\|^2 : \|z\|_\infty \leq \lambda\right\}$$

**Algorithm:** Can be solved efficiently using proximal methods!

### 5.3 Portfolio Optimization with Transaction Costs

**Problem:**
$$\min_x \left\{\frac{1}{2}x^T \Sigma x + \sum_{i=1}^n \phi_i(x_i - x_i^0) : \mu^T x \geq r, \mathbf{1}^T x = 1\right\}$$

where $\phi_i$ are transaction cost functions.

**Fenchel Approach:** Split into smooth ($\frac{1}{2}x^T \Sigma x$) and non-smooth ($\sum \phi_i$) parts, handle constraints via conjugates.

**Advantage:** Can handle non-smooth transaction costs naturally.

---

## 6. Computational Methods

### 6.1 Primal-Dual Algorithms

**Chambolle-Pock Algorithm:** For problems $\min_x \{f(x) + g(Lx)\}$:

```
Initialize: x₀, y₀, τ > 0, σ > 0 with στ‖L‖² < 1

For k = 0, 1, 2, ...
  1. y_{k+1} = prox_{σg*}(y_k + σLx̄_k)
  2. x_{k+1} = prox_{τf}(x_k - τL*y_{k+1})  
  3. x̄_{k+1} = x_{k+1} + θ(x_{k+1} - x_k)    [θ ∈ [0,1]]
```

**Convergence:** Under appropriate conditions, $(x_k, y_k) \to (x^*, y^*)$ where $x^*$ is primal optimal and $y^*$ is dual optimal.

### 6.2 Douglas-Rachford Splitting

**For problems:** $\min_x \{f(x) + g(x)\}$ (special case $L = I$)

**Algorithm:**
```
Initialize: z₀

For k = 0, 1, 2, ...
  1. x_k = prox_{γf}(z_k)
  2. y_k = prox_{γg}(2x_k - z_k)  
  3. z_{k+1} = z_k + y_k - x_k
```

**Convergence:** $x_k \to x^*$ where $x^*$ minimizes $f + g$.

### 6.3 ADMM (Alternating Direction Method of Multipliers)

**For problems:** $\min_{x,z} \{f(x) + g(z) : Ax + Bz = c\}$

**Connection to Fenchel:** This is a special case with appropriate splitting.

**Algorithm:**
```
Initialize: x₀, z₀, y₀

For k = 0, 1, 2, ...
  1. x_{k+1} = argmin_x {f(x) + (ρ/2)‖Ax + Bz_k - c + y_k‖²}
  2. z_{k+1} = argmin_z {g(z) + (ρ/2)‖Ax_{k+1} + Bz - c + y_k‖²}
  3. y_{k+1} = y_k + ρ(Ax_{k+1} + Bz_{k+1} - c)
```

---

## 7. Theoretical Advances and Extensions

### 7.1 Convex-Concave Saddle Points

**Problem:** $\min_x \max_y \{f(x,y)\}$ where $f$ is convex in $x$, concave in $y$.

**Fenchel Connection:** Can be reformulated using conjugate functions.

**Modern Applications:** GANs, robust optimization, game theory.

### 7.2 Non-convex Extensions

**Challenge:** Fenchel duality requires convexity.

**Recent Work:** 
- DC (Difference of Convex) programming: $\min \{f(x) - g(x)\}$ where $f, g$ convex
- Proximal methods for non-convex problems
- Stochastic variants

### 7.3 Infinite-Dimensional Cases

**Banach Space Setting:** All theory extends to infinite dimensions.

**Applications:**
- Calculus of variations
- Optimal control
- PDE-constrained optimization

---

## Exercises

### Basic Problems

**Exercise 7.1:** Apply Fenchel duality to:
$$\min_x \left\{\frac{1}{2}\|x\|^2 + \|Ax - b\|_1\right\}$$
a) Identify $f$, $g$, and $L$
b) Compute the conjugates $f^*$ and $g^*$  
c) Write the dual problem explicitly
d) Verify the constraint qualification

**Exercise 7.2:** For the problem:
$$\min_x \{f(x) : x \in C\}$$
where $C$ is convex:
a) Reformulate in Fenchel form
b) Show the dual is $\max_{y} \{-f^*(y) - \sigma_C(y)\}$
c) What is the relationship to Lagrangian duality?

**Exercise 7.3:** Consider:
$$\min_{x \in \mathbb{R}^n} \left\{c^T x + \sum_{i=1}^n \phi_i(x_i)\right\}$$
where each $\phi_i$ is convex. Derive the Fenchel dual.

### Intermediate Problems

**Exercise 7.4:** **Elastic Net Regression**
For the elastic net problem:
$$\min_x \left\{\frac{1}{2}\|Ax - b\|^2 + \lambda_1 \|x\|_1 + \frac{\lambda_2}{2}\|x\|^2\right\}$$
a) Formulate as a Fenchel duality problem
b) Derive the dual problem
c) Design a primal-dual algorithm using proximal operators

**Exercise 7.5:** **Matrix Completion**
Consider the nuclear norm minimization:
$$\min_X \{\|X\|_* : \mathcal{A}(X) = b\}$$
where $\mathcal{A}$ is a linear measurement operator and $\|\cdot\|_*$ is the nuclear norm.
a) Express in Fenchel form
b) What is the conjugate of the nuclear norm?
c) Write the dual problem

**Exercise 7.6:** **Robust Optimization**
For the robust least squares problem:
$$\min_x \max_{\|u\| \leq 1} \|A x + u - b\|^2$$
a) Show this can be written as $\min_x \{f(x) + g(Ax)\}$ for appropriate $f, g$
b) Apply Fenchel duality
c) Compare with the Lagrangian approach

### Theoretical Problems

**Exercise 7.7:** **Constraint Qualification Necessity**
a) Construct an example where the constraint qualification fails and strong duality doesn't hold
b) Show that some form of constraint qualification is necessary for strong duality
c) Compare this to the failure modes in Lagrangian duality

**Exercise 7.8:** **Perturbation Theory**
For $p(u) = \inf_x \{f(x) + g(Lx - u)\}$:
a) Prove that $p$ is convex
b) Show that $p^*(y^*) = \sup_x \{-f^*(-L^* y^*) - g^*(y^*)\}$
c) Derive the sensitivity formula $\frac{\partial p}{\partial u}\big|_{u=0}$ under strong duality

**Exercise 7.9:** **Connection to Lagrangian Duality**
Consider the constrained problem $\min \{f(x) : g(x) \in -K\}$ where $K$ is a convex cone.
a) Formulate this in Fenchel form
b) Show that the Fenchel dual reduces to the Lagrangian dual
c) What is the relationship between constraint qualifications?

**Exercise 7.10:** **Minimax Theorem**
For the saddle point problem $\min_x \max_y \{\langle Ax, y \rangle - f(x) - g^*(y)\}$:
a) Apply Fenchel duality to show $\min_x \max_y = \max_y \min_x$ under appropriate conditions
b) Derive the classical minimax theorem as a special case
c) What is the role of the constraint qualifications?

---

## Further Reading

1. **Rockafellar, R.T.** *Convex Analysis*, Chapter 31
2. **Ekeland, I. & Témam, R.** *Convex Analysis and Variational Problems*, Chapters I-III
3. **Borwein, J.M. & Lewis, A.S.** *Convex Analysis and Nonlinear Optimization*, Chapter 4
4. **Bauschke, H.H. & Combettes, P.L.** *Convex Analysis and Monotone Operator Theory*, Chapter 15

---

## Preparation for Next Lecture

**Coming Up: Wolfe Duality and Advanced Applications**

Building on Fenchel duality, we'll explore:

1. **Wolfe duality:** For non-convex problems with KKT stationarity
2. **Semidefinite programming duality:** Matrix optimization and relaxations  
3. **Conic duality:** General framework for cone-constrained problems
4. **Applications:** Machine learning, signal processing, engineering design

**Key Questions:**
- How do we handle non-convex problems systematically?
- What is the role of matrix optimization in modern applications?
- How do conic programs unify linear, quadratic, and semidefinite programming?

**Next Time:** We'll see how duality theory extends beyond convex optimization to tackle the most challenging modern optimization problems!
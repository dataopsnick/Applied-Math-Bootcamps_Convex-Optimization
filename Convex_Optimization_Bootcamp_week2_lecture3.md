# Duality in Optimization: A Deep Dive
## Week 2, Lecture 3: Introduction to Lagrangian Duality

### Learning Objectives
By the end of this lecture, students will be able to:
1. Construct the dual function and dual problem from the primal Lagrangian
2. Understand and prove the weak duality theorem
3. Compute duality gaps and interpret their meaning
4. Apply duality theory to linear and quadratic programming
5. Recognize the geometric meaning of duality
6. Understand the relationship between KKT conditions and primal-dual optimality

---

## 1. From KKT to Duality: The Natural Progression

### 1.1 Motivation: Why Duality?

Recall our primal problem from Lecture 2:
$$\begin{align}
\text{minimize} \quad & f(x) \tag{P} \\
\text{subject to} \quad & g_i(x) \leq 0, \quad i = 1, \ldots, m \\
& h_j(x) = 0, \quad j = 1, \ldots, p
\end{align}$$

The KKT conditions gave us necessary conditions for optimality. But they also revealed something deeper: **the dual variables $(\lambda, \nu)$ are just as important as the primal variables $x$**.

**Key Questions:**
1. Can we find the "best" lower bound on the optimal value?
2. What optimization problem do the dual variables $(\lambda, \nu)$ solve?
3. When does this lower bound equal the primal optimal value?

### 1.2 The Lagrangian Revisited

The Lagrangian function is:
$$\mathcal{L}(x, \lambda, \nu) = f(x) + \sum_{i=1}^m \lambda_i g_i(x) + \sum_{j=1}^p \nu_j h_j(x)$$

**Key Insight:** For any feasible $x$ and any $\lambda \geq 0$, $\nu$ arbitrary:
$$\mathcal{L}(x, \lambda, \nu) \leq f(x)$$

Why? Because for feasible $x$: $g_i(x) \leq 0$ and $h_j(x) = 0$, so:
$$\mathcal{L}(x, \lambda, \nu) = f(x) + \underbrace{\sum_{i=1}^m \lambda_i g_i(x)}_{\leq 0} + \underbrace{\sum_{j=1}^p \nu_j h_j(x)}_{= 0} \leq f(x)$$

---

## 2. The Dual Function

### 2.1 Definition

**Definition 2.1 (Dual Function):** The **Lagrangian dual function** is:
$$g(\lambda, \nu) = \inf_{x \in \mathbb{R}^n} \mathcal{L}(x, \lambda, \nu)$$

for $\lambda \geq 0$ and $\nu \in \mathbb{R}^p$.

**Properties:**
1. $g(\lambda, \nu)$ is **concave** in $(\lambda, \nu)$ (even if the primal is non-convex!)
2. $g(\lambda, \nu)$ provides a **lower bound** on the optimal value $p^*$

### 2.2 Concavity of the Dual Function

**Theorem 2.1:** $g(\lambda, \nu)$ is concave in $(\lambda, \nu)$.

**Proof:** For any $\lambda^1, \lambda^2 \geq 0$, $\nu^1, \nu^2$, and $\theta \in [0,1]$:

$$\begin{align}
g(\theta\lambda^1 + (1-\theta)\lambda^2, \theta\nu^1 + (1-\theta)\nu^2) &= \inf_x \mathcal{L}(x, \theta\lambda^1 + (1-\theta)\lambda^2, \theta\nu^1 + (1-\theta)\nu^2) \\
&= \inf_x [\theta \mathcal{L}(x, \lambda^1, \nu^1) + (1-\theta) \mathcal{L}(x, \lambda^2, \nu^2)] \\
&\geq \theta \inf_x \mathcal{L}(x, \lambda^1, \nu^1) + (1-\theta) \inf_x \mathcal{L}(x, \lambda^2, \nu^2) \\
&= \theta g(\lambda^1, \nu^1) + (1-\theta) g(\lambda^2, \nu^2)
\end{align}$$

The key step uses the fact that $\inf_x [\alpha f(x) + \beta h(x)] \geq \alpha \inf_x f(x) + \beta \inf_x h(x)$.

**Remark:** This is remarkable! Even for highly non-convex primal problems, the dual function is always concave.

---

## 3. The Dual Problem

### 3.1 Definition

**Definition 3.1 (Lagrangian Dual Problem):** The **dual problem** is:
$$\begin{align}
\text{maximize} \quad & g(\lambda, \nu) \tag{D} \\
\text{subject to} \quad & \lambda \geq 0
\end{align}$$

We call:
- **Primal variables:** $x$
- **Dual variables:** $(\lambda, \nu)$  
- **Primal optimal value:** $p^* = \inf \{f(x) : g_i(x) \leq 0, h_j(x) = 0\}$
- **Dual optimal value:** $d^* = \sup \{g(\lambda, \nu) : \lambda \geq 0\}$

### 3.2 Weak Duality

**Theorem 3.1 (Weak Duality):** We always have $d^* \leq p^*$.

**Proof:** For any feasible $x$ and any $\lambda \geq 0$, $\nu$:
$$g(\lambda, \nu) = \inf_{x'} \mathcal{L}(x', \lambda, \nu) \leq \mathcal{L}(x, \lambda, \nu) \leq f(x)$$

Taking the supremum over $(\lambda, \nu)$ with $\lambda \geq 0$:
$$d^* = \sup_{\lambda \geq 0, \nu} g(\lambda, \nu) \leq f(x)$$

Taking the infimum over feasible $x$:
$$d^* \leq \inf_{\text{feasible } x} f(x) = p^*$$

**Corollary 3.2:** Any dual feasible point gives a lower bound on $p^*$.

### 3.3 The Duality Gap

**Definition 3.2:** The **duality gap** is $p^* - d^* \geq 0$.

- **Zero duality gap** (strong duality): $p^* = d^*$
- **Positive duality gap** (weak duality only): $p^* > d^*$

---

## 4. Examples of Dual Problems

### 4.1 Linear Programming

**Primal Problem:**
$$\begin{align}
\text{minimize} \quad & c^T x \\
\text{subject to} \quad & Ax = b \\
& x \geq 0
\end{align}$$

**Lagrangian:** $\mathcal{L}(x, \lambda, \nu) = c^T x + \nu^T(Ax - b) - \lambda^T x = (c + A^T\nu - \lambda)^T x - \nu^T b$

**Dual Function:**
$$g(\lambda, \nu) = \inf_x \mathcal{L}(x, \lambda, \nu) = \begin{cases}
-\nu^T b & \text{if } c + A^T\nu - \lambda = 0 \\
-\infty & \text{otherwise}
\end{cases}$$

Since we want $g(\lambda, \nu) > -\infty$, we need $\lambda = c + A^T\nu$ with $\lambda \geq 0$.

**Dual Problem:**
$$\begin{align}
\text{maximize} \quad & -b^T \nu \\
\text{subject to} \quad & A^T \nu \leq c
\end{align}$$

This is the **standard form dual** of the LP!

### 4.2 Quadratic Programming

**Primal Problem:**
$$\begin{align}
\text{minimize} \quad & \frac{1}{2}x^T P x + q^T x \\
\text{subject to} \quad & Ax = b \\
& x \geq 0
\end{align}$$

where $P \succeq 0$.

**Lagrangian:** $\mathcal{L}(x, \lambda, \nu) = \frac{1}{2}x^T P x + q^T x + \nu^T(Ax - b) - \lambda^T x$

**Finding the Infimum:** $\nabla_x \mathcal{L} = Px + q + A^T\nu - \lambda = 0$

If $P \succ 0$: $x^* = P^{-1}(\lambda - q - A^T\nu)$

**Dual Function:**
$$g(\lambda, \nu) = -\frac{1}{2}(\lambda - q - A^T\nu)^T P^{-1} (\lambda - q - A^T\nu) - \nu^T b$$

**Dual Problem:**
$$\begin{align}
\text{maximize} \quad & -\frac{1}{2}(\lambda - q - A^T\nu)^T P^{-1} (\lambda - q - A^T\nu) - \nu^T b \\
\text{subject to} \quad & \lambda \geq 0
\end{align}$$

---

## 5. Geometric Interpretation

### 5.1 The Optimal Value Function

Consider the **perturbed primal problem:**
$$p(u, v) = \inf \{f(x) : g_i(x) \leq u_i, h_j(x) = v_j\}$$

The original primal has optimal value $p^* = p(0, 0)$.

**Key Insight:** The dual function is related to the **supporting hyperplanes** of the epigraph of $p(u, v)$.

### 5.2 Supporting Hyperplane Interpretation

**Theorem 5.1:** If $(\lambda^*, \nu^*)$ is dual optimal, then:
$$g(\lambda^*, \nu^*) \leq p(u, v) + (\lambda^*)^T u + (\nu^*)^T v$$

for all $(u, v)$ in the domain of $p$.

This means the dual optimum corresponds to the **best affine lower bound** on the optimal value function.

### 5.3 Lagrangian Saddle Points

**Definition 5.1:** $(x^*, \lambda^*, \nu^*)$ is a **saddle point** of $\mathcal{L}$ if:
$$\mathcal{L}(x^*, \lambda, \nu) \leq \mathcal{L}(x^*, \lambda^*, \nu^*) \leq \mathcal{L}(x, \lambda^*, \nu^*)$$

for all $x$ and all $\lambda \geq 0$, $\nu$.

**Theorem 5.2:** $(x^*, \lambda^*, \nu^*)$ is a saddle point if and only if:
1. $x^*$ solves the primal problem
2. $(\lambda^*, \nu^*)$ solves the dual problem  
3. Strong duality holds: $p^* = d^*$

---

## 6. When is the Duality Gap Zero?

### 6.1 Sufficient Conditions (Preview)

While we'll study this in detail next lecture, here are some key results:

**Slater's Condition:** For convex problems, if there exists $x$ such that:
- $g_i(x) < 0$ for all $i$ (strict inequality)
- $h_j(x) = 0$ for all $j$

then strong duality holds.

**Linear Programming:** Strong duality always holds if both primal and dual are feasible.

### 6.2 Examples of Duality Gaps

**Example 6.1 (Non-convex problem with duality gap):**
$$\begin{align}
\text{minimize} \quad & x^2 \\
\text{subject to} \quad & (x-1)(x-2) \leq 0
\end{align}$$

The constraint is equivalent to $x \in [1,2]$, so $p^* = 1$ (achieved at $x^* = 1$).

**Dual Analysis:**
- $\mathcal{L}(x, \lambda) = x^2 + \lambda(x-1)(x-2) = x^2 + \lambda(x^2 - 3x + 2)$
- $\frac{\partial \mathcal{L}}{\partial x} = 2x + \lambda(2x - 3) = 0 \Rightarrow x = \frac{3\lambda}{2(1+\lambda)}$
- $g(\lambda) = \mathcal{L}\left(\frac{3\lambda}{2(1+\lambda)}, \lambda\right) = \frac{9\lambda^2}{4(1+\lambda)^2} + \lambda\left(\frac{9\lambda^2}{4(1+\lambda)^2} - \frac{9\lambda}{2(1+\lambda)} + 2\right)$

After simplification: $g(\lambda) = 2\lambda - \frac{9\lambda}{4(1+\lambda)}$

**Computing $d^*$:** $\frac{dg}{d\lambda} = 2 - \frac{9}{4(1+\lambda)^2} = 0$ gives $\lambda^* = \frac{1}{2}$.

Then $d^* = g(\frac{1}{2}) = \frac{3}{4} < 1 = p^*$.

**Duality gap:** $p^* - d^* = 1 - \frac{3}{4} = \frac{1}{4} > 0$.

---

## 7. Strong Duality and KKT Conditions

### 7.1 The Connection

**Theorem 7.1:** Suppose strong duality holds and $(x^*, \lambda^*, \nu^*)$ achieve the primal and dual optima respectively. Then $(x^*, \lambda^*, \nu^*)$ satisfy the KKT conditions.

**Proof Sketch:**
1. Strong duality: $f(x^*) = g(\lambda^*, \nu^*)$
2. By definition: $g(\lambda^*, \nu^*) = \inf_x \mathcal{L}(x, \lambda^*, \nu^*) \leq \mathcal{L}(x^*, \lambda^*, \nu^*)$
3. But also: $\mathcal{L}(x^*, \lambda^*, \nu^*) = f(x^*) + (\lambda^*)^T g(x^*) + (\nu^*)^T h(x^*) = f(x^*)$

The last equality uses primal feasibility: $g(x^*) \leq 0$, $h(x^*) = 0$, and complementary slackness must hold for the inequalities to be tight.

### 7.2 The Converse

**Theorem 7.2:** If $(x^*, \lambda^*, \nu^*)$ satisfy KKT conditions and $f$, $g_i$ are convex, $h_j$ are affine, then:
1. $x^*$ is primal optimal
2. $(\lambda^*, \nu^*)$ is dual optimal
3. Strong duality holds

This gives us a **complete characterization**: For convex problems, KKT conditions are equivalent to primal-dual optimality with zero duality gap.

---

## 8. Computational Implications

### 8.1 Complementary Problems

Instead of solving just the primal, we can:
1. **Solve the dual:** Sometimes easier (e.g., fewer constraints)
2. **Solve both simultaneously:** Interior-point methods
3. **Use duality for bounds:** Branch-and-bound algorithms

### 8.2 Sensitivity Analysis via Duality

The dual optimal values $(\lambda^*, \nu^*)$ directly give sensitivity information:
$$\frac{\partial p^*}{\partial u_i} = -\lambda_i^*, \quad \frac{\partial p^*}{\partial v_j} = -\nu_j^*$$

This is computationally valuable for **parametric optimization**.

---

## Exercises

### Basic Problems

**Exercise 3.1:** Find the dual of the linear program:
$$\begin{align}
\text{minimize} \quad & 2x_1 + 3x_2 \\
\text{subject to} \quad & x_1 + x_2 \geq 4 \\
& 2x_1 + x_2 \geq 6 \\
& x_1, x_2 \geq 0
\end{align}$$

**Exercise 3.2:** For the quadratic program:
$$\begin{align}
\text{minimize} \quad & \frac{1}{2}(x_1^2 + x_2^2) \\
\text{subject to} \quad & x_1 + x_2 = 1
\end{align}$$
a) Find the dual function  
b) Solve the dual problem  
c) Verify strong duality

**Exercise 3.3:** Consider:
$$\begin{align}
\text{minimize} \quad & x^2 \\
\text{subject to} \quad & x = 1
\end{align}$$
Show that strong duality holds and find the dual problem.

### Intermediate Problems

**Exercise 3.4:** **Portfolio Optimization Dual**
For the mean-variance portfolio problem:
$$\begin{align}
\text{minimize} \quad & \frac{1}{2}x^T \Sigma x \\
\text{subject to} \quad & \mu^T x \geq r \\
& \mathbf{1}^T x = 1 \\
& x \geq 0
\end{align}$$
a) Derive the dual problem  
b) Interpret the dual variables economically  
c) When might the dual be easier to solve?

**Exercise 3.5:** **Geometric Problem**
Consider finding the distance from origin to the set $\{x : \|Ax - b\|_2 \leq c\}$:
$$\begin{align}
\text{minimize} \quad & \frac{1}{2}\|x\|_2^2 \\
\text{subject to} \quad & \|Ax - b\|_2^2 \leq c^2
\end{align}$$
a) Formulate as a standard optimization problem  
b) Find the dual  
c) Geometric interpretation of the dual variables

**Exercise 3.6:** **Support Vector Machines (Preview)**
The SVM dual will appear in machine learning. For now, consider:
$$\begin{align}
\text{minimize} \quad & \frac{1}{2}\|w\|^2 + C\sum_{i=1}^n \xi_i \\
\text{subject to} \quad & y_i(w^T x_i + b) \geq 1 - \xi_i \\
& \xi_i \geq 0
\end{align}$$
Set up the Lagrangian (dual computation in later exercises).

### Theoretical Problems

**Exercise 3.7:** **Duality Gap Example**
Construct an example of a non-convex optimization problem with a positive duality gap. Compute both $p^*$ and $d^*$ explicitly.

**Exercise 3.8:** **Dual of the Dual**
Show that the dual of the dual problem is the original primal problem (under appropriate convexity assumptions).

**Exercise 3.9:** **Concavity Proof**
Give a detailed proof that $g(\lambda, \nu)$ is concave, including the case where the infimum is not attained.

**Exercise 3.10:** **Saddle Point Characterization**
Prove that $(x^*, \lambda^*, \nu^*)$ is a saddle point of $\mathcal{L}$ if and only if:
a) $x^*$ minimizes $\mathcal{L}(x, \lambda^*, \nu^*)$ over all $x$  
b) $(\lambda^*, \nu^*)$ maximizes $\mathcal{L}(x^*, \lambda, \nu)$ over $\lambda \geq 0$, $\nu$

---

## Further Reading

1. **Boyd, S. & Vandenberghe, L.** *Convex Optimization*, Chapter 5.1-5.3
2. **Bertsekas, D.P.** *Nonlinear Programming*, Chapter 6.1-6.2  
3. **Luenberger, D.G.** *Optimization by Vector Space Methods*, Chapter 11

---

## Preparation for Next Lecture

**Key Questions for Next Time:**
1. When exactly does strong duality hold?
2. What are the precise constraint qualification conditions?
3. How do we verify Slater's condition in practice?
4. What happens when strong duality fails?

**Next Lecture:** We'll dive deep into **strong duality conditions**, constraint qualifications, and the powerful machinery that guarantees zero duality gap in convex optimization.
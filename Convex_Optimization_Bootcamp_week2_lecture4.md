# Duality in Optimization: A Deep Dive
## Week 2, Lecture 4: Strong Duality and Constraint Qualifications

### Learning Objectives
By the end of this lecture, students will be able to:
1. Understand when and why strong duality holds
2. Apply Slater's condition to verify strong duality in convex problems
3. Recognize various constraint qualifications and their hierarchy
4. Construct examples where strong duality fails
5. Use strong duality for algorithm design and economic interpretation
6. Connect constraint qualifications to KKT conditions and dual attainment

---

## 1. The Central Question: When is the Duality Gap Zero?

### 1.1 Motivation

From Lecture 3, we know:
- **Weak duality always holds:** $d^* \leq p^*$
- The **duality gap** is $p^* - d^* \geq 0$
- When the gap is zero, we have **strong duality:** $p^* = d^*$

**Key Questions:**
1. When exactly does strong duality hold?
2. Can we verify this condition practically?
3. What happens computationally when strong duality holds?

### 1.2 The Importance of Strong Duality

**Theorem 1.1:** If strong duality holds and both primal and dual optima are attained, then any primal-dual optimal pair $(x^*, \lambda^*, \nu^*)$ satisfies the KKT conditions.

**Conversely:** If KKT conditions hold for a convex problem, then strong duality holds.

This creates a **unified theory** connecting:
- Optimality conditions (KKT)
- Duality theory (strong duality)
- Computational methods (primal-dual algorithms)

---

## 2. Strong Duality for Convex Problems

### 2.1 The Master Theorem

**Theorem 2.1 (Strong Duality for Convex Problems):** Consider the convex optimization problem:
$$\begin{align}
\text{minimize} \quad & f(x) \tag{P} \\
\text{subject to} \quad & g_i(x) \leq 0, \quad i = 1, \ldots, m \\
& Ax = b
\end{align}$$

where $f, g_i$ are convex and $A x = b$ represents affine equality constraints.

If **Slater's condition** holds, then strong duality holds: $p^* = d^*$.

### 2.2 Slater's Condition

**Definition 2.1 (Slater's Condition):** There exists a point $x \in \text{relint}(\text{dom } f)$ such that:
$$g_i(x) < 0, \quad i = 1, \ldots, m \quad \text{and} \quad Ax = b$$

**Remarks:**
1. **Strict inequality** required for inequality constraints
2. **Equality constraints** must still be satisfied exactly
3. **Relative interior** allows for boundary points of the domain

**Geometric Interpretation:** Slater's condition ensures the feasible region has "non-empty interior" relative to the constraint manifold.

### 2.3 Proof Sketch of Strong Duality

**Key Idea:** Use the **separating hyperplane theorem**.

**Step 1:** Define the set $\mathcal{G} = \{(u, v, t) : g_i(x) \leq u_i, Ax - b = v, f(x) \leq t \text{ for some } x\}$

**Step 2:** Show that $\mathcal{G}$ is convex (follows from convexity of $f, g_i$)

**Step 3:** The point $(0, 0, p^*)$ is on the boundary of $\mathcal{G}$

**Step 4:** By separating hyperplane theorem, there exists $(\lambda^*, \nu^*, \mu^*) \neq 0$ with $\lambda^* \geq 0$, $\mu^* \geq 0$ such that:
$$\lambda^{*T} u + \nu^{*T} v + \mu^* t \geq 0$$
for all $(u, v, t) \in \mathcal{G}$

**Step 5:** Slater's condition ensures $\mu^* > 0$, allowing normalization

**Step 6:** This leads to $d^* \geq p^*$, combined with weak duality gives $d^* = p^*$

---

## 3. Refined Slater's Conditions

### 3.1 When Some Constraints are Linear

**Theorem 3.1 (Refined Slater's Condition):** Consider:
$$\begin{align}
\text{minimize} \quad & f(x) \\
\text{subject to} \quad & g_i(x) \leq 0, \quad i = 1, \ldots, k \\
& a_i^T x \leq b_i, \quad i = k+1, \ldots, m \\
& Ax = b
\end{align}$$

where $f, g_1, \ldots, g_k$ are convex, and $g_{k+1}, \ldots, g_m$ are linear.

Strong duality holds if there exists $x$ such that:
- $g_i(x) < 0$ for $i = 1, \ldots, k$ (strict inequality for nonlinear constraints)
- $a_i^T x \leq b_i$ for $i = k+1, \ldots, m$ (weak inequality OK for linear constraints)
- $Ax = b$

**Practical Importance:** Many real problems have mixed linear/nonlinear constraints.

### 3.2 Linear Programming

**Corollary 3.1:** For linear programs, strong duality holds if both primal and dual are feasible.

**Proof:** Linear constraints don't require strict inequality in Slater's condition.

### 3.3 Quadratic Programming

**Example 3.1:** Consider the QP:
$$\begin{align}
\text{minimize} \quad & \frac{1}{2}x^T P x + q^T x \\
\text{subject to} \quad & Gx \leq h \\
& Ax = b
\end{align}$$

with $P \succeq 0$ (convex).

**Slater's Condition:** Strong duality holds if there exists $x$ with $Gx < h$ and $Ax = b$.

---

## 4. Examples and Counterexamples

### 4.1 Strong Duality Success Story

**Example 4.1:** Consider:
$$\begin{align}
\text{minimize} \quad & x_1^2 + x_2^2 \\
\text{subject to} \quad & x_1 + x_2 \geq 1 \\
& x_1, x_2 \geq 0
\end{align}$$

**Verification of Slater's Condition:**
- Rewrite as: minimize $x_1^2 + x_2^2$ subject to $-x_1 - x_2 \leq -1$, $-x_1 \leq 0$, $-x_2 \leq 0$
- Try $x = (2, 2)$: $-2 - 2 = -4 < -1$ ✓, $-2 < 0$ ✓, $-2 < 0$ ✓
- **Slater's condition satisfied** → **Strong duality holds**

**Dual Analysis:**
$$\mathcal{L}(x, \lambda) = x_1^2 + x_2^2 + \lambda_1(-x_1 - x_2 + 1) + \lambda_2(-x_1) + \lambda_3(-x_2)$$

Stationarity: $\frac{\partial \mathcal{L}}{\partial x_1} = 2x_1 - \lambda_1 - \lambda_2 = 0$, $\frac{\partial \mathcal{L}}{\partial x_2} = 2x_2 - \lambda_1 - \lambda_3 = 0$

The dual function calculation leads to $d^* = p^* = \frac{1}{2}$.

### 4.2 When Slater's Condition Fails

**Example 4.2:** Consider:
$$\begin{align}
\text{minimize} \quad & x \\
\text{subject to} \quad & x^2 \leq 0
\end{align}$$

**Analysis:**
- Constraint $x^2 \leq 0$ implies $x = 0$
- **No point satisfies $x^2 < 0$** → **Slater's condition fails**
- Primal optimum: $p^* = 0$ (at $x^* = 0$)

**Dual Analysis:**
- $\mathcal{L}(x, \lambda) = x + \lambda x^2$
- $\frac{\partial \mathcal{L}}{\partial x} = 1 + 2\lambda x = 0$ gives $x = -\frac{1}{2\lambda}$ (for $\lambda > 0$)
- $g(\lambda) = -\frac{1}{2\lambda} + \lambda \frac{1}{4\lambda^2} = -\frac{1}{4\lambda}$
- $d^* = \sup_{\lambda > 0} g(\lambda) = \sup_{\lambda > 0} \left(-\frac{1}{4\lambda}\right) = 0$

**Conclusion:** Actually strong duality holds here! This shows Slater's condition is **sufficient but not necessary**.

**Example 4.3 (True Duality Gap):** Consider:
$$\begin{align}
\text{minimize} \quad & e^x \\
\text{subject to} \quad & x^2 \leq 0
\end{align}$$

Now we have:
- $p^* = e^0 = 1$
- The same dual analysis gives $d^* = 0$
- **Duality gap:** $p^* - d^* = 1 > 0$

**Why the difference?** The objective function $e^x$ grows too fast compared to $x$.

---

## 5. Constraint Qualifications Beyond Slater

### 5.1 The Hierarchy of Constraint Qualifications

For **non-convex problems**, we need different constraint qualifications:

| **Constraint Qualification** | **Acronym** | **Strength** | **Guarantees** |
|------------------------------|-------------|--------------|----------------|
| **Linear Independence CQ** | **LICQ** | Strongest | KKT necessary |
| **Mangasarian-Fromovitz CQ** | **MFCQ** | Strong | KKT necessary |
| **Constant Rank CQ** | **CRCQ** | Medium | KKT necessary |
| **Quasi-normality CQ** | **QNCQ** | Weak | KKT necessary |
| **Slater's Condition** | **SC** | Convex-specific | Strong duality |

**Relationships:** LICQ ⇒ MFCQ ⇒ CRCQ ⇒ QNCQ

### 5.2 Mangasarian-Fromovitz Constraint Qualification (MFCQ)

**Definition 5.1:** At a feasible point $x^*$, MFCQ holds if:
1. Gradients of equality constraints are linearly independent: $\{\nabla h_j(x^*) : j = 1, \ldots, p\}$ are linearly independent
2. There exists a direction $d$ such that:
   - $\nabla h_j(x^*)^T d = 0$ for all $j$ (tangent to equality constraints)
   - $\nabla g_i(x^*)^T d < 0$ for all $i \in \mathcal{A}(x^*)$ (points into feasible region)

**Geometric Meaning:** There exists a feasible direction that strictly improves all active inequality constraints.

### 5.3 When MFCQ Implies Strong Duality

**Theorem 5.1:** For convex problems, if MFCQ holds at any feasible point, then strong duality holds.

**Proof Idea:** MFCQ implies a generalized Slater's condition through approximation arguments.

---

## 6. Applications of Strong Duality

### 6.1 Primal-Dual Algorithms

When strong duality holds, we can solve primal and dual simultaneously:

**Interior-Point Method Framework:**
```
while not converged:
    1. Take Newton step on primal variables x
    2. Take Newton step on dual variables (λ, ν)  
    3. Maintain complementary slackness approximately
    4. Reduce duality gap to zero
```

### 6.2 Sensitivity Analysis

**Theorem 6.1 (Envelope Theorem):** If strong duality holds and the dual optimum is attained, then:
$$\frac{\partial p^*}{\partial b_i} = \lambda_i^*$$

where $b_i$ is the right-hand side of constraint $i$.

**Economic Interpretation:** $\lambda_i^*$ is the **shadow price** of constraint $i$.

### 6.3 Duality-Based Bounds

**Branch-and-Bound:** Use dual bounds to prune search tree
**Cutting Planes:** Generate cuts that tighten dual bounds
**Lagrangian Relaxation:** Relax "difficult" constraints into objective

---

## 7. Failure of Strong Duality: Pathological Cases

### 7.1 The Fundamental Obstacles

Strong duality can fail due to:
1. **Non-convexity** of the problem
2. **Failure of constraint qualifications**  
3. **Pathological geometry** of the feasible region

### 7.2 A Systematic Counterexample

**Example 7.1:** Consider:
$$\begin{align}
\text{minimize} \quad & x_1 \\
\text{subject to} \quad & x_1^2 + x_2^2 \leq 0 \\
& x_1 \geq 1
\end{align}$$

**Analysis:**
- **Feasible set:** Empty (no point satisfies both constraints)
- **Primal value:** $p^* = +\infty$ (infeasible)
- **Dual analysis:** $\mathcal{L}(x, \lambda, \mu) = x_1 + \lambda(x_1^2 + x_2^2) - \mu(x_1 - 1)$

For $\lambda > 0$: The Lagrangian is unbounded below in $x_2$, so $g(\lambda, \mu) = -\infty$ unless we're careful.

For $\lambda = 0$: $\mathcal{L}(x, 0, \mu) = x_1 - \mu(x_1 - 1) = (1-\mu)x_1 + \mu$
- If $\mu < 1$: $g(0, \mu) = -\infty$  
- If $\mu > 1$: $g(0, \mu) = +\infty$
- If $\mu = 1$: $g(0, 1) = 1$

**Dual value:** $d^* = 1 < +\infty = p^*$

### 7.3 Non-convex Example with Finite Gap

**Example 7.2 (Modified from Lecture 3):** 
$$\begin{align}
\text{minimize} \quad & x^2 \\
\text{subject to} \quad & (x-1)(x-2) \leq 0
\end{align}$$

We computed: $p^* = 1$, $d^* = \frac{3}{4}$, gap = $\frac{1}{4}$.

**Why does strong duality fail?**
- Problem is convex in $x$
- Constraint $(x-1)(x-2) \leq 0$ defines $x \in [1,2]$
- **But the constraint function $g(x) = (x-1)(x-2)$ is not convex!**

The constraint function has the wrong curvature, violating our convex optimization framework.

---

## 8. Practical Verification of Constraint Qualifications

### 8.1 Checking Slater's Condition

**Algorithm for Slater's Condition:**
```
Given: convex problem with constraints g_i(x) ≤ 0, Ax = b

1. Solve the auxiliary problem:
   minimize   s
   subject to g_i(x) ≤ s for all i
              Ax = b
              
2. If optimal value s* < 0, then Slater's condition holds
3. If s* ≥ 0, then Slater's condition fails
```

### 8.2 Checking LICQ

At a candidate point $x^*$:
```
1. Compute gradients ∇g_i(x*) for all active constraints
2. Compute gradients ∇h_j(x*) for all equality constraints  
3. Form matrix A = [∇g_i(x*) : i ∈ A(x*), ∇h_j(x*) : j ∈ {1,...,p}]
4. Check if rank(A) = number of columns
5. If yes: LICQ holds. If no: LICQ fails.
```

### 8.3 Checking MFCQ

More complex, but can be formulated as:
```
Given: point x* and active constraints

Solve: find d such that
       ∇h_j(x*)^T d = 0 for all j
       ∇g_i(x*)^T d < 0 for all i ∈ A(x*)
       
If feasible solution exists: MFCQ holds
If infeasible: MFCQ fails
```

---

## Exercises

### Basic Problems

**Exercise 4.1:** For each problem, determine if Slater's condition holds:

a) minimize $x^2 + y^2$ subject to $x + y \geq 1$, $x \geq 0$, $y \geq 0$

b) minimize $x^2$ subject to $x^3 \leq 0$

c) minimize $e^x + e^y$ subject to $x + y \leq 1$, $x \geq 0$, $y \geq 0$

**Exercise 4.2:** Consider the quadratic program:
$$\begin{align}
\text{minimize} \quad & \frac{1}{2}x^T P x + q^T x \\
\text{subject to} \quad & Ax \leq b
\end{align}$$

where $P \succ 0$. Show that strong duality holds if the problem is feasible.

**Exercise 4.3:** Verify strong duality for:
$$\begin{align}
\text{minimize} \quad & -\log(x) - \log(y) \\
\text{subject to} \quad & x + y \leq 1 \\
& x, y > 0
\end{align}$$

### Intermediate Problems

**Exercise 4.4:** **Portfolio Optimization**
For the portfolio problem:
$$\begin{align}
\text{minimize} \quad & \frac{1}{2}x^T \Sigma x \\
\text{subject to} \quad & \mu^T x \geq r \\
& \mathbf{1}^T x = 1 \\
& x \geq 0
\end{align}$$

a) When does Slater's condition hold?  
b) What if we require $x_i \geq 0.01$ instead of $x_i \geq 0$?  
c) Economic interpretation when strong duality holds?

**Exercise 4.5:** **Geometric Optimization**
Consider finding the largest ellipse inscribed in a polytope:
$$\begin{align}
\text{maximize} \quad & \log \det(P) \\
\text{subject to} \quad & \|P a_i\|_2 + a_i^T x \leq b_i, \quad i = 1, \ldots, m \\
& P \succ 0
\end{align}$$

Show this satisfies Slater's condition when the polytope has non-empty interior.

**Exercise 4.6:** **SVM Strong Duality**
For the support vector machine:
$$\begin{align}
\text{minimize} \quad & \frac{1}{2}\|w\|^2 + C\sum_{i=1}^n \xi_i \\
\text{subject to} \quad & y_i(w^T x_i + b) \geq 1 - \xi_i \\
& \xi_i \geq 0
\end{align}$$

Verify Slater's condition and conclude strong duality holds.

### Theoretical Problems

**Exercise 4.7:** **Necessity of Constraint Qualifications**
Construct an example where:
a) The problem is convex
b) Strong duality fails  
c) No standard constraint qualification holds

**Exercise 4.8:** **LICQ vs MFCQ**
Give an example where MFCQ holds but LICQ fails. Show that KKT conditions still provide necessary conditions for optimality.

**Exercise 4.9:** **Slater's Condition Variations**
Prove that for the problem:
$$\begin{align}
\text{minimize} \quad & f(x) \\
\text{subject to} \quad & g_i(x) \leq 0, \quad i = 1, \ldots, k \\
& h_j(x) = 0, \quad j = 1, \ldots, p
\end{align}$$

strong duality holds if there exists $x$ such that $g_i(x) < 0$ for all $i$ and $h_j(x) = 0$ for all $j$, and $f, g_i$ are convex, $h_j$ are affine.

**Exercise 4.10:** **Dual Attainment**
Show that if strong duality holds for a convex problem and the primal optimum is finite, then the dual optimum is attained (i.e., there exists $(\lambda^*, \nu^*)$ such that $d^* = g(\lambda^*, \nu^*)$).

---

## Further Reading

1. **Boyd, S. & Vandenberghe, L.** *Convex Optimization*, Chapter 5.4-5.6
2. **Rockafellar, R.T.** *Convex Analysis*, Chapters 28-31
3. **Bertsekas, D.P.** *Nonlinear Programming*, Chapter 6.3-6.4

---

## Preparation for Next Lecture

**Looking Ahead to Week 3:**
We'll transition from Lagrangian duality to the more general **Fenchel duality** framework, which requires:

1. **Convex analysis foundations:** convex sets, convex functions, subdifferentials
2. **Conjugate functions:** the Fenchel-Legendre transform
3. **Separation theorems:** supporting hyperplanes and their duality implications

**Key Questions:**
- How does Lagrangian duality fit into the broader convex analysis framework?
- What is the "natural" dual of a convex function?
- How do we handle problems that don't fit the standard constrained optimization format?

**Next Time:** We'll start building the convex analysis toolkit needed for Fenchel duality theory.
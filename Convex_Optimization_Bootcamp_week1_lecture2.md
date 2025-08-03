# Duality in Optimization: A Deep Dive
## Week 1, Lecture 2: Inequality Constraints and KKT Conditions

### Learning Objectives
By the end of this lecture, students will be able to:
1. Understand the geometric meaning of inequality constraints
2. Derive and apply the Karush-Kuhn-Tucker (KKT) conditions
3. Understand complementary slackness and its implications
4. Classify constraints as active or inactive
5. Solve optimization problems with both equality and inequality constraints
6. Recognize the connection between KKT conditions and duality theory

---

## 1. From Equality to Inequality Constraints

### 1.1 Motivation

Many practical optimization problems involve inequality constraints:

**Example 2.1 (Production Planning):** Maximize profit $P(x_1, x_2) = 3x_1 + 2x_2$ subject to:
- Resource constraint: $x_1^2 + x_2^2 \leq 100$
- Non-negativity: $x_1, x_2 \geq 0$

**Example 2.2 (Portfolio Optimization):** Minimize risk $\frac{1}{2}x^T\Sigma x$ subject to:
- Return requirement: $\mu^T x \geq r_{\min}$
- Budget constraint: $\mathbf{1}^T x = 1$
- Long-only: $x \geq 0$

### 1.2 The General Problem

Consider the nonlinear programming problem:
$$\begin{align}
\text{minimize} \quad & f(x) \\
\text{subject to} \quad & g_i(x) \leq 0, \quad i = 1, \ldots, m \\
& h_j(x) = 0, \quad j = 1, \ldots, p
\end{align}$$

where $f: \mathbb{R}^n \to \mathbb{R}$, $g_i: \mathbb{R}^n \to \mathbb{R}$, and $h_j: \mathbb{R}^n \to \mathbb{R}$ are $C^1$ functions.

**Key Challenge:** Unlike equality constraints, inequality constraints may or may not be "active" at the optimum.

---

## 2. Active and Inactive Constraints

### 2.1 Definitions

**Definition 2.1:** Given a feasible point $x^*$, we say:
- Constraint $g_i(x) \leq 0$ is **active** at $x^*$ if $g_i(x^*) = 0$
- Constraint $g_i(x) \leq 0$ is **inactive** at $x^*$ if $g_i(x^*) < 0$

**Active Set:** $\mathcal{A}(x^*) = \{i : g_i(x^*) = 0\}$

### 2.2 Geometric Intuition

**Key Insight:** Only active constraints affect the local geometry at $x^*$.

- **Inactive constraints:** Don't restrict local movement - we can move slightly in any direction without violating them
- **Active constraints:** Form a "boundary" that restricts feasible directions

**Example 2.3:** Consider $x_1, x_2 \geq 0$ with optimum at $(2, 0)$:
- Constraint $x_1 \geq 0$ is inactive (since $x_1^* = 2 > 0$)
- Constraint $x_2 \geq 0$ is active (since $x_2^* = 0$)

---

## 3. The KKT Conditions

### 3.1 Derivation via Active Set Strategy

**Idea:** At the optimum $x^*$, treat active inequalities as equalities and ignore inactive ones.

If we knew $\mathcal{A}(x^*)$, we could solve the equality-constrained problem:
$$\begin{align}
\text{minimize} \quad & f(x) \\
\text{subject to} \quad & g_i(x) = 0, \quad i \in \mathcal{A}(x^*) \\
& h_j(x) = 0, \quad j = 1, \ldots, p
\end{align}$$

Using Lagrange multipliers:
$$\nabla f(x^*) + \sum_{i \in \mathcal{A}(x^*)} \lambda_i \nabla g_i(x^*) + \sum_{j=1}^p \nu_j \nabla h_j(x^*) = 0$$

### 3.2 The Sign Condition

**Critical Observation:** For a minimization problem, we need $\lambda_i \geq 0$ for active inequality constraints.

**Geometric Reasoning:** 
- $\nabla g_i(x^*)$ points in the direction of increasing $g_i$
- For constraint $g_i(x) \leq 0$, this points "outward" from the feasible region
- To minimize $f$, we want $\nabla f(x^*)$ to point "into" the feasible region
- This requires $\lambda_i \geq 0$ in the equation $\nabla f + \lambda_i \nabla g_i = 0$

### 3.3 Complementary Slackness

**Key Insight:** We can unify active and inactive constraints by requiring:
$$\lambda_i g_i(x^*) = 0 \quad \text{for all } i$$

This means:
- If $g_i(x^*) < 0$ (inactive), then $\lambda_i = 0$
- If $\lambda_i > 0$, then $g_i(x^*) = 0$ (active)

### 3.4 The Complete KKT Conditions

**Theorem 3.1 (Karush-Kuhn-Tucker Necessary Conditions):** Let $x^*$ be a local minimum of problem (1) and assume a constraint qualification holds. Then there exist multipliers $\lambda^* \in \mathbb{R}^m$ and $\nu^* \in \mathbb{R}^p$ such that:

**Stationarity:**
$$\nabla f(x^*) + \sum_{i=1}^m \lambda_i^* \nabla g_i(x^*) + \sum_{j=1}^p \nu_j^* \nabla h_j(x^*) = 0$$

**Primal Feasibility:**
$$g_i(x^*) \leq 0, \quad i = 1, \ldots, m$$
$$h_j(x^*) = 0, \quad j = 1, \ldots, p$$

**Dual Feasibility:**
$$\lambda_i^* \geq 0, \quad i = 1, \ldots, m$$

**Complementary Slackness:**
$$\lambda_i^* g_i(x^*) = 0, \quad i = 1, \ldots, m$$

---

## 4. The Lagrangian for Inequality Constraints

The **Lagrangian** for problem (1) is:
$\mathcal{L}(x, \lambda, \nu) = f(x) + \sum_{i=1}^m \lambda_i g_i(x) + \sum_{j=1}^p \nu_j h_j(x)$

**Note on Notation:** We use $\lambda_i$ for inequality constraint multipliers and $\nu_j$ for equality constraint multipliers. Some literature uses $\mu_i$ and $\lambda_j$ respectively - both conventions are standard.

The KKT conditions can be written compactly as:
$\begin{align}
\nabla_x \mathcal{L}(x^*, \lambda^*, \nu^*) &= 0 \\
g_i(x^*) &\leq 0, \quad i = 1, \ldots, m \\
h_j(x^*) &= 0, \quad j = 1, \ldots, p \\
\lambda_i^* &\geq 0, \quad i = 1, \ldots, m \\
\lambda_i^* g_i(x^*) &= 0, \quad i = 1, \ldots, m
\end{align}$

---

## 5. Constraint Qualifications

The KKT conditions require a **constraint qualification** to hold. Here are the most important ones:

| **Constraint Qualification** | **Acronym** | **Statement** |
|------------------------------|-------------|---------------|
| **Linear Constraint Qualification** | **LCQ** | If $g_i$ and $h_j$ are affine functions, no other condition is needed |
| **Linear Independence Constraint Qualification** | **LICQ** | The gradients of active inequality constraints and equality constraints are linearly independent at $x^*$ |
| **Mangasarian-Fromovitz Constraint Qualification** | **MFCQ** | The gradients of equality constraints are linearly independent at $x^*$ and there exists $d \in \mathbb{R}^n$ such that $\nabla g_i(x^*)^T d < 0$ for all active inequalities and $\nabla h_j(x^*)^T d = 0$ for all equalities |
| **Slater's Condition** | **SC** | For convex problems, there exists $\tilde{x}$ such that $h_j(\tilde{x}) = 0$ and $g_i(\tilde{x}) < 0$ for all $i$ |

**Hierarchy:** The following implications hold:
$\text{LICQ} \Rightarrow \text{MFCQ} \Rightarrow \text{Weaker Conditions}$

In practice, LICQ is most commonly used, while Slater's condition is crucial for convex optimization and duality theory.

**Example 5.1 (Constraint Qualification Failure):** Consider minimizing $f(x,y) = x$ subject to $g(x,y) = y^2 - x^3 \leq 0$.

At $(0,0)$: $\nabla g(0,0) = (-3x^2, 2y)|_{(0,0)} = (0,0)$, violating LICQ.
The point $(0,0)$ is optimal, but no KKT multiplier $\lambda \geq 0$ satisfies $\nabla f + \lambda \nabla g = 0$ since $(1,0) + \lambda(0,0) = (1,0) \neq (0,0)$.

---

## 6. Worked Examples

### Example 6.1: Simple Quadratic with Bound Constraints

**Problem:** Minimize $f(x,y) = x^2 + y^2$ subject to $x + y \geq 1$ and $x, y \geq 0$.

**Solution:**
1. Rewrite in standard form: minimize $x^2 + y^2$ subject to:
   - $g_1(x,y) = 1 - x - y \leq 0$
   - $g_2(x,y) = -x \leq 0$  
   - $g_3(x,y) = -y \leq 0$

2. Lagrangian: $\mathcal{L}(x,y,\lambda) = x^2 + y^2 + \lambda_1(1-x-y) + \lambda_2(-x) + \lambda_3(-y)$

3. KKT conditions:
   $$\frac{\partial \mathcal{L}}{\partial x} = 2x - \lambda_1 - \lambda_2 = 0$$
   $$\frac{\partial \mathcal{L}}{\partial y} = 2y - \lambda_1 - \lambda_3 = 0$$
   
   With complementary slackness:
   $$\lambda_1(1-x-y) = 0, \quad \lambda_2 x = 0, \quad \lambda_3 y = 0$$

4. **Case Analysis:**
   
   **Case 1:** Interior solution ($x,y > 0$, so $\lambda_2 = \lambda_3 = 0$)
   - From stationarity: $2x = \lambda_1$ and $2y = \lambda_1$, so $x = y$
   - If $x + y > 1$, then $\lambda_1 = 0$, giving $x = y = 0$ (contradiction)
   - If $x + y = 1$, then $x = y = \frac{1}{2}$ and $\lambda_1 = 1$

   **Case 2:** Boundary solutions (check $x = 0$ or $y = 0$)
   
5. **Verification:** The point $(\frac{1}{2}, \frac{1}{2})$ with $\lambda_1^* = 1, \lambda_2^* = \lambda_3^* = 0$ satisfies all KKT conditions.

### Example 6.2: Constrained Quadratic Programming

**Problem:** Minimize $f(x_1, x_2) = \frac{1}{2}(x_1^2 + x_2^2) - x_1$ subject to $x_1 + x_2 \leq 1$ and $x_1, x_2 \geq 0$.

**Solution:**
1. Standard form: minimize $\frac{1}{2}(x_1^2 + x_2^2) - x_1$ subject to:
   - $g_1(x) = x_1 + x_2 - 1 \leq 0$
   - $g_2(x) = -x_1 \leq 0$
   - $g_3(x) = -x_2 \leq 0$

2. KKT stationarity conditions: $\nabla f(x^*) + \sum_{i=1}^3 \lambda_i^* \nabla g_i(x^*) = 0$
   
   Since $\nabla f = (x_1 - 1, x_2)$, $\nabla g_1 = (1,1)$, $\nabla g_2 = (-1,0)$, $\nabla g_3 = (0,-1)$:
   $x_1 - 1 + \lambda_1 - \lambda_2 = 0$
   $x_2 + \lambda_1 - \lambda_3 = 0$

3. **Analysis by Cases:**
   
   The unconstrained minimum occurs at $\nabla f = 0$, giving $(1, 0)$.
   
   **Feasibility Check:** $1 + 0 = 1 \leq 1$ ✓, $1 \geq 0$ ✓, $0 \geq 0$ ✓
   
   At $(1,0)$:
   - $g_1(1,0) = 0$ (active: constraint $x_1 + x_2 \leq 1$ is tight)
   - $g_2(1,0) = -1 < 0$ (inactive)  
   - $g_3(1,0) = 0$ (active: constraint $x_2 \geq 0$ is tight)

4. **KKT Verification:** 
   From complementary slackness: $\lambda_2 = 0$ (since $g_2 < 0$)
   
   From stationarity at $(1,0)$:
   - $1 - 1 + \lambda_1 - 0 = 0 \Rightarrow \lambda_1 = 0$
   - $0 + \lambda_1 - \lambda_3 = 0 \Rightarrow \lambda_3 = 0$
   
   **Check:** All conditions satisfied with $\lambda_1^* = \lambda_2^* = \lambda_3^* = 0$.

The optimal solution is $(x_1^*, x_2^*) = (1, 0)$ with objective value $-\frac{1}{2}$.

**Economic Interpretation:** The optimal point lies at the intersection of two constraints (budget and non-negativity), with all multipliers zero, indicating the constraints are "just binding" without creating additional shadow value.

---

## 7. Connection to Duality Theory

The KKT conditions reveal the fundamental structure that leads to duality:

### 10.1 The Dual Variables

The Lagrange multipliers $\lambda_i^*$ and $\nu_j^*$ are called **dual variables**. They have important interpretations:

- **Economic interpretation:** Shadow prices of the constraints
- **Sensitivity interpretation:** Rate of change of optimal value w.r.t. constraint parameters
- **Geometric interpretation:** Weights in the representation of $\nabla f(x^*)$

### 10.2 Towards the Dual Problem

Consider the Lagrangian $\mathcal{L}(x, \lambda, \nu)$. The **dual function** is:
$g(\lambda, \nu) = \inf_{x} \mathcal{L}(x, \lambda, \nu)$

**Key Observation:** For any $\lambda \geq 0$ and any $\nu$:
$g(\lambda, \nu) \leq f(x^*)$

This gives us a **lower bound** on the optimal value! This is the foundation of **weak duality**.

### 10.3 The Saddle Point Property

**Theorem 10.1:** If $(x^*, \lambda^*, \nu^*)$ satisfy the KKT conditions for a convex program, then:
$\mathcal{L}(x^*, \lambda, \nu) \leq \mathcal{L}(x^*, \lambda^*, \nu^*) \leq \mathcal{L}(x, \lambda^*, \nu^*)$

for all $x$ feasible and $\lambda \geq 0$, $\nu$ arbitrary. This means $(x^*, \lambda^*, \nu^*)$ is a **saddle point** of the Lagrangian.

### 10.4 Fritz John Conditions

When constraint qualifications fail, we can still obtain necessary conditions by introducing an additional multiplier $\mu_0 \geq 0$:

**Fritz John Conditions:**
$\mu_0 \nabla f(x^*) + \sum_{i=1}^m \lambda_i^* \nabla g_i(x^*) + \sum_{j=1}^p \nu_j^* \nabla h_j(x^*) = 0$

with $(\mu_0, \lambda^*, \nu^*) \neq 0$, $\lambda^* \geq 0$, and complementary slackness.

These conditions always hold at a local optimum (no constraint qualification needed), but they're weaker since $\mu_0$ might be zero, making the condition trivial.

---

## 8. Economic Interpretation and Applications

### 8.1 Shadow Prices and Sensitivity Analysis

The KKT multipliers have profound economic meaning:

**Theorem 8.1 (Envelope Theorem for Constrained Optimization):** Consider the parameterized problem:
$\begin{align}
V(c) = \min_{x} \quad & f(x) \\
\text{subject to} \quad & g_i(x) \leq c_i, \quad i = 1, \ldots, m \\
& h_j(x) = 0, \quad j = 1, \ldots, p
\end{align}$

Then: $\frac{\partial V}{\partial c_i} = \lambda_i^*$ where $\lambda_i^*$ is the optimal KKT multiplier.

**Economic Interpretation:**
- $\lambda_i^*$ = marginal value of relaxing constraint $i$
- $\lambda_i^*$ = "shadow price" of resource $i$
- If $\lambda_i^* = 0$, constraint $i$ is not binding (slack)
- If $\lambda_i^* > 0$, constraint $i$ limits the optimum

### 8.2 Example: Firm Optimization

**Problem:** A firm maximizes sales revenue $R(Q)$ subject to minimum profit $G_{\min}$:
$\begin{align}
\text{maximize} \quad & R(Q) \\
\text{subject to} \quad & R(Q) - C(Q) \geq G_{\min} \\
& Q \geq 0
\end{align}$

Converting to minimization standard form:
$\begin{align}
\text{minimize} \quad & -R(Q) \\
\text{subject to} \quad & G_{\min} - R(Q) + C(Q) \leq 0 \\
& -Q \leq 0
\end{align}$

**KKT Analysis:** The stationarity condition gives:
$-R'(Q) + \lambda \cdot (-R'(Q) + C'(Q)) = 0$

Assuming $Q > 0$ (complementary slackness for $Q \geq 0$):
$R'(Q) = \frac{\lambda}{1+\lambda} C'(Q)$

Since $\lambda \geq 0$, we have $\frac{\lambda}{1+\lambda} < 1$, so:
$\text{Marginal Revenue} < \text{Marginal Cost}$

**Economic Insight:** Revenue-maximizing firms (unlike profit-maximizers) operate where marginal revenue is below marginal cost, provided they meet their minimum profit requirement.

---

## 9. Sufficient Conditions for Optimality

### 8.1 Convex Programming

**Theorem 8.1:** Consider problem (1) where $f$ and $g_i$ are convex, and $h_j$ are affine. If $(x^*, \lambda^*, \nu^*)$ satisfy the KKT conditions, then $x^*$ is a global minimum.

**Proof Sketch:** Use convexity and the KKT conditions to show that for any feasible $x$:
$$f(x) \geq f(x^*) + \nabla f(x^*)^T(x - x^*) = f(x^*)$$

### 8.2 Second-Order Conditions

For non-convex problems, we need second-order conditions involving the bordered Hessian of the Lagrangian.

---

## Exercises

### Basic Problems

**Exercise 2.1:** Solve using KKT conditions:
Minimize $f(x,y) = x^2 + y^2$ subject to $x + 2y \geq 3$ and $x, y \geq 0$.

**Exercise 2.2:** Find the minimum of $f(x) = \frac{1}{2}x^T Q x + c^T x$ subject to $Ax \leq b$ where:
$$Q = \begin{pmatrix} 2 & 0 \\ 0 & 2 \end{pmatrix}, \quad c = \begin{pmatrix} -1 \\ -1 \end{pmatrix}, \quad A = \begin{pmatrix} 1 & 1 \\ -1 & 0 \\ 0 & -1 \end{pmatrix}, \quad b = \begin{pmatrix} 1 \\ 0 \\ 0 \end{pmatrix}$$

**Exercise 2.3:** Consider the problem: minimize $x_1^2 + x_2^2$ subject to $(x_1-1)^2 + x_2^2 \leq 1$. 
a) Solve graphically
b) Verify using KKT conditions
c) What happens to the constraint qualification at different points?

### Intermediate Problems

**Exercise 2.4:** **Portfolio Optimization**
Minimize $\frac{1}{2}x^T \Sigma x$ subject to $\mu^T x = r$, $\mathbf{1}^T x = 1$, $x \geq 0$, where:
$$\Sigma = \begin{pmatrix} 1 & 0.5 \\ 0.5 & 1 \end{pmatrix}, \quad \mu = \begin{pmatrix} 0.1 \\ 0.2 \end{pmatrix}, \quad r = 0.15$$

**Exercise 2.5:** **Geometric Problem**
Find the point in the first quadrant closest to the origin that lies on the curve $xy = 1$.

**Exercise 2.6:** **Resource Allocation**
A company produces two products with profit function $P(x_1, x_2) = 6x_1 + 8x_2 - x_1^2 - x_2^2$. 
The constraints are: $x_1 + x_2 \leq 5$, $2x_1 + x_2 \leq 6$, $x_1, x_2 \geq 0$.
Find the optimal production plan.

### Theoretical Problems

**Exercise 2.7:** **Constraint Qualification Analysis**
Consider minimizing $f(x,y) = x$ subject to $g(x,y) = y^2 - x^3 \leq 0$.
a) Show that LICQ fails at $(0,0)$
b) Show that MFCQ also fails at $(0,0)$  
c) Verify that $(0,0)$ is indeed optimal but KKT conditions cannot be satisfied with $\lambda \geq 0$
d) Show that Fritz John conditions can be satisfied

**Exercise 2.8:** **Second-Order Conditions**
For the quadratic program: minimize $\frac{1}{2}x^T Q x + c^T x$ subject to $Ax = b$, $x \geq 0$:
a) Write the KKT conditions
b) Show that KKT conditions are necessary and sufficient for global optimality when $Q \succeq 0$
c) What happens when $Q$ is indefinite?

**Exercise 2.9:** **Shadow Price Interpretation**
Consider the resource allocation problem: maximize $\sqrt{x_1} + \sqrt{x_2}$ subject to $x_1 + 2x_2 \leq 10$, $x_1, x_2 \geq 0$.
a) Solve using KKT conditions
b) Interpret the optimal multipliers economically
c) Verify the envelope theorem by solving the perturbed problem for budget $10 + \epsilon$

**Exercise 2.10:** **Complementary Slackness in Economics**
A consumer maximizes utility $U(x_1, x_2) = x_1^{0.3} x_2^{0.7}$ subject to budget $p_1 x_1 + p_2 x_2 \leq I$ and $x_1, x_2 \geq 0$.
a) Set up and solve the KKT conditions
b) Under what conditions will the consumer set $x_1 = 0$ or $x_2 = 0$?
c) Interpret the budget constraint multiplier as marginal utility of income

---

## Further Reading

1. **Nocedal, J. & Wright, S.J.** *Numerical Optimization*, Chapter 12
2. **Bazaraa, M.S., Sherali, H.D. & Shetty, C.M.** *Nonlinear Programming*, Chapter 4
3. **Boyd, S. & Vandenberghe, L.** *Convex Optimization*, Chapter 5

---

## Preparation for Next Lecture

**Key Questions to Ponder:**
1. The dual function $g(\lambda, \nu) = \inf_x \mathcal{L}(x, \lambda, \nu)$ gives lower bounds. Can we find the best such bound?
2. What is the relationship between the KKT conditions and this "dual problem"?
3. When is the lower bound tight?

**Next Time:** We'll formalize the transition from KKT conditions to Lagrangian duality, introducing the concepts of weak and strong duality that form the heart of optimization theory.
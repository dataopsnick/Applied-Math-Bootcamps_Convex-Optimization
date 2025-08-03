# Duality in Optimization: A Deep Dive
## Week 4, Lecture 8: Advanced Applications and Modern Connections

### Learning Objectives
By the end of this lecture, students will be able to:
1. Apply Wolfe duality to non-convex optimization problems
2. Understand semidefinite programming duality and its applications
3. Work with conic duality as a unifying framework
4. Apply duality to modern machine learning problems
5. Understand duality in robust optimization and game theory
6. Recognize duality connections in emerging application areas

---

## 1. Beyond Convexity: Wolfe Duality

### 1.1 The Non-Convex Challenge

**Problem:** Classical duality theory requires convexity, but many real problems are non-convex:
- Neural networks (highly non-convex)
- Portfolio optimization with transaction costs
- Engineering design with discrete variables
- Combinatorial optimization

**Question:** Can we extend duality to non-convex problems?

### 1.2 Wolfe Duality Framework

**Consider the non-convex problem:**
$$\begin{align}
\text{minimize} \quad & f(x) \tag{P} \\
\text{subject to} \quad & g_i(x) \leq 0, \quad i = 1, \ldots, m \\
& h_j(x) = 0, \quad j = 1, \ldots, p
\end{align}$$

where $f, g_i, h_j$ are $C^1$ but **not necessarily convex**.

**Wolfe Dual Problem:**
$$\begin{align}
\text{maximize} \quad & f(x) + \sum_{i=1}^m \lambda_i g_i(x) + \sum_{j=1}^p \nu_j h_j(x) \tag{WD}\\
\text{subject to} \quad & \nabla_x f(x) + \sum_{i=1}^m \lambda_i \nabla g_i(x) + \sum_{j=1}^p \nu_j \nabla h_j(x) = 0 \\
& \lambda_i \geq 0, \quad i = 1, \ldots, m
\end{align}$$

**Key Insight:** We enforce the KKT stationarity condition as an explicit constraint!

### 1.3 Properties of Wolfe Duality

**Theorem 1.1 (Weak Duality):** For any feasible point $(x, \lambda, \nu)$ of (WD):
$$f(x) + \sum_{i=1}^m \lambda_i g_i(x) + \sum_{j=1}^p \nu_j h_j(x) \leq p^*$$

**Proof:** If $(x, \lambda, \nu)$ is Wolfe dual feasible and $x^*$ is primal optimal, then from the stationarity condition:
$$\nabla f(x)^T(x^* - x) = -\sum_{i=1}^m \lambda_i \nabla g_i(x)^T(x^* - x) - \sum_{j=1}^p \nu_j \nabla h_j(x)^T(x^* - x)$$

Using this and feasibility of $x^*$, we can show the dual objective is ≤ $f(x^*)$.

**Limitation:** Strong duality generally fails for non-convex problems.

### 1.4 Applications of Wolfe Duality

**Example 1.1 (Quadratically Constrained Quadratic Program):**
$$\begin{align}
\text{minimize} \quad & \frac{1}{2}x^T Q_0 x + c_0^T x \\
\text{subject to} \quad & \frac{1}{2}x^T Q_i x + c_i^T x + d_i \leq 0, \quad i = 1, \ldots, m
\end{align}$$

**Wolfe Dual:**
$$\begin{align}
\text{maximize} \quad & \frac{1}{2}x^T \left(Q_0 + \sum_{i=1}^m \lambda_i Q_i\right) x + \left(c_0 + \sum_{i=1}^m \lambda_i c_i\right)^T x + \sum_{i=1}^m \lambda_i d_i \\
\text{subject to} \quad & \left(Q_0 + \sum_{i=1}^m \lambda_i Q_i\right) x + c_0 + \sum_{i=1}^m \lambda_i c_i = 0 \\
& \lambda_i \geq 0
\end{align}$$

**When is this useful?** Provides bounds for branch-and-bound algorithms.

---

## 2. Semidefinite Programming Duality

### 2.1 The SDP Framework

**Semidefinite Program (SDP):**
$$\begin{align}
\text{minimize} \quad & \langle C, X \rangle = \text{tr}(C^T X) \tag{SDP-P}\\
\text{subject to} \quad & \langle A_i, X \rangle = b_i, \quad i = 1, \ldots, m \\
& X \succeq 0
\end{align}$$

where $X \in \mathbb{S}^n$ (space of $n \times n$ symmetric matrices).

**Dual SDP:**
$$\begin{align}
\text{maximize} \quad & b^T y \tag{SDP-D}\\
\text{subject to} \quad & \sum_{i=1}^m y_i A_i + S = C \\
& S \succeq 0
\end{align}$$

### 2.2 SDP Duality Theory

**Theorem 2.1 (Weak Duality):** $b^T y \leq \langle C, X \rangle$ for any primal-dual feasible pair.

**Proof:** 
$$b^T y = \sum_{i=1}^m y_i \langle A_i, X \rangle = \left\langle \sum_{i=1}^m y_i A_i, X \right\rangle = \langle C - S, X \rangle = \langle C, X \rangle - \langle S, X \rangle$$

Since $S, X \succeq 0$, we have $\langle S, X \rangle \geq 0$, giving the result.

**Theorem 2.2 (Strong Duality):** If the primal is strictly feasible (∃ $X \succ 0$ feasible) or dual is strictly feasible (∃ $S \succ 0$ in dual constraint), then strong duality holds.

**Complementary Slackness:** $SX = 0$ (matrix sense) at optimality.

### 2.3 Applications of SDP Duality

**Example 2.1 (Max-Cut Relaxation):** The max-cut problem:
$$\max \sum_{(i,j) \in E} w_{ij} \frac{(1 - x_i x_j)}{2}$$
over $x_i \in \{-1, +1\}$.

**SDP Relaxation:**
$$\begin{align}
\text{maximize} \quad & \frac{1}{2}\sum_{(i,j) \in E} w_{ij}(1 - X_{ij}) \\
\text{subject to} \quad & X_{ii} = 1, \quad i = 1, \ldots, n \\
& X \succeq 0
\end{align}$$

**Dual Analysis:** Helps understand approximation guarantees (Goemans-Williamson 0.878 approximation).

**Example 2.2 (Matrix Completion):** 
$$\begin{align}
\text{minimize} \quad & \text{rank}(X) \\
\text{subject to} \quad & X_{ij} = M_{ij}, \quad (i,j) \in \Omega
\end{align}$$

**Nuclear Norm Relaxation:**
$$\begin{align}
\text{minimize} \quad & \|X\|_* \\
\text{subject to} \quad & X_{ij} = M_{ij}, \quad (i,j) \in \Omega
\end{align}$$

**Dual:** Involves dual norm $\|\cdot\|_{op}$ (operator norm).

---

## 3. Conic Optimization: The Unifying Framework

### 3.1 General Conic Programs

**Primal Conic Program:**
$$\begin{align}
\text{minimize} \quad & c^T x \tag{CP-P}\\
\text{subject to} \quad & Ax = b \\
& x \in K
\end{align}$$

where $K \subseteq \mathbb{R}^n$ is a **convex cone**.

**Dual Conic Program:**
$$\begin{align}
\text{maximize} \quad & b^T y \tag{CP-D}\\
\text{subject to} \quad & A^T y + s = c \\
& s \in K^*
\end{align}$$

where $K^* = \{s : s^T x \geq 0 \text{ for all } x \in K\}$ is the **dual cone**.

### 3.2 Important Cone Examples

**Linear Programming:** $K = \mathbb{R}_+^n$, $K^* = \mathbb{R}_+^n$ (self-dual)

**Second-Order Cone Programming (SOCP):** 
$$K = \{(x, t) \in \mathbb{R}^{n+1} : \|x\|_2 \leq t\}$$
Also self-dual: $K^* = K$.

**Semidefinite Programming:** $K = \mathbb{S}_+^n$, $K^* = \mathbb{S}_+^n$ (self-dual)

**Exponential Cone:** $K = \{(x, y, z) : y > 0, ye^{x/y} \leq z\} \cup \{(x, 0, z) : x \leq 0, z \geq 0\}$

### 3.3 Unified Duality Theory

**Theorem 3.1 (Conic Duality):** For conic programs:
- **Weak duality:** Always holds
- **Strong duality:** Holds under Slater-type conditions
- **Complementary slackness:** $s^T x = 0$ at optimality

**Power:** LP, QP, SOCP, SDP all fit this framework!

---

## 4. Machine Learning Applications

### 4.1 Deep Learning: Neural Network Duality

**Training Problem:**
$$\min_{\theta} \frac{1}{n}\sum_{i=1}^n \ell(f_\theta(x_i), y_i) + \lambda R(\theta)$$

**Challenges:**
- Highly non-convex
- Classical duality doesn't apply directly
- But dual insights still valuable

**Modern Approaches:**
1. **Convex relaxations:** Inner layer optimization
2. **Lagrangian relaxation:** For constrained variants
3. **Adversarial formulations:** Min-max duality

**Example 4.1 (GANs as Saddle Points):** 
$$\min_G \max_D \mathbb{E}_{x \sim p_{data}}[\log D(x)] + \mathbb{E}_{z \sim p_z}[\log(1 - D(G(z)))]$$

This is a **non-convex saddle point** problem where duality insights guide algorithm design.

### 4.2 Robust Machine Learning

**Robust Training:** Protect against adversarial examples:
$$\min_\theta \max_{\|\delta\| \leq \epsilon} \frac{1}{n}\sum_{i=1}^n \ell(f_\theta(x_i + \delta_i), y_i)$$

**Duality Application:**
- Inner maximization often has tractable dual
- Leads to certificate-based defenses
- Connection to distributionally robust optimization

**Example 4.2 (Adversarial Training with ℓ∞ Attacks):**
$$\max_{\|\delta\|_\infty \leq \epsilon} \ell(f_\theta(x + \delta), y)$$

**Dual formulation** helps compute exact adversarial examples efficiently.

### 4.3 Optimal Transport in ML

**Wasserstein Distance:**
$$W_p(\mu, \nu) = \left(\inf_{\pi \in \Pi(\mu,\nu)} \int \|x - y\|^p d\pi(x,y)\right)^{1/p}$$

**Kantorovich Dual:**
$$W_1(\mu, \nu) = \sup_{f} \int f d\mu - \int f d\nu$$
subject to $|f(x) - f(y)| \leq \|x - y\|$.

**Applications:**
- GANs (Wasserstein GANs)
- Domain adaptation
- Distributionally robust optimization

---

## 5. Engineering and Scientific Computing

### 5.1 Control Theory: Linear Quadratic Regulator

**Continuous-Time LQR:**
$$\min_{u(\cdot)} \int_0^T \left[x(t)^T Q x(t) + u(t)^T R u(t)\right] dt + x(T)^T S x(T)$$
subject to $\dot{x} = Ax + Bu$.

**Hamiltonian Dual:** Using Pontryagin's maximum principle:
$$H(x, u, \lambda) = x^T Q x + u^T R u + \lambda^T(Ax + Bu)$$

**Optimality:** $\frac{\partial H}{\partial u} = 0$ gives $u^* = -\frac{1}{2}R^{-1}B^T\lambda$.

**Modern Extensions:** Model predictive control (MPC) uses duality for real-time optimization.

### 5.2 Signal Processing: Compressed Sensing

**Recovery Problem:**
$$\min_x \|x\|_1 \text{ subject to } Ax = b$$

**Dual Problem:**
$$\max_\nu b^T \nu \text{ subject to } \|A^T \nu\|_\infty \leq 1$$

**Duality Gap Analysis:** Provides certificate of optimality and recovery guarantees.

**Applications:**
- MRI reconstruction
- Radar imaging
- Seismic exploration

### 5.3 Power Systems: Optimal Power Flow

**AC-OPF Problem:** (Simplified)
$$\begin{align}
\min_{p,q,v,\theta} \quad & \sum_i C_i(p_i) \\
\text{subject to} \quad & \text{Power flow equations} \\
& \text{Voltage limits} \\
& \text{Line capacity limits}
\end{align}$$

**SDP Relaxation:** Rank-1 constraint $vv^T = X$ relaxed to $X \succeq 0$.

**Dual Analysis:** Provides lower bounds and guides tightening procedures.

---

## 6. Finance and Economics

### 6.1 Modern Portfolio Theory Extensions

**Multi-Period Portfolio:**
$$\min_{x_t} \sum_{t=1}^T \text{Risk}_t(x_t) + \sum_{t=1}^{T-1} \text{TransactionCost}_t(x_{t+1} - x_t)$$

**Dynamic Programming Dual:** Bellman equation provides value function interpretation.

**Applications:**
- High-frequency trading
- Risk management
- Pension fund optimization

### 6.2 Derivatives Pricing

**Martingale Approach:** Find risk-neutral measure $\mathbb{Q}$:
$$\text{Price} = \mathbb{E}^{\mathbb{Q}}[e^{-rT} \text{Payoff}]$$

**Dual Formulation:** Minimize over all equivalent martingale measures:
$$\inf_{\mathbb{Q} \sim \mathbb{P}} \mathbb{E}^{\mathbb{Q}}[\text{Payoff}]$$

**Modern Applications:**
- Model calibration
- CVA/XVA calculations
- Regulatory capital optimization

### 6.3 Auction Theory and Mechanism Design

**Optimal Auction Design:**
$$\max_{\text{mechanism}} \text{Revenue} - \text{Information Rent}$$

**Dual Approach:** Characterize incentive-compatible mechanisms via revealed preference.

**Applications:**
- Ad auction design (Google, Facebook)
- Spectrum auctions
- Electricity markets

---

## 7. Emerging Applications

### 7.1 Quantum Computing

**Quantum State Optimization:**
$$\min_{\rho} \text{tr}(H\rho) \text{ subject to } \text{tr}(\rho) = 1, \rho \succeq 0$$

**SDP Structure:** Density matrices are positive semidefinite with unit trace.

**Duality Applications:**
- Quantum error correction
- Variational quantum algorithms
- Quantum machine learning

### 7.2 Blockchain and Cryptocurrency

**Mining Optimization:**
$$\max_{\text{strategy}} \text{Expected Reward} - \text{Energy Cost} - \text{Risk Penalty}$$

**Game Theory Dual:** Nash equilibrium characterization in mining games.

**DeFi Applications:**
- Automated market makers
- Yield farming optimization
- Cross-chain arbitrage

### 7.3 Climate and Sustainability

**Carbon Trading:**
$$\min_{\text{allocation}} \text{Abatement Cost} \text{ subject to } \text{Emission Limits}$$

**Dual Interpretation:** Shadow prices give carbon tax rates.

**Green Finance:**
- ESG portfolio optimization
- Climate risk modeling
- Renewable energy planning

---

## 8. Computational Perspectives

### 8.1 Modern Solvers

**Interior-Point Methods:**
- **MOSEK, Gurobi:** Commercial SDP/SOCP solvers
- **CVXPY, JuMP:** Modeling languages with automatic dualization
- **SCS, ECOS:** Open-source conic solvers

**First-Order Methods:**
- **ADMM variants:** Distributed optimization
- **Accelerated methods:** Optimal convergence rates
- **Stochastic methods:** Large-scale problems

### 8.2 Algorithm Design Principles

**Primal-Dual Philosophy:**
1. **Balanced progress:** Update both primal and dual variables
2. **Complementary slackness:** Drive gap to zero
3. **Preconditioning:** Use dual information for better conditioning

**Modern Trends:**
- **GPU acceleration:** Parallel primal-dual updates
- **Federated learning:** Distributed duality
- **Online optimization:** Dynamic dual updates

### 8.3 Software Ecosystem

**Modeling:**
```python
# CVX (MATLAB) / CVXPY (Python)
minimize(norm(A @ x - b, 2) + lambda * norm(x, 1))

# JuMP (Julia)
@objective(model, Min, sum(c[i] * x[i] for i in 1:n))
@constraint(model, A * x == b)
```

**Automatic Dualization:** Modern solvers automatically form and solve dual problems when beneficial.

---

## Exercises

### Basic Problems

**Exercise 8.1:** **Wolfe Dual of QCQP**
For the problem:
$$\min \{x_1^2 + x_2^2 : x_1^2 + 2x_2^2 \leq 1\}$$
a) Write the Wolfe dual problem
b) Solve both primal and dual
c) Verify that weak duality holds
d) Does strong duality hold?

**Exercise 8.2:** **SDP Formulation**
Show that the following problems can be cast as SDPs:
a) **Linear programming:** $\min \{c^T x : Ax = b, x \geq 0\}$
b) **SOCP:** $\min \{c^T x : \|A_i x + b_i\|_2 \leq c_i^T x + d_i\}$
c) **Eigenvalue optimization:** $\min \{\lambda_{\max}(A(x))\}$ where $A(x) = A_0 + \sum_i x_i A_i$

**Exercise 8.3:** **Conic Duality**
For the second-order cone $K = \{(x,t) : \|x\|_2 \leq t\}$:
a) Prove that $K^* = K$ (self-dual)
b) Write the dual of: minimize $c^T x + dt$ subject to $\|Ax - b\|_2 \leq ex + f$
c) Verify weak duality directly

### Intermediate Problems

**Exercise 8.4:** **Robust Optimization**
Consider the robust linear program:
$$\min_x \{c^T x : (a + u)^T x \leq b \text{ for all } \|u\|_2 \leq \Gamma\}$$
a) Reformulate as a deterministic optimization problem
b) Apply duality to the reformulated problem
c) Interpret the dual variables economically

**Exercise 8.5:** **Matrix Completion Duality**
For the nuclear norm minimization:
$$\min_X \{\|X\|_* : X_{ij} = M_{ij}, (i,j) \in \Omega\}$$
a) Formulate as an SDP
b) Write the dual problem
c) What is the complementary slackness condition?
d) Design a primal-dual algorithm

**Exercise 8.6:** **Optimal Transport**
For the Kantorovich problem:
$$\min_{\pi} \{\int c(x,y) d\pi(x,y) : \pi \in \Pi(\mu, \nu)\}$$
a) Write the Lagrangian dual
b) Show the dual is: $\max_{f,g} \{\int f d\mu + \int g d\nu : f(x) + g(y) \leq c(x,y)\}$
c) What is the economic interpretation of $f$ and $g$?

### Theoretical Problems

**Exercise 8.7:** **Non-convex Duality Gap**
a) Construct a simple non-convex problem where Wolfe duality has a positive gap
b) Analyze what happens to the gap as you convexify the problem
c) Relate this to DC (difference of convex) programming

**Exercise 8.8:** **SDP Strong Duality**
Prove that for SDP, if there exists $X \succ 0$ satisfying the primal constraints, then strong duality holds.
Hint: Use the fact that the PSD cone has non-empty interior.

**Exercise 8.9:** **Conic Duality Theory**
For a general convex cone $K$:
a) Prove that $(K^*)^* = \text{cl}(K)$
b) Show that if $K$ is self-dual and closed, then strong duality holds under Slater's condition
c) Apply this to prove strong duality for SOCP

**Exercise 8.10:** **Game Theory Connection**
Consider the two-player zero-sum game with payoff matrix $A$:
$$\min_{p} \max_{q} p^T A q \text{ subject to } p, q \in \Delta$$
where $\Delta$ is the probability simplex.
a) Formulate as a linear program
b) Write the dual
c) Show this proves the minimax theorem: $\min_p \max_q = \max_q \min_p$

---

## Further Reading

### Classical References
1. **Wolfe, P.** "A duality theorem for non-linear programming." *Quarterly of Applied Mathematics*, 1961
2. **Vandenberghe, L. & Boyd, S.** "Semidefinite Programming." *SIAM Review*, 1996

### Modern Applications
3. **Ben-Tal, A. & Nemirovski, A.** *Robust Optimization*, Princeton University Press
4. **Peyré, G. & Cuturi, M.** "Computational Optimal Transport." *Foundations and Trends in Machine Learning*, 2019

### Computational Aspects
5. **Alizadeh, F. & Goldfarb, D.** "Second-order cone programming." *Mathematical Programming*, 2003
6. **Parikh, N. & Boyd, S.** "Proximal algorithms." *Foundations and Trends in Optimization*, 2014

---

## Course Conclusion: The Unified Picture

### What We've Learned

**Week 1-2:** Lagrangian duality → KKT conditions → Strong duality via Slater's condition

**Week 3:** Convex analysis → Separation theorems → Conjugate functions → Subdifferentials

**Week 4:** Fenchel duality → Ultimate unification → Modern applications

### The Big Picture

**Duality is everywhere:**
- **Theoretical foundation:** Understanding optimality and sensitivity
- **Computational power:** Primal-dual algorithms are often fastest
- **Modeling flexibility:** Dual formulations reveal problem structure
- **Applied impact:** From finance to machine learning to engineering

### Future Directions

**Research Frontiers:**
- Duality in machine learning (beyond convex)
- Quantum optimization duality
- Distributed and federated duality
- Stochastic and online duality

**Career Applications:**
- Data science: Optimization is everywhere
- Finance: Risk management and portfolio theory
- Engineering: Control and signal processing
- Tech industry: Machine learning and operations research

### Final Thought

**Every optimization problem has a dual.** Understanding this duality provides:
- **Deeper insights** into problem structure
- **Better algorithms** for solving problems  
- **Economic interpretations** via shadow prices
- **Theoretical foundations** for advanced applications

The journey from simple Lagrange multipliers to modern machine learning applications shows the remarkable unity and power of mathematical optimization theory.
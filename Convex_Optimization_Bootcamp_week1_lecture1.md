# Duality in Optimization: A Deep Dive
## Week 1, Lecture 1: Foundations of Constrained Optimization

### Learning Objectives
By the end of this lecture, students will be able to:
1. Understand the geometric motivation behind the method of Lagrange multipliers
2. Formulate constrained optimization problems using Lagrangian functions
3. Apply the method of Lagrange multipliers to solve basic optimization problems
4. Interpret Lagrange multipliers geometrically and economically
5. Recognize when constraint qualification conditions are needed

---

## 1. Motivation: Why Constrained Optimization?

Many real-world optimization problems involve constraints that limit the feasible region:

**Example 1.1 (Resource Allocation):** A factory wants to maximize profit $P(x,y) = 3x + 2y$ where $x$ and $y$ are production quantities, subject to resource constraints $x^2 + y^2 \leq 100$ and $x,y \geq 0$.

**Example 1.2 (Geometric Problem):** Find the rectangle of maximum area inscribed in the ellipse $\frac{x^2}{a^2} + \frac{y^2}{b^2} = 1$.

These problems cannot be solved using standard unconstrained optimization techniques directly.

---

## 2. The Method of Lagrange Multipliers

### 2.1 Single Constraint Case

Consider the optimization problem:
$$\begin{align}
\text{minimize} \quad & f(x) \\
\text{subject to} \quad & g(x) = 0
\end{align}$$

where $f, g: \mathbb{R}^n \to \mathbb{R}$ are $C^1$ functions.

**Geometric Intuition:** At an optimal point $x^*$, any feasible direction of movement must be perpendicular to $\nabla f(x^*)$, otherwise we could improve the objective by moving in that direction.

The set of feasible directions at $x^*$ is the tangent space to the constraint surface:
$$T_{x^*} = \{v \in \mathbb{R}^n : \nabla g(x^*) \cdot v = 0\}$$

**Key Insight:** $\nabla f(x^*)$ must be orthogonal to the tangent space, which means $\nabla f(x^*)$ is parallel to $\nabla g(x^*)$.

**Theorem 2.1 (Lagrange Multiplier Theorem):** Let $x^*$ be a local optimum of problem (1) and assume $\nabla g(x^*) \neq 0$ (constraint qualification). Then there exists $\lambda^* \in \mathbb{R}$ such that:
$$\nabla f(x^*) + \lambda^* \nabla g(x^*) = 0$$
$$g(x^*) = 0$$

**Proof Sketch:** 
1. Consider any tangent vector $v \in T_{x^*}$, so $\nabla g(x^*) \cdot v = 0$
2. Since $x^*$ is optimal, we must have $\nabla f(x^*) \cdot v = 0$ for all such $v$
3. This means $\nabla f(x^*)$ is orthogonal to $T_{x^*}$
4. Since $T_{x^*}$ has codimension 1 and $\nabla g(x^*) \neq 0$, we get $\nabla f(x^*) = -\lambda^* \nabla g(x^*)$ for some $\lambda^*$

### 2.2 The Lagrangian Function

We introduce the **Lagrangian function**:
$$\mathcal{L}(x, \lambda) = f(x) + \lambda g(x)$$

The necessary conditions become:
$$\nabla_x \mathcal{L}(x^*, \lambda^*) = 0 \quad \text{and} \quad \nabla_\lambda \mathcal{L}(x^*, \lambda^*) = 0$$

**Remark:** The critical points of $\mathcal{L}$ are typically saddle points, not extrema!

---

## 3. Multiple Constraints

For the general problem:
$$\begin{align}
\text{minimize} \quad & f(x) \\
\text{subject to} \quad & g_i(x) = 0, \quad i = 1, \ldots, m
\end{align}$$

**Theorem 3.1:** If $x^*$ is a local optimum and the constraint qualification holds (gradients $\nabla g_i(x^*)$ are linearly independent), then there exist $\lambda_1^*, \ldots, \lambda_m^*$ such that:
$$\nabla f(x^*) + \sum_{i=1}^m \lambda_i^* \nabla g_i(x^*) = 0$$

The Lagrangian becomes:
$$\mathcal{L}(x, \lambda) = f(x) + \sum_{i=1}^m \lambda_i g_i(x)$$

---

## 4. Worked Examples

### Example 4.1: Optimization on the Unit Circle

**Problem:** Minimize $f(x,y) = x^2 + y^2$ subject to $g(x,y) = x + y - 1 = 0$.

**Solution:**
1. Lagrangian: $\mathcal{L}(x, y, \lambda) = x^2 + y^2 + \lambda(x + y - 1)$

2. Necessary conditions:
   $$\frac{\partial \mathcal{L}}{\partial x} = 2x + \lambda = 0 \implies x = -\frac{\lambda}{2}$$
   $$\frac{\partial \mathcal{L}}{\partial y} = 2y + \lambda = 0 \implies y = -\frac{\lambda}{2}$$
   $$\frac{\partial \mathcal{L}}{\partial \lambda} = x + y - 1 = 0$$

3. Substituting: $x = y = -\frac{\lambda}{2}$ into the constraint:
   $$-\frac{\lambda}{2} - \frac{\lambda}{2} - 1 = 0 \implies \lambda = -1$$

4. Therefore: $x^* = y^* = \frac{1}{2}$, giving minimum value $f(x^*, y^*) = \frac{1}{2}$.

### Example 4.2: Constrained Quadratic

**Problem:** Maximize $f(x,y) = xy$ subject to $g(x,y) = x^2 + y^2 - 1 = 0$.

**Solution:**
1. Lagrangian: $\mathcal{L}(x, y, \lambda) = xy + \lambda(x^2 + y^2 - 1)$

2. Necessary conditions:
   $$\frac{\partial \mathcal{L}}{\partial x} = y + 2\lambda x = 0 \implies y = -2\lambda x$$
   $$\frac{\partial \mathcal{L}}{\partial y} = x + 2\lambda y = 0 \implies x = -2\lambda y$$

3. From these: $y = -2\lambda x$ and $x = -2\lambda y = -2\lambda(-2\lambda x) = 4\lambda^2 x$

4. If $x \neq 0$: $1 = 4\lambda^2 \implies \lambda = \pm\frac{1}{2}$

5. Case $\lambda = \frac{1}{2}$: $y = -x$, so $x^2 + (-x)^2 = 1 \implies x = \pm\frac{1}{\sqrt{2}}$
   Critical points: $(\frac{1}{\sqrt{2}}, -\frac{1}{\sqrt{2}})$ and $(-\frac{1}{\sqrt{2}}, \frac{1}{\sqrt{2}})$

6. Case $\lambda = -\frac{1}{2}$: $y = x$, giving critical points: $(\frac{1}{\sqrt{2}}, \frac{1}{\sqrt{2}})$ and $(-\frac{1}{\sqrt{2}}, -\frac{1}{\sqrt{2}})$

7. Evaluating $f$: Maximum value is $\frac{1}{2}$, minimum value is $-\frac{1}{2}$.

---

## 5. Interpretation of Lagrange Multipliers

### 5.1 Sensitivity Analysis

The Lagrange multiplier $\lambda^*$ has a crucial interpretation as the **marginal effect** of the constraint.

**Theorem 5.1 (Envelope Theorem):** If $x^*(c)$ solves the perturbed problem:
$$\begin{align}
\text{minimize} \quad & f(x) \\
\text{subject to} \quad & g(x) = c
\end{align}$$

then:
$$\frac{d}{dc} f(x^*(c)) = \lambda^*$$

**Economic Interpretation:** In resource allocation problems, $\lambda^*$ represents the "shadow price" - the marginal value of relaxing the constraint.

### 5.2 Geometric Interpretation

At the optimal point:
- Level curves of $f$ are tangent to the constraint surface $g(x) = 0$
- $\nabla f$ and $\nabla g$ point in parallel (or anti-parallel) directions
- The magnitude of $\lambda^*$ indicates how "active" the constraint is

---

## 6. Constraint Qualification

The condition $\nabla g(x^*) \neq 0$ is called **Linear Independence Constraint Qualification (LICQ)**.

**Example 6.1:** Consider minimizing $f(x,y) = x$ subject to $g(x,y) = y^2 = 0$.

At $(0,0)$: $\nabla g(0,0) = (0,0)$, violating LICQ. Indeed, the Lagrange multiplier method fails here.

**Remark:** When LICQ fails, we may still have optimality, but the Lagrange multiplier characterization may not hold.

---

## Exercises

### Basic Problems

**Exercise 1.1:** Use Lagrange multipliers to find the extreme values of $f(x,y) = x^2 + y^2$ subject to $x^4 + y^4 = 1$.

**Exercise 1.2:** Find the point on the plane $2x + y + z = 1$ that is closest to the origin.

**Exercise 1.3:** Maximize $f(x,y,z) = xyz$ subject to $x + y + z = 1$ and $x,y,z \geq 0$.

### Intermediate Problems

**Exercise 1.4:** Find the dimensions of the rectangular box of maximum volume that can be inscribed in the ellipsoid $\frac{x^2}{a^2} + \frac{y^2}{b^2} + \frac{z^2}{c^2} = 1$.

**Exercise 1.5:** A wire of length $L$ is to be cut into two pieces. One piece forms a circle and the other forms a square. How should the wire be cut to minimize the total area enclosed?

**Exercise 1.6:** Show that among all triangles with a given perimeter, the equilateral triangle has the maximum area. (Hint: Use coordinates and two constraints.)

### Theoretical Problems

**Exercise 1.7:** Prove that if $f$ is convex and $g$ is affine, then any point satisfying the Lagrange conditions is a global minimum.

**Exercise 1.8:** Give an example where the Lagrange multiplier conditions are satisfied at a point that is neither a maximum nor a minimum of the constrained problem.

**Exercise 1.9:** Consider the constraint qualification. Construct an example where LICQ fails but the problem still has a well-defined solution. What happens to the Lagrange multiplier method?

---

## Further Reading

1. **Luenberger, D.G.** *Optimization by Vector Space Methods*, Chapter 10
2. **Bertsekas, D.P.** *Nonlinear Programming*, Chapter 3.1-3.2  
3. **Boyd, S. & Vandenberghe, L.** *Convex Optimization*, Appendix A

---

## Preparation for Next Lecture

- Review the concept of convex sets and convex functions
- Think about the relationship between primal and dual problems
- Consider: "What if we reverse the min and max in the Lagrangian?"

**Next time:** We'll explore how the method of Lagrange multipliers naturally leads to the concept of duality in optimization, introducing weak and strong duality principles.
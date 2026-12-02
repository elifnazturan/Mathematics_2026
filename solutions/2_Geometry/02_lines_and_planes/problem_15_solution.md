# Exercise 15. Complete Classification of a Line Relative to a Plane

## Question

Given

$$
L : P + T v, \qquad \Pi : N \cdot X = D
$$

state the conditions that distinguish the three cases: a single intersection point, parallelism with no common point, and a line lying in the plane. Then illustrate each case with your own simple numerical example.

## Solution

### 1. Conditions Distinguishing the Three Cases

Consider the line $L : X(T) = P + T v$ (with point $P$, direction vector $v$, and parameter $T \in \mathbb{R}$) and the plane $\Pi : N \cdot X = D$ (with normal vector $N$ and constant $D \in \mathbb{R}$). Substituting $X(T) = P + T v$ into the plane equation gives

$$
N \cdot (P + T v) = D \iff (N \cdot v)\,T = D - N \cdot P
$$

The number of solutions for $T \in \mathbb{R}$ completely determines the relative position of $L$ and $\Pi$:

* **Single intersection point:**

$$
N \cdot v \neq 0
$$

There is a unique parameter value $T = \frac{D - N \cdot P}{N \cdot v}$, so $L$ intersects $\Pi$ at the single point $P + \frac{D - N \cdot P}{N \cdot v} v$.

* **Parallelism with no common point (strictly parallel):**

$$
N \cdot v = 0 \quad \text{and} \quad N \cdot P \neq D
$$

The direction vector $v$ is orthogonal to the normal $N$ (so $L$ has no component along $N$), while the base point $P$ does not lie on $\Pi$, so the equation $0 \cdot T = D - N \cdot P$ has no solution.

* **Line lying in the plane:**

$$
N \cdot v = 0 \quad \text{and} \quad N \cdot P = D
$$

The direction vector $v$ is orthogonal to $N$ and a point $P$ of $L$ already lies on $\Pi$, so $0 \cdot T = 0$ holds for every $T \in \mathbb{R}$ and every point of $L$ lies in $\Pi$.

### 2. Numerical Examples for Each Case

* **Case 1 — Single intersection point ($N \cdot v \neq 0$):**

Let $L : (0, 0, 1) + T(0, 0, 1)$ and $\Pi : (0, 0, 1) \cdot X = 0$ (i.e., $z = 0$). Here $N \cdot v = (0, 0, 1) \cdot (0, 0, 1) = 1 \neq 0$. Setting $(0, 0, 1) \cdot (0, 0, 1 + T) = 0$ gives $1 + T = 0 \implies T = -1$, yielding the unique intersection point $(0, 0, 0)$.

* **Case 2 — Parallel with no common point ($N \cdot v = 0$ and $N \cdot P \neq D$):**

Let $L : (0, 0, 1) + T(1, 0, 0)$ and $\Pi : (0, 0, 1) \cdot X = 0$ (i.e., $z = 0$). Here $N \cdot v = (0, 0, 1) \cdot (1, 0, 0) = 0$, while $N \cdot P = (0, 0, 1) \cdot (0, 0, 1) = 1 \neq 0$. Thus $L$ is strictly parallel to $\Pi$ and never meets it.

* **Case 3 — Line lying in the plane ($N \cdot v = 0$ and $N \cdot P = D$):**

Let $L : (1, 2, 0) + T(1, -1, 0)$ and $\Pi : (0, 0, 1) \cdot X = 0$ (i.e., $z = 0$). Here $N \cdot v = (0, 0, 1) \cdot (1, -1, 0) = 0$ and $N \cdot P = (0, 0, 1) \cdot (1, 2, 0) = 0 = D$. For every $T \in \mathbb{R}$, the $z$-coordinate of $(1 + T, 2 - T, 0)$ is $0$, so the entire line lies in $\Pi$.

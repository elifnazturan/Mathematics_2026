# Exercise 14. Contrast: Intersection and Parallelism

## Question

Two lines are drawn starting from the point $P = (0, 0, 1)$ with direction vectors

$$
v_1 = (2, 1, -1), \qquad v_2 = (2, 1, 0)
$$

Analyze the position of each line relative to the plane $z = 0$. Find the intersection point of the line that intersects the plane. For the other line, explain how you can recognize parallelism without solving a system of equations.

## Solution

### 1. Parametric Equations of Both Lines

Starting from $P = (0, 0, 1)$ with parameter $t \in \mathbb{R}$, the two lines are:

$$
L_1 : (x, y, z) = (0, 0, 1) + t(2, 1, -1) = (2t,\; t,\; 1 - t)
$$

$$
L_2 : (x, y, z) = (0, 0, 1) + t(2, 1, 0) = (2t,\; t,\; 1)
$$

The plane $z = 0$ has normal vector

$$
n = (0, 0, 1)
$$

### 2. Analyzing $L_1$ and Finding Its Intersection with $z = 0$

For $L_1$, the dot product of its direction vector $v_1 = (2, 1, -1)$ with the plane normal $n = (0, 0, 1)$ is

$$
v_1 \cdot n = 2 \cdot 0 + 1 \cdot 0 + (-1) \cdot 1 = -1 \neq 0
$$

Since $v_1 \cdot n \neq 0$, the line $L_1$ is not parallel to the plane $z = 0$ and intersects it at a unique point. Setting $z = 0$ in $L_1$:

$$
1 - t = 0 \implies t = 1
$$

Substituting $t = 1$ into $(2t, t, 1 - t)$ gives the intersection point:

$$
Q = (2(1),\; 1,\; 1 - 1) = (2, 1, 0)
$$

### 3. Analyzing $L_2$ and Recognizing Parallelism Without Solving Equations

For $L_2$, every point on the line has $z$-coordinate equal to $1$, which never equals $0$, so $L_2$ does not intersect the plane $z = 0$ and is parallel to it.

Without solving any equations, parallelism to the plane $z = 0$ can be seen directly in two geometric/algebraic ways:

* **Dot product with the normal vector:** Taking $v_2 \cdot n = (2, 1, 0) \cdot (0, 0, 1) = 0$ shows that $v_2$ is perpendicular to the normal vector $n$ of the plane $z = 0$, so $L_2$ lies along a direction parallel to the plane (and since $P = (0, 0, 1)$ does not satisfy $z = 0$, the line is strictly parallel to $z = 0$).
* **Zero $z$-component of the direction vector:** The third component of $v_2 = (2, 1, 0)$ is $0$, meaning movement along $L_2$ causes no change in $z$. Starting from $P = (0, 0, 1)$ at height $z = 1$, moving in direction $v_2$ keeps $z = 1$ constant, so the line stays at distance $1$ from the plane $z = 0$ and is parallel to it.

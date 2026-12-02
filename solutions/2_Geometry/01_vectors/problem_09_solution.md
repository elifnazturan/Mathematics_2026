# Exercise 9. Cross Product in a Perpendicular Direction

## Question

For $u = (1, 2, 0)$ and $v = (0, 1, 3)$, compute $u \times v$. Use dot products to check perpendicularity to both vectors, compute $v \times u$, and compare the results.

## Solution

### 1. Computing $u \times v$

For $u = (1, 2, 0)$ and $v = (0, 1, 3)$, the cross product $u \times v$ is given by

$$
u \times v = (2 \cdot 3 - 0 \cdot 1,\; 0 \cdot 0 - 1 \cdot 3,\; 1 \cdot 1 - 2 \cdot 0) = (6, -3, 1)
$$

### 2. Checking Perpendicularity to Both $u$ and $v$

We compute the dot products of $u \times v = (6, -3, 1)$ with $u$ and $v$:

$$
(u \times v) \cdot u = 6 \cdot 1 + (-3) \cdot 2 + 1 \cdot 0 = 6 - 6 + 0 = 0
$$

$$
(u \times v) \cdot v = 6 \cdot 0 + (-3) \cdot 1 + 1 \cdot 3 = 0 - 3 + 3 = 0
$$

Since both dot products equal $0$, the vector $u \times v = (6, -3, 1)$ is perpendicular to both $u$ and $v$.

### 3. Computing $v \times u$ and Comparing the Results

Reversing the order of the vectors, the cross product $v \times u$ is

$$
v \times u = (1 \cdot 0 - 3 \cdot 2,\; 3 \cdot 1 - 0 \cdot 0,\; 0 \cdot 2 - 1 \cdot 1) = (-6, 3, -1)
$$

Comparing $u \times v$ and $v \times u$:

$$
v \times u = (-6, 3, -1) = -(6, -3, 1) = -(u \times v)
$$

Both vectors have the exact same magnitude ($|u \times v| = |v \times u| = \sqrt{6^2 + (-3)^2 + 1^2} = \sqrt{46}$) and lie along the same line perpendicular to the plane spanned by $u$ and $v$, but they point in **opposite directions** (demonstrating the anti-commutativity property $v \times u = -(u \times v)$).

# Exercise 4. Dot Product and Perpendicularity

## Question

For $u = (1, 2, -1)$ and $v = (2, -1, 3)$, compute $u \cdot v$ and determine whether the vectors are perpendicular. Then find $a$ so that $w = (2, -1, a)$ is perpendicular to $u$, and check the result.

## Solution

### 1. Computing $u \cdot v$ and Checking Perpendicularity

For $u = (1, 2, -1)$ and $v = (2, -1, 3)$, the dot product is

$$
u \cdot v = 1 \cdot 2 + 2 \cdot (-1) + (-1) \cdot 3 = 2 - 2 - 3 = -3
$$

Two nonzero vectors are perpendicular if and only if their dot product equals $0$. Since

$$
u \cdot v = -3 \neq 0
$$

the vectors $u$ and $v$ are **not perpendicular**.

### 2. Finding $a$ So That $w = (2, -1, a)$ Is Perpendicular to $u$

The vector $w = (2, -1, a)$ is perpendicular to $u = (1, 2, -1)$ if and only if $u \cdot w = 0$:

$$
u \cdot w = 1 \cdot 2 + 2 \cdot (-1) + (-1) \cdot a = 2 - 2 - a = -a
$$

Setting $u \cdot w = 0$ gives

$$
-a = 0 \implies a = 0
$$

Thus, $w = (2, -1, 0)$.

### 3. Checking the Result

Substituting $a = 0$ into $w = (2, -1, a)$ gives $w = (2, -1, 0)$. Computing $u \cdot w$:

$$
u \cdot w = 1 \cdot 2 + 2 \cdot (-1) + (-1) \cdot 0 = 2 - 2 + 0 = 0
$$

Since $u \cdot w = 0$, the vector $w = (2, -1, 0)$ is indeed perpendicular to $u = (1, 2, -1)$.

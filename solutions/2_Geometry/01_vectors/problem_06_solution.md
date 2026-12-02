# Exercise 6. Projection and Orthogonal Component

## Question

Find the projection of $u = (4, 2)$ in the direction of $v = (1, 1)$. Then compute

$$
r = u - \mathrm{proj}_v\,u
$$

and verify that $r \cdot v = 0$. Explain this result geometrically.

## Solution

### 1. Projection of $u$ onto $v$

For $u = (4, 2)$ and $v = (1, 1)$, we first compute the dot products $u \cdot v$ and $v \cdot v$:

$$
u \cdot v = 4 \cdot 1 + 2 \cdot 1 = 4 + 2 = 6
$$

$$
v \cdot v = 1^2 + 1^2 = 1 + 1 = 2
$$

Applying the orthogonal projection formula gives

$$
\mathrm{proj}_v\,u = \frac{u \cdot v}{v \cdot v} v = \frac{6}{2}(1, 1) = 3(1, 1) = (3, 3)
$$

### 2. Computing $r = u - \mathrm{proj}_v\,u$ and Verifying $r \cdot v = 0$

Subtracting $\mathrm{proj}_v\,u = (3, 3)$ from $u = (4, 2)$ yields

$$
r = u - \mathrm{proj}_v\,u = (4, 2) - (3, 3) = (4 - 3,\; 2 - 3) = (1, -1)
$$

Now we compute the dot product $r \cdot v$:

$$
r \cdot v = 1 \cdot 1 + (-1) \cdot 1 = 1 - 1 = 0
$$

Since $r \cdot v = 0$, the vector $r = (1, -1)$ is orthogonal to $v = (1, 1)$.

### 3. Geometric Explanation

Any vector $u$ can be decomposed uniquely into the sum of two orthogonal components relative to a nonzero direction vector $v$:

$$
u = \mathrm{proj}_v\,u + r
$$

* **Parallel component ($\mathrm{proj}_v\,u$):** The orthogonal shadow of $u$ onto the line spanned by $v$.
* **Orthogonal component ($r = u - \mathrm{proj}_v\,u$):** The perpendicular displacement vector connecting the tip of $\mathrm{proj}_v\,u$ on the line of $v$ to the tip of $u$.

Because $r$ represents the shortest (perpendicular) segment from the endpoint of $u$ to the line along $v$, $r$ must form a $90^\circ$ angle with $v$, which is reflected algebraically by $r \cdot v = 0$.

# Exercise 7. Linear Dependence Without Heavy Calculation

## Question

Given

$$
u = (1, 2, 3), \qquad v = (2, 4, 6), \qquad w = (0, 1, 1)
$$

identify a specific relationship between $u$ and $v$, decide whether the three vectors can be linearly independent, and explain why no long calculation is needed.

## Solution

### 1. Specific Relationship Between $u$ and $v$

Comparing the coordinates of $u = (1, 2, 3)$ and $v = (2, 4, 6)$ shows directly that

$$
v = 2u
$$

Thus, $v$ is a scalar multiple of $u$ (the two vectors are collinear).

### 2. Linear Dependence of $\{u, v, w\}$

The three vectors $u$, $v$, and $w$ **cannot be linearly independent**; they are **linearly dependent**.

Because $v = 2u$, we can write a nontrivial linear combination equal to the zero vector:

$$
2u - v + 0w = (2, 4, 6) - (2, 4, 6) + (0, 0, 0) = (0, 0, 0)
$$

with coefficients $(2, -1, 0) \neq (0, 0, 0)$.

### 3. Why No Long Calculation Is Needed

By definition, a set of vectors is linearly independent only if no vector in the set can be expressed as a linear combination of the others—which implies that every subset must also be linearly independent. Since $u$ and $v$ are already linearly dependent ($v = 2u$), adding a third vector $w$ can never make the full set $\{u, v, w\}$ linearly independent. Recognizing this proportional relationship immediately settles the question without setting up a $3 \times 3$ determinant or solving a system of linear equations.

# Exercise 1. Vector Operations and Their Meanings

## Question

For $u = (2, -1, 3)$ and $v = (-1, 4, 2)$, compute

$$
u + v, \qquad u - v, \qquad 3u - 2v
$$

Then verify that $(u + v) - v = u$ and explain geometrically what adding two vectors means.

## Solution

### 1. Computing the Vector Combinations

Adding $u$ and $v$ componentwise yields

$$
u + v = (2 + (-1), -1 + 4, 3 + 2) = (1, 3, 5)
$$

Subtracting $v$ from $u$ componentwise yields

$$
u - v = (2 - (-1), -1 - 4, 3 - 2) = (3, -5, 1)
$$

Scaling $u$ by $3$ and $v$ by $2$, and then subtracting componentwise, yields

$$
3u - 2v = (6, -3, 9) - (-2, 8, 4) = (8, -11, 5)
$$

### 2. Verification and Geometric Meaning

Using $u + v = (1, 3, 5)$ and $v = (-1, 4, 2)$, we obtain

$$
(u + v) - v = (1 - (-1), 3 - 4, 5 - 2) = (2, -1, 3) = u
$$

Geometrically, adding two vectors $u$ and $v$ corresponds to placing the initial point of $v$ at the terminal point of $u$ (the triangle/tip-to-tail rule) and forming the vector from the initial point of $u$ to the terminal point of $v$; equivalently, $u + v$ is the diagonal of the parallelogram spanned by $u$ and $v$ starting from their common initial point. Subtracting $v$ reverses that displacement and returns to $u$.

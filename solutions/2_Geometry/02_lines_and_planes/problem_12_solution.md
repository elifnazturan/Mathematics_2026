# Exercise 12. Line of Intersection of Two Planes

## Question

Find the parametric equation of the line of intersection of

$$
x + y + z = 3, \qquad x - y + z = 1
$$

Find the direction vector in two different ways: from the system of equations and from the cross product of the normal vectors. Compare the results.

## Solution

### 1. Parametric Equation of the Line of Intersection

Consider the system of two plane equations:

$$
\begin{aligned}
x + y + z &= 3 \\
x - y + z &= 1
\end{aligned}
$$

Subtracting the second equation from the first eliminates $x$ and $z$:

$$
(x + y + z) - (x - y + z) = 3 - 1 \implies 2y = 2 \implies y = 1
$$

Substituting $y = 1$ back into either equation gives

$$
x + 1 + z = 3 \implies x + z = 2
$$

Letting $z = t \in \mathbb{R}$ be the free parameter, we obtain $x = 2 - t$ and $y = 1$. Therefore, the parametric equation of the line of intersection is

$$
(x, y, z) = (2, 1, 0) + t(-1, 0, 1), \qquad t \in \mathbb{R}
$$

### 2. Direction Vector in Two Ways

#### Method 1: From the System of Equations

From the general solution $(x, y, z) = (2 - t,\; 1,\; t) = (2, 1, 0) + t(-1, 0, 1)$, the coefficient vector of parameter $t$ gives the direction vector

$$
d_1 = (-1, 0, 1)
$$

#### Method 2: From the Cross Product of Normal Vectors

The normal vectors to the two planes $x + y + z = 3$ and $x - y + z = 1$ are

$$
n_1 = (1, 1, 1), \qquad n_2 = (1, -1, 1)
$$

Since the line of intersection lies in both planes, its direction vector is perpendicular to both $n_1$ and $n_2$:

$$
d_2 = n_1 \times n_2 = (1 \cdot 1 - 1 \cdot (-1),\; 1 \cdot 1 - 1 \cdot 1,\; 1 \cdot (-1) - 1 \cdot 1) = (2, 0, -2)
$$

### 3. Comparison of the Results

Notice that

$$
d_2 = (2, 0, -2) = -2(-1, 0, 1) = -2\,d_1
$$

Both methods yield **parallel direction vectors** pointing along the exact same line (with opposite orientations since $-2 < 0$). Using the system directly gave $(-1, 0, 1)$, while the cross product $n_1 \times n_2$ gave $(2, 0, -2)$, which is a non-zero scalar multiple ($-2$ times) of the first vector and therefore defines the exact same direction line in $\mathbb{R}^3$.

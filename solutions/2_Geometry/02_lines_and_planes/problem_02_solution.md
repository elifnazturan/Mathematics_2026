# Exercise 2. A Line in Space

## Question

Given

$$
L : (X, y, z) = (2, -1, 3) + T(1, 2, -2)
$$

identify a point on the line and a direction vector, check whether $P = (4, 3, -1)$ lies on $L$, and find the point corresponding to $T = -1$.

## Solution

### 1. Point on the Line and Direction Vector

From the parametric equation

$$
(X, y, z) = (2, -1, 3) + T(1, 2, -2)
$$

a point on the line (corresponding to $T = 0$) is

$$
P_0 = (2, -1, 3)
$$

and a direction vector of the line is

$$
d = (1, 2, -2)
$$

### 2. Checking Whether $P = (4, 3, -1)$ Lies on $L$

The point $P = (4, 3, -1)$ lies on $L$ if and only if there exists a single real value of $T$ satisfying all three component equations:

$$
\begin{aligned}
2 + T &= 4 \\
-1 + 2T &= 3 \\
3 - 2T &= -1
\end{aligned}
$$

Solving each equation for $T$:

* From $2 + T = 4$, we obtain $T = 2$.
* From $-1 + 2T = 3$, we obtain $2T = 4 \implies T = 2$.
* From $3 - 2T = -1$, we obtain $-2T = -4 \implies T = 2$.

Since $T = 2$ satisfies all three equations simultaneously, $P = (4, 3, -1)$ lies on $L$ (at parameter value $T = 2$).

### 3. Point Corresponding to $T = -1$

Substituting $T = -1$ into the parametric equation of $L$ gives

$$
Q = (2, -1, 3) + (-1)(1, 2, -2) = (2 - 1, -1 - 2, 3 + 2) = (1, -3, 5)
$$

Thus, the point on $L$ corresponding to $T = -1$ is $(1, -3, 5)$.

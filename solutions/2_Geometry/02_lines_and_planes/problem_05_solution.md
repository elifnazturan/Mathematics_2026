# Exercise 5. Relative Position of Two Lines

## Question

Analyze the relative position of

$$
L_1 : (X, y, z) = (1, 1, 0) + T(1, 2, 1)
$$

$$
L_2 : (X, y, z) = (2, 0, 1) + S(0, 1, -1)
$$

If they intersect, state the point of intersection. If they do not intersect, determine whether they are parallel or skew. Justify the classification.

## Solution

### 1. Checking Parallelism via Direction Vectors

From the parametric equations, we read off a point and a direction vector for each line:

* On $L_1$: point $P_1 = (1, 1, 0)$ and direction vector $d_1 = (1, 2, 1)$.
* On $L_2$: point $P_2 = (2, 0, 1)$ and direction vector $d_2 = (0, 1, -1)$.

Suppose there existed a scalar $k \in \mathbb{R}$ such that $d_1 = k\,d_2$. Looking at the first component gives $1 = k \cdot 0 = 0$, which is impossible. Thus $d_1$ and $d_2$ are not scalar multiples of each other, so $L_1$ and $L_2$ are **not parallel**.

### 2. Checking for an Intersection Point

A point lies on both $L_1$ and $L_2$ if and only if there exist parameters $T, S \in \mathbb{R}$ such that

$$
\begin{aligned}
1 + T &= 2 \\
1 + 2T &= S \\
T &= 1 - S
\end{aligned}
$$

From the first equation:

$$
1 + T = 2 \implies T = 1
$$

Substituting $T = 1$ into the second equation gives

$$
S = 1 + 2(1) = 3
$$

Now substitute $T = 1$ and $S = 3$ into the third equation:

$$
\text{Left-hand side: } T = 1, \qquad \text{Right-hand side: } 1 - S = 1 - 3 = -2
$$

Since $1 \neq -2$, the system has no solution, so $L_1$ and $L_2$ **do not intersect**.

### 3. Classification and Justification

Because the lines $L_1$ and $L_2$ **do not intersect** and their direction vectors $d_1 = (1, 2, 1)$ and $d_2 = (0, 1, -1)$ are **not parallel**, the two lines in $\mathbb{R}^3$ are **skew**.

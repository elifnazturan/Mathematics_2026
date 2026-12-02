# Exercise 11. Plane Containing a Line and a Point

## Question

Find the equation of the plane containing

$$
(X, y, z) = (1, 0, 2) + T(1, 1, -1)
$$

and the point $P = (0, 2, 1)$. Make sure that both the entire line and the point lie in the plane you obtain.

## Solution

### 1. Constructing Two Direction Vectors in the Plane

From the parametric equation of the line, a point on the line is $A = (1, 0, 2)$ and a direction vector along the line is

$$
u = (1, 1, -1)
$$

Since the plane must contain both the line (hence $A = (1, 0, 2)$) and the point $P = (0, 2, 1)$, the displacement vector from $A$ to $P$ also lies in the plane:

$$
v = \overrightarrow{AP} = (0 - 1,\; 2 - 0,\; 1 - 2) = (-1, 2, -1)
$$

### 2. Normal Vector and Equation of the Plane

A normal vector $n$ perpendicular to both $u = (1, 1, -1)$ and $v = (-1, 2, -1)$ is given by their cross product:

$$
n = u \times v = (1 \cdot (-1) - (-1) \cdot 2,\; (-1) \cdot (-1) - 1 \cdot (-1),\; 1 \cdot 2 - 1 \cdot (-1)) = (1, 2, 3)
$$

Using the point $A = (1, 0, 2)$ and normal vector $n = (1, 2, 3)$, any point $X = (x, y, z)$ in the plane satisfies

$$
n \cdot (X - A) = 0
$$

Expanding this dot product gives

$$
1 \cdot (x - 1) + 2 \cdot (y - 0) + 3 \cdot (z - 2) = 0
$$

$$
x - 1 + 2y + 3z - 6 = 0
$$

so the equation of the plane is

$$
x + 2y + 3z = 7
$$

### 3. Verifying That Both the Entire Line and the Point $P$ Lie in the Plane

* **Entire line:** Substituting $(x, y, z) = (1 + T,\; T,\; 2 - T)$ into the left-hand side of $x + 2y + 3z = 7$ for any $T \in \mathbb{R}$ gives

$$
(1 + T) + 2(T) + 3(2 - T) = 1 + T + 2T + 6 - 3T = 7
$$

Since this holds identically for every $T \in \mathbb{R}$, the entire line lies in the plane.

* **Point $P = (0, 2, 1)$:** Substituting $(x, y, z) = (0, 2, 1)$ into $x + 2y + 3z$ gives

$$
0 + 2(2) + 3(1) = 0 + 4 + 3 = 7
$$

Thus, $P = (0, 2, 1)$ also lies in the plane.

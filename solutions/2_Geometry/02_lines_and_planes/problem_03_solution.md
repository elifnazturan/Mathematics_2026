# Exercise 3. Plane Passing Through a Point with a Given Normal Vector

## Question

Find the equation of the plane passing through $P = (1, -2, 3)$ with normal vector $N = (2, 1, -1)$. Verify the result by substituting the point, and explain the role of the normal vector.

## Solution

### 1. Equation of the Plane

A point $X = (x, y, z)$ lies on the plane passing through $P = (1, -2, 3)$ with normal vector $N = (2, 1, -1)$ if and only if the displacement vector $\overrightarrow{PX} = (x - 1, y + 2, z - 3)$ is perpendicular to $N$:

$$
N \cdot \overrightarrow{PX} = 0
$$

Writing out the dot product gives the point-normal form of the plane equation:

$$
2(x - 1) + 1(y + 2) - 1(z - 3) = 0
$$

Expanding and simplifying yields the general (scalar) form:

$$
2x - 2 + y + 2 - z + 3 = 0
$$

$$
2x + y - z + 3 = 0
$$

### 2. Verifying by Substituting $P = (1, -2, 3)$

Substituting $x = 1$, $y = -2$, and $z = 3$ into $2x + y - z + 3$:

$$
2(1) + (-2) - 3 + 3 = 2 - 2 - 3 + 3 = 0
$$

Since the left-hand side equals $0$, the point $P = (1, -2, 3)$ satisfies the equation of the plane.

### 3. Role of the Normal Vector

The normal vector $N = (2, 1, -1)$ is perpendicular to every vector lying within the plane (that is, to every vector of the form $\overrightarrow{PX}$ for any two points $P$ and $X$ in the plane). It fixes the **orientation (tilt)** of the plane in space, whereas the given point $P = (1, -2, 3)$ anchors the plane's **position** so that a unique plane is determined.

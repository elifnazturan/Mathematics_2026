# Exercise 4. Plane Through Three Points

## Question

Find the equation of the plane passing through

$$
A = (1, 0, 0), \qquad B = (0, 1, 0), \qquad C = (0, 0, 1)
$$

First construct two vectors lying in the plane and then use the cross product. Check the resulting equation at all three points.

## Solution

### 1. Constructing Two Vectors Lying in the Plane

Taking $A = (1, 0, 0)$ as the reference point, we construct two displacement vectors lying in the plane:

$$
u = \overrightarrow{AB} = (0 - 1, 1 - 0, 0 - 0) = (-1, 1, 0)
$$

$$
v = \overrightarrow{AC} = (0 - 1, 0 - 0, 1 - 0) = (-1, 0, 1)
$$

### 2. Normal Vector via Cross Product and Plane Equation

A normal vector $n$ perpendicular to both $u$ and $v$ is given by their cross product:

$$
n = u \times v = (1 \cdot 1 - 0 \cdot 0,\; 0 \cdot (-1) - (-1) \cdot 1,\; (-1) \cdot 0 - 1 \cdot (-1)) = (1, 1, 1)
$$

Using the point $A = (1, 0, 0)$ and the normal vector $n = (1, 1, 1)$, any point $X = (x, y, z)$ on the plane satisfies

$$
n \cdot (X - A) = 0
$$

Expanding this dot product gives

$$
1 \cdot (x - 1) + 1 \cdot (y - 0) + 1 \cdot (z - 0) = 0
$$

$$
x - 1 + y + z = 0
$$

which simplifies to the general equation of the plane:

$$
x + y + z = 1
$$

### 3. Checking the Equation at All Three Points

* For $A = (1, 0, 0)$: $1 + 0 + 0 = 1$ (holds).
* For $B = (0, 1, 0)$: $0 + 1 + 0 = 1$ (holds).
* For $C = (0, 0, 1)$: $0 + 0 + 1 = 1$ (holds).

All three points satisfy $x + y + z = 1$.

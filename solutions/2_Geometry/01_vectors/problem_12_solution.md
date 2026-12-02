# Exercise 12. Vector Perpendicular to a Plane

## Question

Given $A = (1, 0, 2)$, $B = (2, 1, 0)$, and $C = (0, 3, 1)$, construct two vectors lying in the plane, find a vector perpendicular to both of them, and check perpendicularity using dot products.

## Solution

### 1. Constructing Two Vectors Lying in the Plane

Taking $A = (1, 0, 2)$ as the reference point, we form two displacement vectors connecting $A$ to $B$ and $A$ to $C$:

$$
u = \overrightarrow{AB} = (2 - 1,\; 1 - 0,\; 0 - 2) = (1, 1, -2)
$$

$$
v = \overrightarrow{AC} = (0 - 1,\; 3 - 0,\; 1 - 2) = (-1, 3, -1)
$$

Since $A$, $B$, and $C$ lie in the plane, both $u$ and $v$ lie in the plane.

### 2. Finding a Vector Perpendicular to Both Vectors

A vector $n$ perpendicular to both $u = (1, 1, -2)$ and $v = (-1, 3, -1)$ is given by their cross product:

$$
n = u \times v = (1 \cdot (-1) - (-2) \cdot 3,\; (-2) \cdot (-1) - 1 \cdot (-1),\; 1 \cdot 3 - 1 \cdot (-1))
$$

Simplifying each component gives

$$
n = (-1 + 6,\; 2 + 1,\; 3 + 1) = (5, 3, 4)
$$

### 3. Checking Perpendicularity Using Dot Products

We verify that $n = (5, 3, 4)$ is orthogonal to both $u = (1, 1, -2)$ and $v = (-1, 3, -1)$ by computing their dot products:

$$
n \cdot u = 5 \cdot 1 + 3 \cdot 1 + 4 \cdot (-2) = 5 + 3 - 8 = 0
$$

$$
n \cdot v = 5 \cdot (-1) + 3 \cdot 3 + 4 \cdot (-1) = -5 + 9 - 4 = 0
$$

Since $n \cdot u = 0$ and $n \cdot v = 0$, the vector $n = (5, 3, 4)$ is perpendicular to both vectors in the plane (and therefore normal to the plane).

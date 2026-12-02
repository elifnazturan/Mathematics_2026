# Exercise 7. Line Relative to a Plane

## Question

For

$$
L : (X, y, z) = (1, 1, 0) + T(1, -1, 0), \qquad \mathrm{Pi} : X + y + z = 2
$$

determine whether the line intersects the plane at a point, is parallel to it, or lies within it. Explain the role of the dot product of the direction vector and the normal vector.

## Solution

### 1. Direction Vector and Normal Vector

From the parametric equation of the line $L$, we read off a point on $L$ and its direction vector:

$$
P_0 = (1, 1, 0), \qquad d = (1, -1, 0)
$$

From the plane equation $\mathrm{Pi} : x + y + z = 2$, a normal vector to the plane is

$$
n = (1, 1, 1)
$$

### 2. Dot Product of the Direction Vector and the Normal Vector

Computing the dot product $d \cdot n$ gives

$$
d \cdot n = 1 \cdot 1 + (-1) \cdot 1 + 0 \cdot 1 = 1 - 1 + 0 = 0
$$

Because $d \cdot n = 0$, the direction vector $d$ is perpendicular to the normal vector $n$, which means the line $L$ is either **parallel to the plane** or **lies entirely within the plane**.

### 3. Testing Whether a Point on the Line Lies in the Plane

To distinguish between being parallel to the plane and lying inside the plane, substitute $P_0 = (1, 1, 0)$ (which lies on $L$ for $T = 0$) into the plane equation $x + y + z = 2$:

$$
1 + 1 + 0 = 2
$$

Since $2 = 2$, the point $P_0 = (1, 1, 0)$ lies on the plane $\mathrm{Pi}$. Because $L$ has direction perpendicular to the normal of $\mathrm{Pi}$ and contains at least one point of $\mathrm{Pi}$, the entire line **lies within the plane** $\mathrm{Pi}$ (equivalently, substituting $(x, y, z) = (1 + T, 1 - T, 0)$ gives $(1 + T) + (1 - T) + 0 = 2$ for every $T \in \mathbb{R}$).

### 4. Role of the Dot Product $d \cdot n$

* If $d \cdot n \neq 0$, the line is not parallel to the plane and **intersects the plane at a unique point**.
* If $d \cdot n = 0$, the line is perpendicular to the plane's normal vector, so it is either **parallel to the plane** (if no point of the line satisfies the plane equation) or **contained in the plane** (if at least one—and hence every—point of the line satisfies the plane equation).

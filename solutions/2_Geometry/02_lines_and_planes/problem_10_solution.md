# Exercise 10. Projection and Reflection of a Point onto a Plane

## Question

Find the orthogonal projection of $P = (2, 1, 3)$ onto the plane $x + y + z = 3$ and then find its reflection across this plane. Make sure that the midpoint of the line segment joining the point and its reflection lies on the plane.

## Solution

### 1. Orthogonal Projection $Q$ onto the Plane

For the plane

$$
x + y + z = 3
$$

a normal vector is

$$
n = (1, 1, 1)
$$

The line passing through $P = (2, 1, 3)$ in the normal direction $n = (1, 1, 1)$ has parametric equations

$$
x = 2 + t, \qquad y = 1 + t, \qquad z = 3 + t, \qquad t \in \mathbb{R}
$$

Substituting these coordinates into the plane equation $x + y + z = 3$ gives

$$
(2 + t) + (1 + t) + (3 + t) = 3
$$

$$
6 + 3t = 3 \implies 3t = -3 \implies t = -1
$$

Substituting $t = -1$ into the parametric equations yields the orthogonal projection $Q$:

$$
Q = (2 + (-1),\; 1 + (-1),\; 3 + (-1)) = (1, 0, 2)
$$

### 2. Reflection $P'$ Across the Plane

Since $Q = (1, 0, 2)$ is the orthogonal projection of $P = (2, 1, 3)$ onto the plane, $Q$ is the midpoint of the segment between $P$ and its reflection $P'$:

$$
Q = \frac{P + P'}{2} \implies P' = 2Q - P
$$

Computing $P'$ gives

$$
P' = 2(1, 0, 2) - (2, 1, 3) = (2 - 2,\; 0 - 1,\; 4 - 3) = (0, -1, 1)
$$

### 3. Checking That the Midpoint Lies on the Plane

The midpoint $M$ of the segment joining $P = (2, 1, 3)$ and $P' = (0, -1, 1)$ is

$$
M = \left(\frac{2 + 0}{2},\; \frac{1 + (-1)}{2},\; \frac{3 + 1}{2}\right) = (1, 0, 2)
$$

Substituting $M = (1, 0, 2)$ into the plane equation $x + y + z = 3$:

$$
1 + 0 + 2 = 3
$$

Since the equation holds, the midpoint $M = (1, 0, 2)$ lies on the plane $x + y + z = 3$ (and coincides with $Q$).

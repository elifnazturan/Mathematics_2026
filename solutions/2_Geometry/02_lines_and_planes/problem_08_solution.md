# Exercise 8. Intersection of a Line and a Plane

## Question

Find the intersection point of

$$
(X, y, z) = (1, 0, 2) + T(1, 2, -1)
$$

with the plane

$$
x + y + z = 4
$$

Check the result by substituting it into both descriptions.

## Solution

### 1. Finding the Parameter $T$ and Intersection Point

The parametric equations of the line are

$$
x = 1 + T, \qquad y = 2T, \qquad z = 2 - T, \qquad T \in \mathbb{R}
$$

Substituting these expressions into the equation of the plane $x + y + z = 4$ gives

$$
(1 + T) + 2T + (2 - T) = 4
$$

Simplifying the left-hand side:

$$
(1 + 2) + (1 + 2 - 1)T = 4
$$

$$
3 + 2T = 4
$$

$$
2T = 1 \implies T = \frac{1}{2}
$$

Substituting $T = \frac{1}{2}$ back into the parametric equation of the line yields the intersection point $P$:

$$
P = (1, 0, 2) + \frac{1}{2}(1, 2, -1) = \left(1 + \frac{1}{2},\; 0 + 1,\; 2 - \frac{1}{2}\right) = \left(\frac{3}{2},\; 1,\; \frac{3}{2}\right)
$$

### 2. Checking the Result in Both Descriptions

**In the plane equation $x + y + z = 4$:**

Substituting $P = \left(\frac{3}{2}, 1, \frac{3}{2}\right)$ gives

$$
\frac{3}{2} + 1 + \frac{3}{2} = 3 + 1 = 4
$$

The plane equation is satisfied.

**In the parametric equation of the line:**

Setting $T = \frac{1}{2}$ in $(1, 0, 2) + T(1, 2, -1)$ gives

$$
(1, 0, 2) + \frac{1}{2}(1, 2, -1) = \left(\frac{3}{2}, 1, \frac{3}{2}\right)
$$

The point lies on the line as well, so $\left(\frac{3}{2}, 1, \frac{3}{2}\right)$ is indeed the intersection point.

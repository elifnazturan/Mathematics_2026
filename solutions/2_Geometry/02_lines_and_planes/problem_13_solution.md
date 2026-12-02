# Exercise 13. Closest Point in a Plane

## Question

Find the point on the plane

$$
x + 2y + 2z = 4
$$

closest to $P = (3, 0, 0)$. State the distance between the two points and check that the line segment joining the two points is perpendicular to the plane.

## Solution

### 1. Closest Point $Q$ on the Plane

From the plane equation $x + 2y + 2z = 4$, a normal vector to the plane is

$$
n = (1, 2, 2)
$$

The line through $P = (3, 0, 0)$ perpendicular to the plane has parametric equation

$$
X(t) = P + t n = (3 + t,\; 2t,\; 2t), \qquad t \in \mathbb{R}
$$

The closest point $Q$ on the plane to $P$ lies on this normal line and also satisfies the plane equation $x + 2y + 2z = 4$. Substituting $(x, y, z) = (3 + t, 2t, 2t)$ into the plane equation gives

$$
(3 + t) + 2(2t) + 2(2t) = 4
$$

$$
3 + 9t = 4
$$

$$
9t = 1 \implies t = \frac{1}{9}
$$

Substituting $t = \frac{1}{9}$ back into $X(t)$ gives the closest point $Q$:

$$
Q = \left(3 + \frac{1}{9},\; 2 \cdot \frac{1}{9},\; 2 \cdot \frac{1}{9}\right) = \left(\frac{28}{9},\; \frac{2}{9},\; \frac{2}{9}\right)
$$

### 2. Distance Between $P$ and $Q$

The displacement vector from $P = (3, 0, 0)$ to $Q = \left(\frac{28}{9}, \frac{2}{9}, \frac{2}{9}\right)$ is

$$
\overrightarrow{PQ} = Q - P = \left(\frac{28}{9} - 3,\; \frac{2}{9} - 0,\; \frac{2}{9} - 0\right) = \left(\frac{1}{9},\; \frac{2}{9},\; \frac{2}{9}\right) = \frac{1}{9}(1, 2, 2)
$$

Taking the Euclidean norm of $\overrightarrow{PQ}$ gives the distance between $P$ and $Q$:

$$
d(P, Q) = |\overrightarrow{PQ}| = \sqrt{\left(\frac{1}{9}\right)^2 + \left(\frac{2}{9}\right)^2 + \left(\frac{2}{9}\right)^2} = \sqrt{\frac{1 + 4 + 4}{81}} = \sqrt{\frac{9}{81}} = \sqrt{\frac{1}{9}} = \frac{1}{3}
$$

### 3. Checking Perpendicularity to the Plane

The segment joining $P$ and $Q$ is directed along $\overrightarrow{PQ} = \left(\frac{1}{9}, \frac{2}{9}, \frac{2}{9}\right) = \frac{1}{9}n$. Since $\overrightarrow{PQ}$ is a nonzero scalar multiple of the normal vector $n = (1, 2, 2)$ of the plane $x + 2y + 2z = 4$, it is perpendicular to the plane.

We can also verify this directly by taking the dot product of $\overrightarrow{PQ}$ with two non-collinear vectors lying in the plane, such as $u = (-2, 1, 0)$ and $v = (-2, 0, 1)$ (both satisfy $x + 2y + 2z = 0$):

$$
\overrightarrow{PQ} \cdot u = \frac{1}{9}(-2) + \frac{2}{9}(1) + \frac{2}{9}(0) = -\frac{2}{9} + \frac{2}{9} = 0
$$

$$
\overrightarrow{PQ} \cdot v = \frac{1}{9}(-2) + \frac{2}{9}(0) + \frac{2}{9}(1) = -\frac{2}{9} + \frac{2}{9} = 0
$$

Since $\overrightarrow{PQ}$ is orthogonal to vectors spanning the plane, the line segment joining $P$ and $Q$ is perpendicular to the plane.

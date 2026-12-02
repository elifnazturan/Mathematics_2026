# Exercise 14. Closest Point on a Line

## Question

Given a point $P = (4, 1)$ and a line passing through the origin with direction $v = (1, 2)$, use the projection method to find the closest point on the line and the distance from $P$ to that point. Verify that the vector from the closest point to $P$ is perpendicular to the direction of the line.

## Solution

### 1. Closest Point on the Line via Orthogonal Projection

Let $p = \overrightarrow{OP} = (4, 1)$ be the position vector of $P$ relative to the origin $O = (0, 0)$. Since the line passes through the origin with direction vector $v = (1, 2)$, the closest point $Q$ on the line to $P$ has position vector $q = \mathrm{proj}_v\,p$.

Computing the dot products $p \cdot v$ and $v \cdot v$ gives

$$
p \cdot v = 4 \cdot 1 + 1 \cdot 2 = 4 + 2 = 6
$$

$$
v \cdot v = 1^2 + 2^2 = 1 + 4 = 5
$$

Applying the orthogonal projection formula yields

$$
q = \mathrm{proj}_v\,p = \frac{p \cdot v}{v \cdot v} v = \frac{6}{5}(1, 2) = \left(\frac{6}{5}, \frac{12}{5}\right)
$$

Thus, the closest point on the line to $P$ is $Q = \left(\frac{6}{5}, \frac{12}{5}\right)$.

### 2. Distance from $P$ to the Closest Point $Q$

The displacement vector from $Q = \left(\frac{6}{5}, \frac{12}{5}\right)$ to $P = (4, 1)$ is

$$
\overrightarrow{QP} = p - q = \left(4 - \frac{6}{5}, 1 - \frac{12}{5}\right) = \left(\frac{14}{5}, -\frac{7}{5}\right)
$$

Taking the Euclidean norm of $\overrightarrow{QP}$ gives the distance from $P$ to $Q$:

$$
|\overrightarrow{QP}| = \sqrt{\left(\frac{14}{5}\right)^2 + \left(-\frac{7}{5}\right)^2} = \sqrt{\frac{196}{25} + \frac{49}{25}} = \sqrt{\frac{245}{25}} = \frac{\sqrt{49 \cdot 5}}{5} = \frac{7\sqrt{5}}{5}
$$

### 3. Verifying Perpendicularity to the Direction of the Line

Evaluating the dot product of $\overrightarrow{QP} = \left(\frac{14}{5}, -\frac{7}{5}\right)$ with the direction vector $v = (1, 2)$ gives

$$
\overrightarrow{QP} \cdot v = \frac{14}{5} \cdot 1 + \left(-\frac{7}{5}\right) \cdot 2 = \frac{14}{5} - \frac{14}{5} = 0
$$

Since $\overrightarrow{QP} \cdot v = 0$, the vector from the closest point $Q$ to $P$ is perpendicular to the direction of the line.

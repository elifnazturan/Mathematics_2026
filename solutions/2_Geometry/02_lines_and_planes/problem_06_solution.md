# Exercise 6. Angle Between Planes

## Question

Given

$$
\Pi_1 : X + y + z = 1, \qquad \Pi_2 : X - y = 2
$$

first decide whether the planes are parallel using normal vectors. If they are not parallel, compute the angle between them and explain why normal vectors alone are sufficient for this calculation.

## Solution

### 1. Checking Parallelism via Normal Vectors

From the equations of the two planes, we read off their normal vectors:

$$
n_1 = (1, 1, 1), \qquad n_2 = (1, -1, 0)
$$

The planes $\Pi_1$ and $\Pi_2$ are parallel if and only if $n_1$ and $n_2$ are scalar multiples of each other, i.e., $n_1 = k\,n_2$ for some $k \in \mathbb{R}$. Comparing the third components gives $1 = k \cdot 0 = 0$, which is impossible. Therefore, $n_1$ and $n_2$ are not parallel, so the planes $\Pi_1$ and $\Pi_2$ are **not parallel**.

### 2. Angle Between the Planes

Because the planes are not parallel, they intersect along a line, and the angle $\theta \in \left[0, \frac{\pi}{2}\right]$ between the two planes equals the acute/right angle between their normal vectors $n_1$ and $n_2$:

$$
\cos\theta = \frac{|n_1 \cdot n_2|}{|n_1|\,|n_2|}
$$

Computing the dot product and norms:

$$
n_1 \cdot n_2 = 1 \cdot 1 + 1 \cdot (-1) + 1 \cdot 0 = 1 - 1 + 0 = 0
$$

$$
|n_1| = \sqrt{1^2 + 1^2 + 1^2} = \sqrt{3}, \qquad |n_2| = \sqrt{1^2 + (-1)^2 + 0^2} = \sqrt{2}
$$

Substituting these values gives

$$
\cos\theta = \frac{|0|}{\sqrt{3}\sqrt{2}} = 0 \implies \theta = \frac{\pi}{2} = 90^\circ
$$

Thus, the angle between $\Pi_1$ and $\Pi_2$ is $90^\circ$ ($\frac{\pi}{2}$ radians), meaning the two planes are perpendicular.

### 3. Why Normal Vectors Alone Are Sufficient

A plane is uniquely determined in orientation by its normal vector, which is perpendicular to every direction lying in that plane. Consequently, the angle between two planes is completely governed by the relative orientation of their normal vectors—without needing to find their line of intersection or choose a point on it.

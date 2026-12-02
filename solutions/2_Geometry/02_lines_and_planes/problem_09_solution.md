# Exercise 9. Distances

## Question

Compute:

1. The distance from $P = (2, 3)$ to the line $3x + 4y - 10 = 0$.
2. The distance from $Q = (2, -1, 3)$ to the plane $2x - 2y + z - 4 = 0$.

Compare the two formulas and explain their common connection with the normal direction.

## Solution

### 1. Distance from $P = (2, 3)$ to the Line $3x + 4y - 10 = 0$

For a line $ax + by + c = 0$ in $\mathbb{R}^2$ and a point $P = (x_0, y_0)$, the distance is

$$
d(P, L) = \frac{|ax_0 + by_0 + c|}{\sqrt{a^2 + b^2}}
$$

Here $a = 3$, $b = 4$, $c = -10$, and $(x_0, y_0) = (2, 3)$. Substituting these values gives

$$
d = \frac{|3(2) + 4(3) - 10|}{\sqrt{3^2 + 4^2}} = \frac{|6 + 12 - 10|}{\sqrt{9 + 16}} = \frac{|8|}{\sqrt{25}} = \frac{8}{5}
$$

### 2. Distance from $Q = (2, -1, 3)$ to the Plane $2x - 2y + z - 4 = 0$

For a plane $ax + by + cz + d_0 = 0$ in $\mathbb{R}^3$ and a point $Q = (x_0, y_0, z_0)$, the distance is

$$
d(Q, \Pi) = \frac{|ax_0 + by_0 + cz_0 + d_0|}{\sqrt{a^2 + b^2 + c^2}}
$$

Here $a = 2$, $b = -2$, $c = 1$, $d_0 = -4$, and $(x_0, y_0, z_0) = (2, -1, 3)$. Substituting these values gives

$$
\mathrm{dist} = \frac{|2(2) + (-2)(-1) + 1(3) - 4|}{\sqrt{2^2 + (-2)^2 + 1^2}} = \frac{|4 + 2 + 3 - 4|}{\sqrt{4 + 4 + 1}} = \frac{|5|}{\sqrt{9}} = \frac{5}{3}
$$

### 3. Comparison of the Two Formulas and Connection to the Normal Direction

Both formulas share the exact same geometric structure:

* **Numerator:** $|n \cdot (X_0 - X_{\text{ref}})|$, which is the absolute value of the dot product of the normal vector $n$ with a vector from any point on the line or plane to the given point $X_0$.
* **Denominator:** $|n|$, the Euclidean norm of the normal vector $n$ (for the line, $n = (3, 4)$ with $|n| = \sqrt{3^2 + 4^2} = 5$; for the plane, $n = (2, -2, 1)$ with $|n| = \sqrt{2^2 + (-2)^2 + 1^2} = 3$).

Dividing $|n \cdot (X_0 - X_{\text{ref}})|$ by $|n|$ gives the length of the orthogonal projection of $X_0 - X_{\text{ref}}$ onto the **unit normal vector** $\frac{n}{|n|}$. Because the shortest path from a point to a flat subspace (a line in $\mathbb{R}^2$ or a plane in $\mathbb{R}^3$) is always along the direction perpendicular to it—that is, along the normal direction—both distances equal the magnitude of the displacement component along $n$.

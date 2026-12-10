# Exercise 13. Intersection of a Sphere and a Plane

## Question

Given the sphere

$$
x^2 + y^2 + z^2 = 25
$$

and the plane $z = 3$, find the equation of the intersection curve and its radius. Then describe what happens for $z = c$ depending on $c$.

## Solution

### 1. Intersection with the Plane $z = 3$

Substituting $z = 3$ into the equation of the sphere $x^2 + y^2 + z^2 = 25$ gives

$$
x^2 + y^2 + 3^2 = 25
$$

$$
x^2 + y^2 + 9 = 25
$$

$$
x^2 + y^2 = 16
$$

Thus, in the plane $z = 3$, the intersection curve is the **circle** given by

$$
x^2 + y^2 = 16, \qquad z = 3
$$

Its **center** is $(0, 0, 3)$, and its **radius** is

$$
r = \sqrt{16} = 4
$$

### 2. General Cross-Sections $z = c$ Depending on $c$

For any horizontal plane $z = c$ ($c \in \mathbb{R}$), substituting $z = c$ into $x^2 + y^2 + z^2 = 25$ yields

$$
x^2 + y^2 = 25 - c^2
$$

Since $25 - c^2 \ge 0 \iff c^2 \le 25 \iff -5 \le c \le 5$, the cross-section behaves as follows:

* **For $|c| < 5$ (i.e., $-5 < c < 5$):** We have $25 - c^2 > 0$, so the intersection is a **circle** centered at $(0, 0, c)$ with radius

$$
r(c) = \sqrt{25 - c^2}
$$

  The radius is largest at the equator $c = 0$ ($r(0) = 5$) and decreases symmetrically toward $0$ as $|c|$ approaches $5$.

* **For $c = 5$ or $c = -5$ (i.e., $|c| = 5$):** We have $25 - c^2 = 0$, giving $x^2 + y^2 = 0$. The plane is **tangent** to the sphere, and the intersection reduces to a **single point**: $(0, 0, 5)$ for $c = 5$, or $(0, 0, -5)$ for $c = -5$.

* **For $|c| > 5$ (i.e., $c < -5$ or $c > 5$):** We have $25 - c^2 < 0$. Because $x^2 + y^2 \ge 0$ for all real $x, y$, there are no real solutions, so the intersection is the **empty set** (the plane lies completely outside the sphere).

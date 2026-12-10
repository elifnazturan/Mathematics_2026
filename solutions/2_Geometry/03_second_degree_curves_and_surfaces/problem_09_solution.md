# Exercise 9. Ellipsoid and Its Cross-Sections

## Question

Consider

$$
\frac{x^2}{9} + \frac{y^2}{4} + \frac{z^2}{16} = 1.
$$

Give the semiaxis lengths, describe the cross-section $z = 0$, and explain how the cross-sections $z = c$ change for $|c| < 4$.

## Solution

### 1. Semiaxis Lengths

Comparing the given equation with the canonical equation of an ellipsoid centered at the origin,

$$
\frac{x^2}{a^2} + \frac{y^2}{b^2} + \frac{z^2}{c_0^2} = 1,
$$

we identify $a^2 = 9$, $b^2 = 4$, and $c_0^2 = 16$. Taking positive square roots gives the three semiaxis lengths:

* **Semiaxis along the $x$-axis:** $a = \sqrt{9} = 3$
* **Semiaxis along the $y$-axis:** $b = \sqrt{4} = 2$
* **Semiaxis along the $z$-axis:** $c_0 = \sqrt{16} = 4$

Thus, the ellipsoid extends from $-3$ to $3$ along $x$, from $-2$ to $2$ along $y$, and from $-4$ to $4$ along $z$.

### 2. Description of the Cross-Section $z = 0$

Setting $z = 0$ in the ellipsoid equation gives

$$
\frac{x^2}{9} + \frac{y^2}{4} + \frac{0^2}{16} = 1 \implies \frac{x^2}{9} + \frac{y^2}{4} = 1 \quad (\text{in the } xy\text{-plane } z = 0)
$$

* **Geometric description:** This is an **ellipse** in the $xy$-plane centered at $(0, 0, 0)$ with semimajor axis $a = 3$ along the $x$-axis (vertices at $(\pm 3, 0, 0)$) and semiminor axis $b = 2$ along the $y$-axis (co-vertices at $(0, \pm 2, 0)$). It is the largest horizontal cross-section of the ellipsoid.

### 3. How the Cross-Sections $z = c$ Change for $|c| < 4$

Slicing the ellipsoid with a horizontal plane $z = c$ (where $|c| < 4$, so $1 - \frac{c^2}{16} > 0$) yields

$$
\frac{x^2}{9} + \frac{y^2}{4} = 1 - \frac{c^2}{16}
$$

Dividing both sides by $k(c) = 1 - \frac{c^2}{16} > 0$ puts the cross-section in canonical form:

$$
\frac{x^2}{9\left(1 - \frac{c^2}{16}\right)} + \frac{y^2}{4\left(1 - \frac{c^2}{16}\right)} = 1
$$

From this expression, we can trace how the horizontal cross-sections evolve as $c$ varies across $(-4, 4)$:

* **Shape and aspect ratio:** Every cross-section for $|c| < 4$ is a horizontal **ellipse** centered at $(0, 0, c)$ with semiaxes
  $$
  a(c) = 3\sqrt{1 - \frac{c^2}{16}} \qquad \text{and} \qquad b(c) = 2\sqrt{1 - \frac{c^2}{16}}
  $$
  Because the ratio $\frac{a(c)}{b(c)} = \frac{3}{2}$ is independent of $c$, all these ellipses are geometrically **similar** to the equator ellipse at $z = 0$.
* **Behavior as $|c|$ varies:**
  * At $c = 0$, the ellipse reaches its **maximum size** with semiaxes $a(0) = 3$ and $b(0) = 2$.
  * As $|c|$ increases from $0$ toward $4$ (moving upward toward $z = 4$ or downward toward $z = -4$), the scaling factor $\sqrt{1 - \frac{c^2}{16}}$ strictly decreases from $1$ toward $0$, so the ellipses **shrink smoothly and symmetrically**.
  * At the boundary values $c = \pm 4$ ($|c| = 4$), $1 - \frac{c^2}{16} = 0$, so the ellipse degenerates into the single polar points $(0, 0, 4)$ and $(0, 0, -4)$ (and for $|c| > 4$, the cross-section is empty).

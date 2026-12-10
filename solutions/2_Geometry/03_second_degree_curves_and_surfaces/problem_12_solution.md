# Exercise 12. Recognizing a Surface from Cross-Sections

## Question

A certain surface has the following properties:

* the cross-section $z = 0$ is a point,
* for $z > 0$, the cross-sections $z = \text{const}$ are circles with increasing radius,
* vertical cross-sections through the $Oz$ axis are parabolas.

Propose a simple equation for such a surface and justify your choice.

## Solution

### 1. Proposed Equation

A simple equation satisfying all three geometric conditions is the circular paraboloid

$$
z = x^2 + y^2
$$

### 2. Justification of Each Property

* **Cross-section $z = 0$ is a point:**

Setting $z = 0$ in $z = x^2 + y^2$ gives

$$
x^2 + y^2 = 0
$$

Since $x^2 \ge 0$ and $y^2 \ge 0$ for all real numbers $x$ and $y$, their sum is zero if and only if $x = 0$ and $y = 0$. Thus, the cross-section in the plane $z = 0$ is the single point $(0, 0, 0)$.

* **For $z > 0$, cross-sections $z = c$ are circles with increasing radius:**

Intersecting the surface with a horizontal plane $z = c$ where $c > 0$ gives

$$
x^2 + y^2 = c
$$

This is a circle centered on the $z$-axis at $(0, 0, c)$ with radius

$$
r(c) = \sqrt{c}
$$

Because $r(c) = \sqrt{c}$ is strictly increasing for $c > 0$, the radius grows steadily as $c$ increases (and for $c < 0$, $x^2 + y^2 = c$ has no real solutions, keeping the surface confined to $z \ge 0$).

* **Vertical cross-sections through the $Oz$ axis are parabolas:**

Any vertical plane passing through the $Oz$ axis makes an angle $\theta$ with the positive $x$-axis and can be parameterized along its horizontal radial axis $u \in \mathbb{R}$ by

$$
x = u \cos\theta, \qquad y = u \sin\theta
$$

Substituting these into $z = x^2 + y^2$ yields

$$
z = (u\cos\theta)^2 + (u\sin\theta)^2 = u^2(\cos^2\theta + \sin^2\theta) = u^2
$$

In every such vertical plane (for any angle $\theta$), the intersection with the surface is the parabola $z = u^2$ with vertex at the origin opening upward along the $Oz$ axis.

# Exercise 7. Classifying a Second-Degree Equation

## Question

Determine the type of object described by:

1. $4x^2 + 9y^2 = 36$,
2. $x^2 - y^2 = 1$,
3. $x^2 - 4y = 0$,
4. $x^2 + y^2 + 1 = 0$.

In the last case, explain why there are no real points.

## Solution

### 1. Equation 1: $4x^2 + 9y^2 = 36$

Dividing both sides by $36$ puts the equation into canonical form:

$$
\frac{4x^2}{36} + \frac{9y^2}{36} = 1 \implies \frac{x^2}{9} + \frac{y^2}{4} = 1
$$

* **Type of object:** **Ellipse** centered at the origin $(0, 0)$ (specifically, a horizontal ellipse with semi-major axis $a = 3$ along the $x$-axis and semi-minor axis $b = 2$ along the $y$-axis).

### 2. Equation 2: $x^2 - y^2 = 1$

This equation is already in canonical form $\frac{x^2}{1^2} - \frac{y^2}{1^2} = 1$:

* **Type of object:** **Hyperbola** centered at the origin $(0, 0)$ (specifically, a rectangular/equilateral horizontal hyperbola with semi-axes $a = 1$, $b = 1$, vertices at $(\pm 1, 0)$, and asymptotes $y = \pm x$).

### 3. Equation 3: $x^2 - 4y = 0$

Rearranging for $x^2$ gives the canonical parabola form:

$$
x^2 = 4y
$$

* **Type of object:** **Parabola** with vertex at the origin $(0, 0)$, opening upward along the positive $y$-axis (with focal parameter $p = 1$, focus $(0, 1)$, and directrix $y = -1$).

### 4. Equation 4: $x^2 + y^2 + 1 = 0$

Rewriting the equation as

$$
x^2 + y^2 = -1
$$

* **Type of object:** **Empty set** (no real geometric locus; sometimes referred to as an *imaginary circle*).
* **Why there are no real points:** For every pair of real numbers $(x, y) \in \mathbb{R}^2$, the squares satisfy $x^2 \ge 0$ and $y^2 \ge 0$. Consequently, their sum must always be nonnegative:

$$
x^2 + y^2 \ge 0
$$

Because $x^2 + y^2 \ge 0$ can never equal $-1 < 0$, no real coordinates $(x, y) \in \mathbb{R}^2$ satisfy $x^2 + y^2 + 1 = 0$.

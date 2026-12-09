# Exercise 3. Ellipse

## Question

For

$$
\frac{x^2}{25} + \frac{y^2}{9} = 1,
$$

find the semiaxis lengths, the intercepts with the coordinate axes, and make a sketch. Explain along which axis the ellipse is more stretched and how this is visible in the equation.

## Solution

### 1. Semiaxis Lengths

The equation is in the canonical form of an ellipse centered at the origin $(0, 0)$:

$$
\frac{x^2}{a^2} + \frac{y^2}{b^2} = 1
$$

Comparing denominators gives

$$
a^2 = 25 \implies a = \sqrt{25} = 5
$$

$$
b^2 = 9 \implies b = \sqrt{9} = 3
$$

Thus, the semiaxis lengths are $a = 5$ (along the $x$-axis) and $b = 3$ (along the $y$-axis).

### 2. Intercepts with the Coordinate Axes

* **$x$-intercepts (setting $y = 0$):**

$$
\frac{x^2}{25} + \frac{0^2}{9} = 1 \implies x^2 = 25 \implies x = \pm 5
$$

The $x$-intercepts (vertices) are $(5, 0)$ and $(-5, 0)$.

* **$y$-intercepts (setting $x = 0$):**

$$
\frac{0^2}{25} + \frac{y^2}{9} = 1 \implies y^2 = 9 \implies y = \pm 3
$$

The $y$-intercepts (co-vertices) are $(0, 3)$ and $(0, -3)$.

### 3. Sketch of the Ellipse

              y
              ^
          3 --+------ * ------
              |    /     \
              |  *         *
    ----------+-------+-------+----------> x
             -5       0       5
              |  *         *
              |    \     /
         -3 --+------ * ------

### 4. Direction of Greater Stretch and How It Appears in the Equation

The ellipse is more stretched **horizontally along the $x$-axis**.

This is visible directly in the equation by comparing the denominators under $x^2$ and $y^2$:

$$
25 > 9 \implies a = 5 > b = 3
$$

Because $x^2$ is divided by the larger number ($25$), $x$ can reach $\pm 5$ when $y = 0$, whereas $y$ only reaches $\pm 3$ when $x = 0$. Hence the horizontal semi-major axis ($5$) is longer than the vertical semi-minor axis ($3$).

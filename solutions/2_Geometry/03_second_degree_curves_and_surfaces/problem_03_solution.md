# Exercise 3. Ellipse

## Question

For

$$
\frac{x^2}{25} + \frac{y^2}{9} = 1,
$$

find the semiaxis lengths, the intercepts with the coordinate axes, and make a sketch. Explain along which axis the ellipse is more stretched and how this is visible in the equation.

## Solution

### 1. Semiaxis Lengths

Comparing the given equation with the canonical form of an ellipse centered at the origin

$$
\frac{x^2}{a^2} + \frac{y^2}{b^2} = 1,
$$

we identify $a^2 = 25$ and $b^2 = 9$:

* **Horizontal semiaxis length (along the $x$-axis):**

$$
a = \sqrt{25} = 5
$$

* **Vertical semiaxis length (along the $y$-axis):**

$$
b = \sqrt{9} = 3
$$

### 2. Intercepts with the Coordinate Axes

* **Intercepts with the $x$-axis ($y = 0$):**

$$
\frac{x^2}{25} + \frac{0^2}{9} = 1 \implies x^2 = 25 \implies x = \pm 5
$$

Thus, the $x$-intercepts are $(-5, 0)$ and $(5, 0)$.

* **Intercepts with the $y$-axis ($x = 0$):**

$$
\frac{0^2}{25} + \frac{y^2}{9} = 1 \implies y^2 = 9 \implies y = \pm 3
$$

Thus, the $y$-intercepts are $(0, 3)$ and $(0, -3)$.

### 3. Sketch of the Ellipse

Centered at the origin $(0, 0)$ with vertices $(\pm 5, 0)$ on the $x$-axis and $(0, \pm 3)$ on the $y$-axis:

                      y
                      ^
                    (0,3)
               .------*------.
            .-'       |       '-.
           /          |          \
      ----*-----------+-----------*----> x
       (-5,0)       (0,0)       (5,0)
           \          |          /
            '-.       |       .-'
               '------*------'
                   (0,-3)

### 4. Along Which Axis the Ellipse Is More Stretched

The ellipse is **more stretched along the horizontal $x$-axis** than along the vertical $y$-axis (its total width along $x$ is $2a = 10$, whereas its total height along $y$ is $2b = 6$).

**How this is visible in the equation:** In the canonical equation $\frac{x^2}{25} + \frac{y^2}{9} = 1$, the denominator under $x^2$ ($25$) is larger than the denominator under $y^2$ ($9$). Because each denominator represents the square of the corresponding semiaxis length ($a^2 = 25 > 9 = b^2$), a larger denominator beneath $x^2$ directly indicates a larger radius along the $x$-direction ($a = 5 > 3 = b$).

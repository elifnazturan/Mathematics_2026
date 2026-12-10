# Exercise 8. Sphere

## Question

Reduce

$$
x^2 + y^2 + z^2 - 4x + 2y - 6z - 2 = 0
$$

to canonical form. Find the center and radius. Give two points on the sphere and check them in the equation.

## Solution

### 1. Reducing to Canonical Form

Group the $x$-, $y$-, and $z$-terms together and move the constant term to the right-hand side:

$$
(x^2 - 4x) + (y^2 + 2y) + (z^2 - 6z) = 2
$$

Complete the square for each variable separately:

* For $x^2 - 4x$: add $\left(\frac{-4}{2}\right)^2 = (-2)^2 = 4$, giving $x^2 - 4x + 4 = (x - 2)^2$.
* For $y^2 + 2y$: add $\left(\frac{2}{2}\right)^2 = 1^2 = 1$, giving $y^2 + 2y + 1 = (y + 1)^2$.
* For $z^2 - 6z$: add $\left(\frac{-6}{2}\right)^2 = (-3)^2 = 9$, giving $z^2 - 6z + 9 = (z - 3)^2$.

Adding $4 + 1 + 9 = 14$ to both sides yields the canonical equation of the sphere:

$$
(x - 2)^2 + (y + 1)^2 + (z - 3)^2 = 2 + 4 + 1 + 9
$$

$$
(x - 2)^2 + (y + 1)^2 + (z - 3)^2 = 16
$$

### 2. Center and Radius

Comparing $(x - 2)^2 + (y + 1)^2 + (z - 3)^2 = 4^2$ with the standard sphere equation $(x - x_0)^2 + (y - y_0)^2 + (z - z_0)^2 = r^2$:

* **Center:** $C = (2, -1, 3)$
* **Radius:** $r = \sqrt{16} = 4$

### 3. Two Points on the Sphere and Verification

Moving by the radius $r = 4$ along the $x$-direction from the center $C = (2, -1, 3)$ gives two simple points on the sphere:

$$
P_1 = (2 + 4,\; -1,\; 3) = (6, -1, 3) \qquad \text{and} \qquad P_2 = (2 - 4,\; -1,\; 3) = (-2, -1, 3)
$$

**Checking $P_1 = (6, -1, 3)$:**

* *In canonical form:*

$$
(6 - 2)^2 + (-1 + 1)^2 + (3 - 3)^2 = 4^2 + 0^2 + 0^2 = 16
$$

* *In original general form:*

$$
6^2 + (-1)^2 + 3^2 - 4(6) + 2(-1) - 6(3) - 2 = 36 + 1 + 9 - 24 - 2 - 18 - 2 = 46 - 46 = 0
$$

**Checking $P_2 = (-2, -1, 3)$:**

* *In canonical form:*

$$
(-2 - 2)^2 + (-1 + 1)^2 + (3 - 3)^2 = (-4)^2 + 0^2 + 0^2 = 16
$$

* *In original general form:*

$$
(-2)^2 + (-1)^2 + 3^2 - 4(-2) + 2(-1) - 6(3) - 2 = 4 + 1 + 9 + 8 - 2 - 18 - 2 = 22 - 22 = 0
$$

Both points satisfy both forms of the equation.

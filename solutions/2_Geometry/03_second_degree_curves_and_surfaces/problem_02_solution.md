# Exercise 2. Circle by Completing the Square

## Question

Reduce

$$
x^2 + y^2 - 6x + 4y - 3 = 0
$$

to canonical form. Find the center and radius, then substitute two simple points from the circle into both forms of the equation.

## Solution

### 1. Reducing to Canonical Form by Completing the Square

Group the $x$-terms and $y$-terms and move the constant term to the right-hand side:

$$
(x^2 - 6x) + (y^2 + 4y) = 3
$$

Complete the square for each variable separately:

* For $x^2 - 6x$: $\left(\frac{-6}{2}\right)^2 = (-3)^2 = 9$.
* For $y^2 + 4y$: $\left(\frac{4}{2}\right)^2 = 2^2 = 4$.

Add $9 + 4 = 13$ to both sides of the equation:

$$
(x^2 - 6x + 9) + (y^2 + 4y + 4) = 3 + 9 + 4
$$

Factor each trinomial as a perfect square:

$$
(x - 3)^2 + (y + 2)^2 = 16
$$

This is the canonical equation $(x - h)^2 + (y - k)^2 = r^2$ of the circle.

### 2. Center and Radius

Comparing $(x - 3)^2 + (y + 2)^2 = 16$ with $(x - h)^2 + (y - k)^2 = r^2$:

* **Center:** $C = (h, k) = (3, -2)$
* **Radius:** $r = \sqrt{16} = 4$

### 3. Checking Two Simple Points in Both Forms of the Equation

Moving $r = 4$ units horizontally from the center $C = (3, -2)$ gives two simple points on the circle:

$$
P_1 = (3 + 4, -2) = (7, -2), \qquad P_2 = (3 - 4, -2) = (-1, -2)
$$

**Check for $P_1 = (7, -2)$:**

* **Canonical form $(x - 3)^2 + (y + 2)^2 = 16$:**

$$
(7 - 3)^2 + (-2 + 2)^2 = 4^2 + 0^2 = 16
$$

* **General form $x^2 + y^2 - 6x + 4y - 3 = 0$:**

$$
7^2 + (-2)^2 - 6(7) + 4(-2) - 3 = 49 + 4 - 42 - 8 - 3 = 0
$$

**Check for $P_2 = (-1, -2)$:**

* **Canonical form $(x - 3)^2 + (y + 2)^2 = 16$:**

$$
(-1 - 3)^2 + (-2 + 2)^2 = (-4)^2 + 0^2 = 16
$$

* **General form $x^2 + y^2 - 6x + 4y - 3 = 0$:**

$$
(-1)^2 + (-2)^2 - 6(-1) + 4(-2) - 3 = 1 + 4 + 6 - 8 - 3 = 0
$$

Both points satisfy both forms of the circle's equation.

# Exercise 6. Shifted Ellipse

## Question

Reduce

$$
4x^2 + 9y^2 - 16x + 18y - 11 = 0
$$

to canonical form. Give the center and semiaxis lengths. Check that substituting the coordinates of the center into the left-hand side gives a value consistent with the form you obtained.

## Solution

### 1. Reducing to Canonical Form by Completing the Square

Group the $x$-terms and $y$-terms together and move the constant term to the right-hand side:

$$
(4x^2 - 16x) + (9y^2 + 18y) = 11
$$

Factor out the leading coefficients from each group:

$$
4(x^2 - 4x) + 9(y^2 + 2y) = 11
$$

Complete the square inside each set of parentheses:

* For $x^2 - 4x$, add and subtract $\left(\frac{-4}{2}\right)^2 = 4$:
  $$
  x^2 - 4x = (x - 2)^2 - 4
  $$
* For $y^2 + 2y$, add and subtract $\left(\frac{2}{2}\right)^2 = 1$:
  $$
  y^2 + 2y = (y + 1)^2 - 1
  $$

Substitute these expressions back into the equation:

$$
4\left[(x - 2)^2 - 4\right] + 9\left[(y + 1)^2 - 1\right] = 11
$$

Expand and combine the constant terms:

$$
4(x - 2)^2 - 16 + 9(y + 1)^2 - 9 = 11
$$

$$
4(x - 2)^2 + 9(y + 1)^2 - 25 = 11
$$

$$
4(x - 2)^2 + 9(y + 1)^2 = 36
$$

Divide both sides by $36$ to obtain the canonical form of the shifted ellipse:

$$
\frac{(x - 2)^2}{9} + \frac{(y + 1)^2}{4} = 1
$$

### 2. Center and Semiaxis Lengths

Comparing $\frac{(x - 2)^2}{9} + \frac{(y + 1)^2}{4} = 1$ with the canonical shifted ellipse equation

$$
\frac{(x - x_0)^2}{a^2} + \frac{(y - y_0)^2}{b^2} = 1,
$$

we read off:

* **Center:** $(x_0, y_0) = (2, -1)$
* **Semiaxis lengths:**
  * Horizontal semi-major axis: $a = \sqrt{9} = 3$
  * Vertical semi-minor axis: $b = \sqrt{4} = 2$

### 3. Consistency Check at the Center $(2, -1)$

From our completed-square identity, the left-hand side of the original equation rewrites identically as

$$
4x^2 + 9y^2 - 16x + 18y - 11 = 4(x - 2)^2 + 9(y + 1)^2 - 36
$$

At the center $(x, y) = (2, -1)$, the canonical form predicts that the quadratic terms $4(x - 2)^2 + 9(y + 1)^2$ vanish, so the original left-hand side must equal $-36$. Substituting $(x, y) = (2, -1)$ directly into $4x^2 + 9y^2 - 16x + 18y - 11$:

$$
4(2)^2 + 9(-1)^2 - 16(2) + 18(-1) - 11 = 16 + 9 - 32 - 18 - 11 = -36
$$

The value $-36$ matches $-36 \cdot 1$, confirming that the canonical equation $\frac{(x - 2)^2}{9} + \frac{(y + 1)^2}{4} = 1$ is completely consistent with the original general equation.

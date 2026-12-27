# Problem 3. A Box Made of Cardboard

## Question

From a rectangular sheet of cardboard measuring $30\text{ cm} \times 40\text{ cm}$, squares of side length $x$ are cut from each corner and the sides are folded up to form an open box.

Write the volume as a function of $x$, determine the physically meaningful domain, and find the value of $x$ for which the volume is largest (along with the maximum volume).

## Solution

### 1. Volume as a Function of $x$

Cutting squares of side length $x$ from all four corners and folding the flaps upward produces an open box with:

* Height: $x$
* Width: $30 - 2x$
* Length: $40 - 2x$

Thus, the volume function is:

$$
V(x) = x(40 - 2x)(30 - 2x) = x(1200 - 140x + 4x^2) = 4x^3 - 140x^2 + 1200x.
$$

### 2. Physically Meaningful Domain

All dimensions of the box must be strictly positive:

* $x > 0$
* $30 - 2x > 0 \implies x < 15$
* $40 - 2x > 0 \implies x < 20$

Combining these inequalities gives the domain:

$$
x \in (0, 15).
$$

### 3. Finding the Maximizing Value of $x$

Differentiate $V(x)$ with respect to $x$:

$$
V'(x) = 12x^2 - 280x + 1200 = 4(3x^2 - 70x + 300).
$$

Set $V'(x) = 0$ and solve the quadratic equation using the quadratic formula:

$$
\Delta = (-70)^2 - 4(3)(300) = 4900 - 3600 = 1300 = 100 \cdot 13,
$$

$$
x = \frac{70 \pm 10\sqrt{13}}{6} = \frac{35 \pm 5\sqrt{13}}{3}.
$$

Approximating both roots (with $\sqrt{13} \approx 3.6056$):

* $x_1 = \frac{35 - 5\sqrt{13}}{3} \approx 5.657\text{ cm} \in (0, 15)$
* $x_2 = \frac{35 + 5\sqrt{13}}{3} \approx 17.676\text{ cm} \notin (0, 15)$

Only $x_1 = \frac{35 - 5\sqrt{13}}{3}$ lies in the domain.

### 4. Verification and Maximum Volume

Using the second derivative test:

$$
V''(x) = 24x - 280.
$$

At $x_1 \approx 5.657$:

$$
V''(x_1) \approx 24(5.657) - 280 \approx -144.2 < 0,
$$

which confirms a local (and global on $(0, 15)$) maximum.

Evaluating the maximum volume:

$$
V_{\max} = V\!\left(\frac{35 - 5\sqrt{13}}{3}\right) \approx 5.6574 \cdot (30 - 11.3148) \cdot (40 - 11.3148) \approx 3031.7\text{ cm}^3.
$$

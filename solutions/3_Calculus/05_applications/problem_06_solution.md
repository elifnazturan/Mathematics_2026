# Problem 6. Average Value of a Function

## Question

Compute the average value of the function

$$
f(x) = x^2
$$

on the interval $[0, 3]$.

Find a point $c \in [0, 3]$ for which $f(c)$ equals the average value, and interpret the result geometrically.

## Solution

### 1. Average Value of $f(x) = x^2$ on $[0, 3]$

By the Mean Value Theorem for Integrals, the average value of $f$ on $[a, b]$ is:

$$
f_{\text{avg}} = \frac{1}{b - a} \int_{a}^{b} f(x) \, dx.
$$

For $f(x) = x^2$ on $[0, 3]$:

$$
f_{\text{avg}} = \frac{1}{3 - 0} \int_{0}^{3} x^2 \, dx = \frac{1}{3} \left[ \frac{x^3}{3} \right]_{0}^{3} = \frac{1}{3} \cdot \frac{27}{3} = 3.
$$

### 2. Finding $c \in [0, 3]$ Such That $f(c) = f_{\text{avg}}$

Solve $f(c) = 3$ on $[0, 3]$:

$$
c^2 = 3 \implies c = \sqrt{3} \approx 1.732 \in [0, 3].
$$

*(The negative root $c = -\sqrt{3}$ is outside $[0, 3]$.)*

### 3. Geometric Interpretation

The definite integral $\int_{0}^{3} x^2 \, dx = 9$ is the area under the parabola $y = x^2$ over $[0, 3]$. The average value $f_{\text{avg}} = 3$ is the height of a rectangle over the same base $[0, 3]$ with the exact same area:

$$
\text{Area}_{\text{rect}} = (3 - 0) \cdot f_{\text{avg}} = 3 \cdot 3 = 9 = \int_{0}^{3} x^2 \, dx.
$$

At $c = \sqrt{3}$, the horizontal line $y = 3$ intersects the graph of $f(x) = x^2$, so the area lost above $y = 3$ on $(\sqrt{3}, 3]$ equals the area gained below $y = 3$ on $[0, \sqrt{3})$.

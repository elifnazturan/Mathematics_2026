# Problem 9. Definite Integral and Geometric Area

## Question

Compute

$$
\int_{-1}^{2} x \, dx.
$$

Then separately compute the areas of the parts below and above the $x$-axis. Explain the difference between the definite integral and the geometric area over the $x$-axis.

## Solution

### 1. Computing the Definite Integral

Using the power rule for antiderivatives, an antiderivative of $f(x) = x$ is $F(x) = \frac{x^2}{2}$. By the Fundamental Theorem of Calculus:

$$
\int_{-1}^{2} x \, dx = \left[ \frac{x^2}{2} \right]_{-1}^{2} = \frac{2^2}{2} - \frac{(-1)^2}{2} = \frac{4}{2} - \frac{1}{2} = \frac{3}{2} = 1.5.
$$

### 2. Areas Below and Above the $x$-Axis

The function $f(x) = x$ changes sign at $x = 0$:

* **For $-1 \le x \le 0$ (below the $x$-axis):** The region bounded by $y = x$, the $x$-axis, $x = -1$, and $x = 0$ is a right triangle with legs of length $1$. Its geometric area is:

$$
A_{\text{below}} = \int_{-1}^{0} |x| \, dx = \int_{-1}^{0} (-x) \, dx = \left[ -\frac{x^2}{2} \right]_{-1}^{0} = 0 - \left(-\frac{1}{2}\right) = \frac{1}{2}.
$$

* **For $0 \le x \le 2$ (above the $x$-axis):** The region bounded by $y = x$, the $x$-axis, $x = 0$, and $x = 2$ is a right triangle with legs of length $2$. Its geometric area is:

$$
A_{\text{above}} = \int_{0}^{2} |x| \, dx = \int_{0}^{2} x \, dx = \left[ \frac{x^2}{2} \right]_{0}^{2} = 2 - 0 = 2.
$$

Total geometric area:

$$
A_{\text{total}} = A_{\text{below}} + A_{\text{above}} = \frac{1}{2} + 2 = \frac{5}{2} = 2.5.
$$

### 3. Difference Between the Definite Integral and Geometric Area

* **Definite integral (signed accumulation):** $\int_{-1}^{2} x \, dx = A_{\text{above}} - A_{\text{below}} = 2 - \frac{1}{2} = \frac{3}{2}$. Regions below the $x$-axis contribute negatively.
* **Geometric area (unsigned magnitude):** $\int_{-1}^{2} |x| \, dx = A_{\text{above}} + A_{\text{below}} = 2 + \frac{1}{2} = \frac{5}{2}$. Both parts are added positively regardless of sign.

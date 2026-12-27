# Problem 10. Definite Integral and Checking the Result

## Question

Before performing the exact calculation, estimate the plausible range of values for the integral

$$
\int_{0}^{2} (x^2 + 1) \, dx,
$$

using

$$
1 \le x^2 + 1 \le 5
$$

on $[0, 2]$. Only then compute the integral exactly, compare the result with the earlier estimate, and explain what kinds of calculation errors such a check can detect.

## Solution

### 1. Estimating the Plausible Range

On the interval $[0, 2]$, the length of integration is $b - a = 2 - 0 = 2$. Using the monotonicity (comparison) property of definite integrals together with $1 \le x^2 + 1 \le 5$:

$$
\int_{0}^{2} 1 \, dx \le \int_{0}^{2} (x^2 + 1) \, dx \le \int_{0}^{2} 5 \, dx.
$$

Evaluating the bounding integrals:

$$
1 \cdot (2 - 0) \le \int_{0}^{2} (x^2 + 1) \, dx \le 5 \cdot (2 - 0)
$$

$$
2 \le \int_{0}^{2} (x^2 + 1) \, dx \le 10.
$$

Thus, the plausible range is $[2, 10]$.

### 2. Exact Calculation

An antiderivative of $f(x) = x^2 + 1$ is $F(x) = \frac{x^3}{3} + x$. By the Fundamental Theorem of Calculus:

$$
\int_{0}^{2} (x^2 + 1) \, dx = \left[ \frac{x^3}{3} + x \right]_{0}^{2} = \left(\frac{2^3}{3} + 2\right) - \left(\frac{0^3}{3} + 0\right) = \frac{8}{3} + 2 = \frac{14}{3} \approx 4.667.
$$

### 3. Comparison with the Estimate

The exact value $\frac{14}{3} \approx 4.667$ lies comfortably inside the estimated interval $[2, 10]$ (and is also close to the midpoint $6$, reflecting that $x^2 + 1$ spends more of $[0, 2]$ near the lower values).

### 4. What Errors This Check Can Detect

* **Gross arithmetic or sign errors** (for example, getting a negative number, $0$, or a value outside $[2, 10]$).
* **Misplaced decimal points or fraction slips** (for example, writing $\frac{14}{30}$ or $46.67$).
* **Incorrectly substituting limits of integration** (for example, forgetting to multiply by the interval width or swapping bounds in a way that pushes the result outside the envelope).

*(Limitation: A bound check cannot catch subtle errors that still land inside $[2, 10]$, such as a minor coefficient mistake in the antiderivative.)*

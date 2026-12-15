# Problem 2. Powers, Roots and Domain

## Question

For

$$
f(x) = 2\sqrt{x} - \frac{3}{x^2} + x^{3/2},
$$

1. Rewrite the function using powers,
2. Determine the domain,
3. Compute the derivative,
4. Compare the domain of the function with the domain of its derivative.

## Solution

### 1. Rewriting Using Powers

Expressing the square root and the reciprocal power in exponent form gives:

$$
\sqrt{x} = x^{1/2}, \qquad \frac{3}{x^2} = 3x^{-2}.
$$

Therefore, $f(x)$ can be written as:

$$
f(x) = 2x^{1/2} - 3x^{-2} + x^{3/2}.
$$

### 2. Domain of $f$

To find the domain of $f$:
* The terms $2\sqrt{x} = 2x^{1/2}$ and $x^{3/2}$ require $x \ge 0$ in real numbers.
* The term $-\frac{3}{x^2} = -3x^{-2}$ requires $x \neq 0$ so the denominator is nonzero.

Combining $x \ge 0$ and $x \neq 0$ gives the domain of $f$:

$$
D_f = (0, \infty) = \{x \in \mathbb{R} : x > 0\}.
$$

### 3. Computing the Derivative

Applying the power rule $\frac{d}{dx}\left(x^r\right) = r x^{r-1}$ term by term to $f(x) = 2x^{1/2} - 3x^{-2} + x^{3/2}$:

$$
f'(x) = 2 \cdot \frac{1}{2}x^{1/2 - 1} - 3(-2)x^{-2 - 1} + \frac{3}{2}x^{3/2 - 1}
$$

$$
f'(x) = x^{-1/2} + 6x^{-3} + \frac{3}{2}x^{1/2}
$$

Rewriting back with roots and positive exponents if desired:

$$
f'(x) = \frac{1}{\sqrt{x}} + \frac{6}{x^3} + \frac{3}{2}\sqrt{x}.
$$

### 4. Comparing the Domain of $f$ with the Domain of $f'$

Looking at each term of $f'(x)$:
* $x^{-1/2} = \frac{1}{\sqrt{x}}$ requires $x > 0$ (both $x \ge 0$ for the root and $x \neq 0$ since it is in the denominator).
* $6x^{-3} = \frac{6}{x^3}$ requires $x \neq 0$.
* $\frac{3}{2}x^{1/2} = \frac{3}{2}\sqrt{x}$ requires $x \ge 0$.

Thus, the domain of $f'$ is:

$$
D_{f'} = (0, \infty) = \{x \in \mathbb{R} : x > 0\}.
$$

* **Comparison:** The domain of $f'$ is **identical** to the domain of $f$ ($D_{f'} = D_f = (0, \infty)$). Because $f$ already excluded $x \le 0$ (due to the even root $\sqrt{x}$ and the denominator $x^2$), differentiating does not introduce any new restricted points, and $f$ is differentiable at every point of its domain $(0, \infty)$.

# Problem 2. Powers, Roots, and Domain

## Question

Compute

$$
\int \left(2\sqrt{x} + \frac{3}{x^2} - x^{1/3}\right) \, dx.
$$

First rewrite the terms as powers, identify the domain of the original expression, and verify the result by differentiating.

## Solution

### 1. Domain of the Original Expression

Examine each term of the integrand $f(x) = 2\sqrt{x} + \frac{3}{x^2} - x^{1/3}$:

* **$\sqrt{x}$:** Requires $x \ge 0$ (defined for all non-negative real numbers).
* **$\frac{3}{x^2}$:** Requires $x \neq 0$ (division by zero is undefined).
* **$x^{1/3} = \sqrt[3]{x}$:** Defined for all real numbers $x \in \mathbb{R}$.

Combining all three conditions ($x \ge 0$ and $x \neq 0$) gives the domain:

$$
\text{Domain of } f = (0, +\infty).
$$

### 2. Rewriting Each Term as a Power

Using exponent rules ($\sqrt{x} = x^{1/2}$ and $\frac{1}{x^2} = x^{-2}$):

$$
2\sqrt{x} + \frac{3}{x^2} - x^{1/3} = 2x^{1/2} + 3x^{-2} - x^{1/3}.
$$

### 3. Computing the Integral

Apply the power rule $\int x^n \, dx = \frac{x^{n+1}}{n+1} + C$ (for $n \neq -1$) term by term:

$$
\int \left(2x^{1/2} + 3x^{-2} - x^{1/3}\right) \, dx = 2 \cdot \frac{x^{1/2 + 1}}{\frac{1}{2} + 1} + 3 \cdot \frac{x^{-2 + 1}}{-2 + 1} - \frac{x^{1/3 + 1}}{\frac{1}{3} + 1} + C.
$$

Simplify the exponents and denominators:

$$
= 2 \cdot \frac{x^{3/2}}{\frac{3}{2}} + 3 \cdot \frac{x^{-1}}{-1} - \frac{x^{4/3}}{\frac{4}{3}} + C
$$

$$
= \frac{4}{3}x^{3/2} - \frac{3}{x} - \frac{3}{4}x^{4/3} + C.
$$

*(Note: This antiderivative is valid on the domain $(0, +\infty)$.)*

### 4. Verification by Differentiation

Let $F(x) = \frac{4}{3}x^{3/2} - 3x^{-1} - \frac{3}{4}x^{4/3} + C$. Differentiating term by term:

$$
F'(x) = \frac{4}{3} \cdot \frac{3}{2}x^{1/2} - 3(-1)x^{-2} - \frac{3}{4} \cdot \frac{4}{3}x^{1/3} + 0
$$

$$
= 2x^{1/2} + 3x^{-2} - x^{1/3}
$$

$$
= 2\sqrt{x} + \frac{3}{x^2} - x^{1/3}.
$$

Since $F'(x)$ matches the original integrand identically, the integration is correct.

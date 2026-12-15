# Problem 12. Several Rules at Once

## Question

For

$$
f(x) = (x^2 + 1)^3 e^x,
$$

compute the derivative. Before calculating, write down a plan: which rule applies to the whole expression and which rule applies to one of its factors. Finally, organize the result by factoring out common factors.

## Solution

### 1. Differentiation Plan

* **Whole expression:** The function $f(x) = u(x)v(x)$ is a product of two factors, $u(x) = (x^2 + 1)^3$ and $v(x) = e^x$, so the **product rule** $(uv)' = u'v + uv'$ applies to the expression as a whole.
* **First factor $u(x) = (x^2 + 1)^3$:** This factor is a composite function—an outer power function $(\cdot)^3$ applied to an inner quadratic function $g(x) = x^2 + 1$—so the **chain rule** (combined with the power rule) applies when differentiating $u(x)$.
* **Second factor $v(x) = e^x$:** This is the natural exponential function, whose derivative is simply $v'(x) = e^x$.

### 2. Computing the Derivative

First, differentiate $u(x) = (x^2 + 1)^3$ using the chain rule:

$$
u'(x) = 3(x^2 + 1)^2 \cdot \frac{d}{dx}(x^2 + 1) = 3(x^2 + 1)^2 (2x) = 6x(x^2 + 1)^2.
$$

For the second factor, $v'(x) = e^x$. Now apply the product rule $f'(x) = u'(x)v(x) + u(x)v'(x)$:

$$
f'(x) = 6x(x^2 + 1)^2 e^x + (x^2 + 1)^3 e^x.
$$

### 3. Factoring Common Factors

Both terms share the common factors $(x^2 + 1)^2$ and $e^x$. Factoring out $(x^2 + 1)^2 e^x$ gives:

$$
f'(x) = (x^2 + 1)^2 e^x \bigl[6x + (x^2 + 1)\bigr] = (x^2 + 1)^2 (x^2 + 6x + 1) e^x.
$$

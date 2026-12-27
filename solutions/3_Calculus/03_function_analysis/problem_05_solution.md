# Problem 5. An Exponential Function with a Maximum

## Question

Analyze the monotonicity and extrema of

$$
f(x) = xe^{-x}.
$$

Also investigate the behavior as $x \to \infty$ and explain how the limit affects the shape of the graph on the right.

## Solution

### 1. Domain and First Derivative

The function $f(x) = xe^{-x}$ is defined and differentiable for all real numbers $x \in \mathbb{R}$.

Applying the product rule $(uv)' = u'v + uv'$ with $u(x) = x$ and $v(x) = e^{-x}$ (where $u'(x) = 1$ and $v'(x) = -e^{-x}$):

$$
f'(x) = (1)e^{-x} + x(-e^{-x}) = (1 - x)e^{-x}.
$$

### 2. Critical Point, Monotonicity, and Extrema

Since $e^{-x} > 0$ for all $x \in \mathbb{R}$, the sign of $f'(x) = (1 - x)e^{-x}$ depends strictly on the factor $1 - x$.

Setting $f'(x) = 0$:

$$
1 - x = 0 \implies x = 1.
$$

Analyzing the sign of $f'(x)$ on both sides of $x = 1$:

* **For $x < 1$:** $1 - x > 0 \implies f'(x) > 0$, so $f$ is **strictly increasing** on $(-\infty, 1)$.
* **At $x = 1$:** $f'(1) = 0$, and $f'$ changes sign from positive to negative.
* **For $x > 1$:** $1 - x < 0 \implies f'(x) < 0$, so $f$ is **strictly decreasing** on $(1, +\infty)$.

Therefore, $f$ has a **local (and global) maximum** at $x = 1$. The maximum value is:

$$
f(1) = 1 \cdot e^{-1} = \frac{1}{e} \approx 0.3679.
$$

Thus, the maximum point is $\left(1, \frac{1}{e}\right)$.

### 3. Behavior as $x \to \infty$

To evaluate $\lim_{x \to \infty} xe^{-x}$, rewrite the expression as a quotient of the form $\frac{\infty}{\infty}$:

$$
\lim_{x \to \infty} xe^{-x} = \lim_{x \to \infty} \frac{x}{e^x}.
$$

Applying L'Hôpital's rule (differentiating the numerator and denominator with respect to $x$):

$$
\lim_{x \to \infty} \frac{x}{e^x} = \lim_{x \to \infty} \frac{1}{e^x} = 0.
$$

### 4. How the Limit Affects the Shape of the Graph on the Right

* **Horizontal asymptote:** Since $\lim_{x \to \infty} f(x) = 0$, the line $y = 0$ (the positive $x$-axis) is a **horizontal asymptote** as $x \to \infty$.
* **Positivity and decay:** For all $x > 0$, both $x > 0$ and $e^{-x} > 0$, so $f(x) > 0$. Combined with the fact that $f$ is strictly decreasing for $x > 1$, the graph falls smoothly after reaching its peak at $\left(1, \frac{1}{e}\right)$ and approaches the $x$-axis from above arbitrarily closely without ever touching or crossing it again.

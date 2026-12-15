# Exercise 13. Fundamental Trigonometric Limit

## Question

Using

$$
\lim_{x \to 0} \frac{\sin x}{x} = 1,
$$

compute

$$
\lim_{x \to 0} \frac{\sin 5x}{x}, \qquad \lim_{x \to 0} \frac{\sin 2x}{\sin 3x}.
$$

In each case, show how you reduce the expression to the fundamental limit.

## Solution

### 1. First Limit: $\lim_{x \to 0} \frac{\sin 5x}{x}$

Direct substitution at $x = 0$ gives the indeterminate form $\frac{0}{0}$. To match the pattern $\frac{\sin u}{u}$ with $u = 5x$, multiply and divide by $5$:

$$
\lim_{x \to 0} \frac{\sin 5x}{x} = \lim_{x \to 0} \left(5 \cdot \frac{\sin 5x}{5x}\right)
$$

Let $u = 5x$. As $x \to 0$, we also have $u \to 0$, so by the fundamental limit $\lim_{u \to 0} \frac{\sin u}{u} = 1$:

$$
\lim_{x \to 0} \left(5 \cdot \frac{\sin 5x}{5x}\right) = 5 \cdot \lim_{u \to 0} \frac{\sin u}{u} = 5 \cdot 1 = 5
$$

### 2. Second Limit: $\lim_{x \to 0} \frac{\sin 2x}{\sin 3x}$

Direct substitution at $x = 0$ again produces the indeterminate form $\frac{0}{0}$. For $x \neq 0$, divide both the numerator and the denominator by $x$ and adjust the factors to match $\frac{\sin u}{u}$:

$$
\lim_{x \to 0} \frac{\sin 2x}{\sin 3x} = \lim_{x \to 0} \frac{\frac{\sin 2x}{x}}{\frac{\sin 3x}{x}} = \lim_{x \to 0} \frac{2 \cdot \frac{\sin 2x}{2x}}{3 \cdot \frac{\sin 3x}{3x}}
$$

As $x \to 0$, both $2x \to 0$ and $3x \to 0$, so:

$$
\lim_{x \to 0} \frac{\sin 2x}{2x} = 1 \qquad \text{and} \qquad \lim_{x \to 0} \frac{\sin 3x}{3x} = 1
$$

Since the denominator limit is non-zero, applying the quotient rule for limits gives:

$$
\lim_{x \to 0} \frac{2 \cdot \frac{\sin 2x}{2x}}{3 \cdot \frac{\sin 3x}{3x}} = \frac{2 \cdot 1}{3 \cdot 1} = \frac{2}{3}
$$

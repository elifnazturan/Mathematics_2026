# Exercise 12. Exponential Function Limit

## Question

Compute

$$
\lim_{x \to 0} (1 + 3x)^{1/x}.
$$

Relate the result to the limit in Exercise 5 and show the appropriate transformation.

## Solution

### 1. Indeterminate Form and Appropriate Transformation

As $x \to 0$, the base $1 + 3x \to 1$ while the exponent $\frac{1}{x}$ grows without bound in magnitude ($\pm \infty$), giving the indeterminate form $1^{\pm \infty}$.

To match the standard pattern $\left(1 + \frac{1}{u}\right)^u$ from Exercise 5, introduce the substitution

$$
u = \frac{1}{3x} \implies 3x = \frac{1}{u} \quad \text{and} \quad \frac{1}{x} = 3u.
$$

As $x \to 0$, we have $|u| = \frac{1}{3|x|} \to \infty$ (specifically, $u \to +\infty$ as $x \to 0^+$ and $u \to -\infty$ as $x \to 0^-$).

### 2. Step-by-Step Computation

Rewriting $(1 + 3x)^{1/x}$ in terms of $u$ gives:

$$
(1 + 3x)^{1/x} = \left(1 + \frac{1}{u}\right)^{3u} = \left[\left(1 + \frac{1}{u}\right)^u\right]^3
$$

Taking the limit as $x \to 0$ (so that $|u| \to \infty$) and using the continuity of the power function $t \mapsto t^3$ for $t > 0$ yields:

$$
\lim_{x \to 0} (1 + 3x)^{1/x} = \lim_{|u| \to \infty} \left[\left(1 + \frac{1}{u}\right)^u\right]^3 = \left(\lim_{|u| \to \infty} \left(1 + \frac{1}{u}\right)^u\right)^3
$$

### 3. Connection to Exercise 5

In Exercise 5, we have the fundamental limit

$$
\lim_{n \to \infty} \left(1 + \frac{1}{n}\right)^n = e,
$$

which also extends to continuous variables as $|u| \to \infty$:

$$
\lim_{|u| \to \infty} \left(1 + \frac{1}{u}\right)^u = e.
$$

Substituting this value into our expression gives:

$$
\lim_{x \to 0} (1 + 3x)^{1/x} = e^3.
$$

The factor $3$ multiplying $x$ inside $(1 + 3x)$ speeds up the growth of the exponent relative to the shrinkage of the deviation from $1$ by a factor of $3$, raising the base $e$ to the third power, $e^3$.

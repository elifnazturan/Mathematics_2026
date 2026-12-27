# Problem 6. A Logarithmic Function

## Question

Analyze the domain, zero, and monotonicity of

$$
f(x) = \ln x - x + 1.
$$

Explain why the analysis must start with the domain.

## Solution

### 1. Why the Analysis Must Start with the Domain

Before differentiating, finding zeros, or determining intervals of increase and decrease, we must know where the function $f(x)$ is actually defined. For a logarithmic expression $\ln x$, the argument must be strictly positive ($x > 0$). If we skip the domain check, we might mistakenly analyze intervals where $f$ does not exist (such as $x \le 0$), or treat points like $x = -1$ as valid candidates simply because the derivative formula $\frac{1}{x} - 1$ happens to produce a real number there.

### 2. Domain

The terms $-x$ and $+1$ are defined for all real numbers, while $\ln x$ is defined only for $x > 0$. Therefore, the domain of $f$ is:

$$
D_f = (0, +\infty).
$$

### 3. Derivative and Monotonicity

Differentiating $f(x) = \ln x - x + 1$ on its domain $(0, +\infty)$ gives:

$$
f'(x) = \frac{1}{x} - 1 = \frac{1 - x}{x}.
$$

Setting $f'(x) = 0$ inside the domain $(0, +\infty)$:

$$
\frac{1 - x}{x} = 0 \implies 1 - x = 0 \implies x = 1.
$$

Since $x > 0$ throughout the domain, the denominator is always positive, and the sign of $f'(x)$ is determined entirely by the numerator $1 - x$:

* **For $0 < x < 1$:** $1 - x > 0 \implies f'(x) > 0$, so $f$ is **strictly increasing** on $(0, 1)$.
* **At $x = 1$:** $f'(1) = 0$, and $f'$ changes sign from positive to negative, so $f$ has a **local (and global) maximum** at $x = 1$.
* **For $x > 1$:** $1 - x < 0 \implies f'(x) < 0$, so $f$ is **strictly decreasing** on $(1, +\infty)$.

### 4. Finding the Zero of the Function

Evaluate the function at its global maximum $x = 1$:

$$
f(1) = \ln(1) - 1 + 1 = 0 - 1 + 1 = 0.
$$

Because $f$ is strictly increasing on $(0, 1)$ up to $f(1) = 0$ and strictly decreasing on $(1, +\infty)$ down from $f(1) = 0$, we have:

$$
f(x) < 0 \quad \text{for all } x \in (0, +\infty) \setminus \{1\}.
$$

Therefore, the function has a **unique zero at $x = 1$** (and touches the $x$-axis at $(1, 0)$ without ever crossing it).

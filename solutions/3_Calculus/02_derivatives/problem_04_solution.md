# Problem 4. A Quotient and Domain Control

## Question

For

$$
f(x) = \frac{x^2 + 1}{x - 1},
$$

determine the domain, compute the derivative, simplify the result, and explain why the restriction $x \neq 1$ remains important.

## Solution

### 1. Domain of $f(x)$

The function $f(x) = \frac{x^2 + 1}{x - 1}$ is a rational function whose numerator $x^2 + 1$ and denominator $x - 1$ are polynomials. It is defined for all real numbers $x$ except where the denominator equals zero:

$$
x - 1 = 0 \iff x = 1.
$$

Therefore, the domain of $f$ is

$$
D_f = \mathbb{R} \setminus \{1\} = (-\infty, 1) \cup (1, \infty).
$$

### 2. Computing and Simplifying the Derivative

Let $u(x) = x^2 + 1$ and $v(x) = x - 1$. Their derivatives are:

$$
u'(x) = 2x \qquad \text{and} \qquad v'(x) = 1.
$$

Applying the quotient rule $\left(\frac{u}{v}\right)' = \frac{u'v - uv'}{v^2}$ gives:

$$
f'(x) = \frac{(2x)(x - 1) - (x^2 + 1)(1)}{(x - 1)^2}.
$$

Expanding and simplifying the numerator:

$$
f'(x) = \frac{2x^2 - 2x - x^2 - 1}{(x - 1)^2} = \frac{x^2 - 2x - 1}{(x - 1)^2}.
$$

### 3. Why the Restriction $x \neq 1$ Remains Important

* **Domain of the derivative:** Although the simplified numerator $x^2 - 2x - 1$ is defined for all $x \in \mathbb{R}$, the denominator $(x - 1)^2$ is zero at $x = 1$. Thus $f'(x)$ is also defined only on $\mathbb{R} \setminus \{1\}$; a function cannot be differentiable at a point where it is not even defined.
* **Asymptotic and local behavior near $x = 1$:** For $f(x) = \frac{x^2 + 1}{x - 1}$, as $x \to 1$, the numerator approaches $1^2 + 1 = 2 \neq 0$ while the denominator approaches $0$, creating a vertical asymptote at $x = 1$ with $|f(x)| \to \infty$ and $|f'(x)| \to \infty$. Keeping $x \neq 1$ explicit prevents plugging $x = 1$ into $f'(x)$ and reminds us that the tangent slope is undefined—growing without bound—as $x$ approaches $1$.

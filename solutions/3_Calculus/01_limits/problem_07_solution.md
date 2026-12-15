# Exercise 7. Limit at a Point and Canceling a Factor

## Question

Compute

$$
\lim_{x \to 3} \frac{x^2 - 4x + 3}{x - 3}.
$$

Explain why the value of the function at $x = 3$ is not needed to compute the limit.

## Solution

### 1. Identifying the Indeterminate Form and Factoring

Direct substitution of $x = 3$ into the numerator and denominator yields:

$$
\frac{3^2 - 4(3) + 3}{3 - 3} = \frac{9 - 12 + 3}{0} = \frac{0}{0}
$$

Because this is an indeterminate form of type $\frac{0}{0}$, we factor the quadratic numerator to identify the common factor causing both parts to vanish at $x = 3$:

$$
x^2 - 4x + 3 = (x - 1)(x - 3)
$$

### 2. Step-by-Step Limit Computation

Substituting the factored numerator into the limit gives:

$$
\lim_{x \to 3} \frac{x^2 - 4x + 3}{x - 3} = \lim_{x \to 3} \frac{(x - 1)(x - 3)}{x - 3}
$$

In the definition of $\lim_{x \to 3} f(x)$, we consider values of $x$ arbitrarily close to $3$ with $x \neq 3$. Whenever $x \neq 3$, we have $x - 3 \neq 0$, so dividing both the numerator and denominator by $x - 3$ is completely valid:

$$
\lim_{x \to 3} \frac{(x - 1)(x - 3)}{x - 3} = \lim_{x \to 3} (x - 1)
$$

Now, since $g(x) = x - 1$ is a polynomial (and therefore continuous everywhere), we can evaluate the limit by direct substitution:

$$
\lim_{x \to 3} (x - 1) = 3 - 1 = 2
$$

### 3. Why the Function Value at $x = 3$ Is Not Needed

* **Behavior near $x = 3$, not at $x = 3$:** By definition, the limit $\lim_{x \to 3} f(x)$ depends solely on the values of $f(x)$ for $x$ in a punctured neighborhood of $3$ (that is, for $0 < |x - 3| < \delta$, where $x \neq 3$). The function does not even need to be defined at $x = 3$ for the limit to exist.
* **Agreement away from the hole:** For every $x \neq 3$, the original rational function $f(x) = \frac{x^2 - 4x + 3}{x - 3}$ takes the exact same values as the simpler linear function $g(x) = x - 1$. Geometrically, the graph of $f$ is the line $y = x - 1$ with a single removable hole at $(3, 2)$. Since $f(x) = g(x)$ everywhere around $x = 3$, both functions approach the same limiting height $2$ as $x \to 3$.

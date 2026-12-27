# Problem 5. The Same Substitution in a Different Context

## Question

Compute

$$
\int x e^{x^2} \, dx.
$$

First compare the structure with Problem 4 and explain what the two integrals have in common despite the different appearance of the functions.

## Solution

### 1. Comparing the Structure with Problem 4

In **Problem 4**, we evaluated:

$$
\int 2x(x^2 + 1)^4 \, dx.
$$

In **Problem 5**, we need to evaluate:

$$
\int x e^{x^2} \, dx.
$$

Despite looking very different (one involves a power of a polynomial, and the other involves an exponential function), both integrals share the **exact same composite structure** required for $u$-substitution:

$$
\int f(g(x)) \cdot g'(x) \, dx.
$$

* **In Problem 4:** The inner function is $g(x) = x^2 + 1$, its derivative is $g'(x) = 2x$, and the outer function is $f(u) = u^4$. The factor $2x$ is present explicitly.
* **In Problem 5:** The inner function is $g(x) = x^2$, its derivative is $g'(x) = 2x$, and the outer function is $f(u) = e^u$. The factor $x$ is present, which is a constant multiple ($\frac{1}{2}$) of $g'(x) = 2x$.

In both cases, the substitution works because the integrand contains a function of $x^2$ multiplied by a constant multiple of the derivative of $x^2$. The specific type of outer function (power vs. exponential) does not change the substitution mechanism.

### 2. Choosing the Substitution

Let

$$
u = x^2.
$$

Differentiating both sides with respect to $x$ gives:

$$
\frac{du}{dx} = 2x \implies du = 2x \, dx \implies x \, dx = \frac{1}{2} \, du.
$$

### 3. Computing the Integral

Substitute $u = x^2$ and $x \, dx = \frac{1}{2} \, du$ into the integral:

$$
\int x e^{x^2} \, dx = \int e^u \cdot \frac{1}{2} \, du = \frac{1}{2} \int e^u \, du.
$$

Since $\int e^u \, du = e^u + C$, we obtain:

$$
\frac{1}{2} e^u + C.
$$

Substituting back $u = x^2$ yields the final result:

$$
\int x e^{x^2} \, dx = \frac{1}{2} e^{x^2} + C.
$$

### 4. Verification by Differentiation

Differentiating the result using the chain rule:

$$
\frac{d}{dx}\left(\frac{1}{2} e^{x^2} + C\right) = \frac{1}{2} \cdot e^{x^2} \cdot (2x) + 0 = x e^{x^2}.
$$

This matches the original integrand exactly, confirming that the solution is correct.

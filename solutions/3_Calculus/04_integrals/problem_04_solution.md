# Problem 4. Reversing the Chain Rule by Substitution

## Question

Compute

$$
\int 2x(x^2 + 1)^4 \, dx.
$$

Before performing the calculation, identify a candidate for the new variable $u$ and show that its derivative appears in the integral. Finally, verify the result by differentiation.

## Solution

### 1. Choosing the Substitution $u$ and Identifying $du$

Before integrating, we look for a composite function whose inner expression has a derivative present as a factor in the integrand. In $2x(x^2 + 1)^4$, the inner expression is:

$$
u = x^2 + 1.
$$

Differentiating $u$ with respect to $x$ gives:

$$
\frac{du}{dx} = 2x \implies du = 2x \, dx.
$$

Notice that the factor $2x$ multiplying $(x^2 + 1)^4$ is **exactly** the derivative of $u = x^2 + 1$, so $2x \, dx$ appears directly in the integral.

### 2. Performing the Substitution and Integrating

Rewriting the integral in terms of $u$ and $du$:

$$
\int 2x(x^2 + 1)^4 \, dx = \int u^4 \, du.
$$

Applying the power rule for integration ($\int u^n \, du = \frac{u^{n+1}}{n+1} + C$ for $n \neq -1$):

$$
\int u^4 \, du = \frac{u^5}{5} + C,
$$

where $C \in \mathbb{R}$ is the constant of integration.

Substituting back $u = x^2 + 1$ yields the final answer:

$$
\int 2x(x^2 + 1)^4 \, dx = \frac{(x^2 + 1)^5}{5} + C.
$$

### 3. Verification by Differentiation

To verify the result, differentiate $\frac{(x^2 + 1)^5}{5} + C$ with respect to $x$ using the chain rule:

$$
\frac{d}{dx}\left[\frac{(x^2 + 1)^5}{5} + C\right] = \frac{1}{5} \cdot 5(x^2 + 1)^4 \cdot \frac{d}{dx}(x^2 + 1) + 0
$$

$$
= (x^2 + 1)^4 \cdot (2x) = 2x(x^2 + 1)^4.
$$

Since this matches the original integrand exactly, the result is verified.

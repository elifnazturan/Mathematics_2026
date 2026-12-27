# Problem 15. Recovering a Function from Its Derivative and a Condition

## Question

The function $F$ satisfies

$$
F'(x) = 2x e^{x^2}
$$

and

$$
F(0) = 3.
$$

1. Identify the method needed to find $F$.
2. Determine the entire family of functions with the given derivative.
3. Use the condition $F(0) = 3$ to determine the constant.
4. Verify the final result by differentiation and by substitution.

## Solution

### 1. Method Needed to Find $F$

We need **antidifferentiation (indefinite integration) using $u$-substitution** (reversing the chain rule), followed by applying the initial condition $F(0) = 3$ to fix the integration constant. In the integrand $2x e^{x^2}$, the factor $2x$ is the exact derivative of the inner exponent $x^2$.

### 2. Family of Functions with the Given Derivative

Let $u = x^2$, so that $du = 2x \, dx$. Substituting into the indefinite integral gives:

$$
F(x) = \int 2x e^{x^2} \, dx = \int e^u \, du = e^u + C = e^{x^2} + C, \qquad C \in \mathbb{R}.
$$

### 3. Determining the Constant from $F(0) = 3$

Substitute $x = 0$ into the family of functions:

$$
F(0) = e^{0^2} + C = 1 + C.
$$

Setting this equal to $3$:

$$
1 + C = 3 \implies C = 2.
$$

Thus, the unique function is:

$$
F(x) = e^{x^2} + 2.
$$

### 4. Verification

* **By differentiation (chain rule):**

$$
F'(x) = \frac{d}{dx}\left(e^{x^2} + 2\right) = e^{x^2} \cdot \frac{d}{dx}(x^2) + 0 = 2x e^{x^2}.
$$

* **By substitution into the initial condition:**

$$
F(0) = e^{0^2} + 2 = 1 + 2 = 3.
$$

Both conditions are satisfied.

# Problem 1. Antiderivative and Verification

## Question

For

$$
f(x) = 3x^2 - 4x + 5,
$$

find an antiderivative $F(x)$. Write down the entire family of antiderivatives, verify the result by differentiation, and explain the meaning of the constant $C$.

## Solution

### 1. Finding an Antiderivative $F(x)$

We apply the power rule for antiderivatives term by term:

$$
\int x^n \, dx = \frac{x^{n+1}}{n+1} + C \qquad (n \neq -1).
$$

Integrating each term of $f(x) = 3x^2 - 4x + 5$:

* $\displaystyle \int 3x^2 \, dx = 3 \cdot \frac{x^3}{3} = x^3$
* $\displaystyle \int (-4x) \, dx = -4 \cdot \frac{x^2}{2} = -2x^2$
* $\displaystyle \int 5 \, dx = 5x$

Combining these terms gives one particular antiderivative:

$$
F(x) = x^3 - 2x^2 + 5x.
$$

### 2. The Entire Family of Antiderivatives

Because the derivative of any constant is zero, adding an arbitrary real constant $C \in \mathbb{R}$ to $F(x)$ produces another valid antiderivative. Therefore, the entire family of antiderivatives (the indefinite integral) is:

$$
\int (3x^2 - 4x + 5) \, dx = x^3 - 2x^2 + 5x + C, \qquad C \in \mathbb{R}.
$$

### 3. Verification by Differentiation

To verify the result, differentiate $x^3 - 2x^2 + 5x + C$ with respect to $x$:

$$
\frac{d}{dx}\bigl(x^3 - 2x^2 + 5x + C\bigr) = 3x^2 - 2(2x) + 5 + 0 = 3x^2 - 4x + 5 = f(x).
$$

Since the derivative recovers the original function $f(x)$, the antiderivative is correct.

### 4. Meaning of the Constant $C$

* **Algebraic meaning:** Differentiation eliminates constant terms ($\frac{d}{dx}(C) = 0$), so infinitely many functions—differing only by an additive constant—share the exact same derivative $f(x)$. The constant $C$ represents this lost constant information.
* **Geometric meaning:** Changing the value of $C$ shifts the graph of $F(x) = x^3 - 2x^2 + 5x$ vertically up or down without altering its shape or the slope of its tangent line at any given $x$. To determine a unique value of $C$, an additional condition (such as an initial value $F(x_0) = y_0$) is required.

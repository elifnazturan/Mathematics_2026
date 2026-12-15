# Problem 1. Derivative of a Polynomial and Slope of the Tangent Line

## Question

For

$$
f(x) = 3x^5 - 2x^3 + 7x - 4,
$$

find $f'(x)$. Then compute $f'(0)$ and $f'(1)$. State the signs of the obtained values and explain what they tell us about the slope of the line tangent to the graph at these two points.

## Solution

### 1. Finding $f'(x)$

Differentiating $f(x) = 3x^5 - 2x^3 + 7x - 4$ term by term using the power rule $\frac{d}{dx}(x^n) = nx^{n-1}$, the constant multiple rule, and the fact that the derivative of a constant is $0$:

$$
f'(x) = \frac{d}{dx}\left(3x^5\right) - \frac{d}{dx}\left(2x^3\right) + \frac{d}{dx}(7x) - \frac{d}{dx}(4)
$$

$$
f'(x) = 3 \cdot 5x^4 - 2 \cdot 3x^2 + 7 \cdot 1 - 0 = 15x^4 - 6x^2 + 7
$$

### 2. Computing $f'(0)$ and $f'(1)$

Substituting $x = 0$ into $f'(x)$:

$$
f'(0) = 15(0)^4 - 6(0)^2 + 7 = 7
$$

Substituting $x = 1$ into $f'(x)$:

$$
f'(1) = 15(1)^4 - 6(1)^2 + 7 = 15 - 6 + 7 = 16
$$

### 3. Signs and Geometric Meaning for the Tangent Line

* **At $x = 0$:** $f'(0) = 7 > 0$ (**positive**). The tangent line to the graph of $f$ at $(0, -4)$ has a positive slope of $7$, meaning it rises as $x$ increases and the function is increasing near $x = 0$.
* **At $x = 1$:** $f'(1) = 16 > 0$ (**positive**). The tangent line to the graph of $f$ at $(1, 4)$ also has a positive slope of $16$—steeper than at $x = 0$—meaning the tangent line rises more sharply as $x$ increases and the function is increasing even faster near $x = 1$.

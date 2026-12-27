# Problem 13. An Integral with a Variable Upper Limit

## Question

Let

$$
F(x) = \int_{0}^{x} (t^2 + 1) \, dt.
$$

Find $F(x)$, compute $F'(x)$, and compare the result with the integrand. Explain in your own words how the height of the function defines the local rate of change of the accumulated area.

## Solution

### 1. Computing $F(x)$

Using the Fundamental Theorem of Calculus, an antiderivative of $g(t) = t^2 + 1$ is $G(t) = \frac{t^3}{3} + t$. Evaluating between $t = 0$ and $t = x$:

$$
F(x) = \int_{0}^{x} (t^2 + 1) \, dt = \left[ \frac{t^3}{3} + t \right]_{0}^{x} = \left(\frac{x^3}{3} + x\right) - \left(\frac{0^3}{3} + 0\right) = \frac{x^3}{3} + x.
$$

### 2. Computing $F'(x)$ and Comparing with the Integrand

Differentiating $F(x)$ with respect to $x$:

$$
F'(x) = \frac{d}{dx}\left(\frac{x^3}{3} + x\right) = x^2 + 1.
$$

The derivative $F'(x) = x^2 + 1$ matches the integrand $g(x) = x^2 + 1$ exactly, confirming the first part of the Fundamental Theorem of Calculus: $\frac{d}{dx}\int_{0}^{x} g(t) \, dt = g(x)$.

### 3. Geometric Meaning: Height as Local Rate of Change of Accumulated Area

When $x$ increases by a tiny amount $\Delta x$, the accumulated area under the curve changes by $\Delta F \approx F(x + \Delta x) - F(x)$. Geometrically, this slice is approximately a thin rectangle of width $\Delta x$ and height $g(x) = x^2 + 1$, so $\Delta F \approx g(x)\,\Delta x$. Dividing by $\Delta x$ and taking the limit as $\Delta x \to 0$ gives $F'(x) = g(x)$ — meaning the height of the curve at $x$ directly sets how fast the accumulated area grows at that point.

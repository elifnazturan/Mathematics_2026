# Problem 8. Two Exponential Functions

## Question

For

$$
f(x) = e^{2x - 3} + 5^x,
$$

compute the derivative. Explain why the factor $2$ appears in the first term and why $\ln 5$ appears in the second.

## Solution

### 1. Computing the Derivative

Differentiate $f(x) = e^{2x - 3} + 5^x$ term by term:

* For the first term, $g(x) = e^{2x - 3}$, apply the chain rule with outer function $e^u$ and inner function $u(x) = 2x - 3$ (whose derivative is $u'(x) = 2$):

$$
\frac{d}{dx}\left(e^{2x - 3}\right) = e^{2x - 3} \cdot \frac{d}{dx}(2x - 3) = 2e^{2x - 3}.
$$

* For the second term, $h(x) = 5^x$, use the derivative rule for a general exponential function $\frac{d}{dx}(a^x) = a^x \ln a$ with $a = 5$:

$$
\frac{d}{dx}\left(5^x\right) = 5^x \ln 5.
$$

Combining both terms gives the derivative:

$$
f'(x) = 2e^{2x - 3} + 5^x \ln 5.
$$

### 2. Why the Factor $2$ Appears in the First Term and $\ln 5$ Appears in the Second

* **Why $2$ appears in $2e^{2x - 3}$ (Chain Rule on the inner exponent):** The natural exponential $e^u$ is its own derivative with respect to $u$, but here the exponent is a linear function $u(x) = 2x - 3$ rather than $x$ alone. As $x$ changes, $u(x)$ changes twice as fast ($\frac{du}{dx} = 2$). By the chain rule, multiplying the outer derivative $e^{2x - 3}$ by the inner derivative $2$ produces the factor $2$.
* **Why $\ln 5$ appears in $5^x \ln 5$ (Non-natural base $5$ vs. base $e$):** Rewriting $5^x$ in terms of the natural base $e$ gives $5^x = e^{x \ln 5}$. Differentiating with the chain rule yields

$$
\frac{d}{dx}\left(e^{x \ln 5}\right) = e^{x \ln 5} \cdot \frac{d}{dx}(x \ln 5) = 5^x \ln 5.
$$

Because the base is $5$ rather than $e$, the constant $\ln 5$ enters as the scale factor converting the natural growth rate of $e^t$ to base $5$ (whereas for base $e$, $\ln e = 1$, so no extra logarithm factor appears).

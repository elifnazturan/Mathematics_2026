# Problem 5. The Chain Rule as Working Through Layers

## Question

For

$$
f(x) = (3x^2 - 2x + 1)^5,
$$

identify the inner and outer functions, compute their derivatives, and combine the result according to the chain rule. Explain the origin of the additional factor.

## Solution

### 1. Inner and Outer Functions and Their Derivatives

Write $f(x)$ as a composition $f(x) = g(u(x))$ by peeling the expression from outside to inside:

* **Inner function:** $u(x) = 3x^2 - 2x + 1$
* **Outer function:** $g(u) = u^5$

Differentiating each layer with respect to its own variable gives:

$$
\frac{du}{dx} = u'(x) = 6x - 2
$$

$$
\frac{dg}{du} = g'(u) = 5u^4
$$

### 2. Combining via the Chain Rule

By the chain rule, $\frac{df}{dx} = \frac{dg}{du} \cdot \frac{du}{dx}$ (or $f'(x) = g'(u(x)) \cdot u'(x)$):

$$
f'(x) = 5\bigl(3x^2 - 2x + 1\bigr)^4 \cdot (6x - 2)
$$

Factoring out $2$ from $(6x - 2)$ gives the simplified form:

$$
f'(x) = 10(3x - 1)(3x^2 - 2x + 1)^4.
$$

### 3. Origin of the Additional Factor

* **What the additional factor is:** The additional factor is $u'(x) = 6x - 2$ (multiplying the outer derivative $5(3x^2 - 2x + 1)^4$).
* **Why it appears:** Changing $x$ by a small amount $\Delta x$ first changes the inner quantity $u = 3x^2 - 2x + 1$ by $\Delta u \approx u'(x)\,\Delta x$. That change in $u$ then drives a change $\Delta f \approx g'(u)\,\Delta u \approx g'(u(x)) \cdot u'(x)\,\Delta x$ in the outer fifth-power layer. Dividing by $\Delta x$ and letting $\Delta x \to 0$ scales the rate of change of the outer layer by the inner rate of change $u'(x) = 6x - 2$; omitting it would ignore how fast the inside expression itself varies with $x$.

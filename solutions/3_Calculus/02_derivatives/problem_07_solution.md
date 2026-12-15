# Problem 7. A Trigonometric Composition

## Question

For

$$
f(x) = \sin(x^2 + 1),
$$

compute the derivative. Explicitly identify the outer function, the inner function, and the derivative of the inner function. Finally, determine the sign of $f'(0)$.

## Solution

### 1. Identifying the Inner Function, Outer Function, and Inner Derivative

The function $f(x) = \sin(x^2 + 1)$ is a composite function $(g \circ h)(x) = g(h(x))$:

* **Inner function:** $u = h(x) = x^2 + 1$
* **Outer function:** $g(u) = \sin u$
* **Derivative of the inner function:** $h'(x) = \frac{d}{dx}(x^2 + 1) = 2x$

### 2. Computing the Derivative Using the Chain Rule

Since the derivative of the outer function is $g'(u) = \cos u$, applying the chain rule $(g(h(x)))' = g'(h(x)) \cdot h'(x)$ gives:

$$
f'(x) = \cos(x^2 + 1) \cdot \frac{d}{dx}(x^2 + 1)
$$

$$
f'(x) = 2x\cos(x^2 + 1)
$$

### 3. Sign of $f'(0)$

Substituting $x = 0$ into $f'(x) = 2x\cos(x^2 + 1)$ gives:

$$
f'(0) = 2(0)\cos(0^2 + 1) = 0 \cdot \cos(1) = 0
$$

Because $f'(0) = 0$, the value is **neither positive nor negative** (it equals **zero**), meaning the tangent line to the graph of $f$ at $(0, \sin 1)$ is horizontal.

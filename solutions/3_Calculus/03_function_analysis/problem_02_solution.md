# Problem 2. A Parabola from the Perspective of Derivatives

## Question

For $f(x) = x^2 - 4x + 1$, find the minimum using the derivative. Compare the result with the vertex formula and explain why both approaches lead to the same point.

## Solution

### 1. Finding the Minimum Using the Derivative

First, compute the first derivative of $f(x) = x^2 - 4x + 1$:

$$
f'(x) = \frac{d}{dx}(x^2) - \frac{d}{dx}(4x) + \frac{d}{dx}(1) = 2x - 4.
$$

Set the first derivative equal to zero to find the critical point:

$$
f'(x) = 0 \implies 2x - 4 = 0 \implies 2x = 4 \implies x = 2.
$$

To confirm that $x = 2$ corresponds to a minimum, check the sign of $f'(x)$ (or use the second derivative test):

* **First derivative test:**
  * For $x < 2$: $f'(x) = 2x - 4 < 0$ (the function is decreasing).
  * For $x > 2$: $f'(x) = 2x - 4 > 0$ (the function is increasing).
* **Second derivative test:** $f''(x) = 2 > 0$, so the graph is concave up everywhere, confirming a global minimum at $x = 2$.

Now compute the minimum value of the function at $x = 2$:

$$
f(2) = 2^2 - 4(2) + 1 = 4 - 8 + 1 = -3.
$$

Thus, the minimum point is $(2, -3)$, with minimum value $-3$.

### 2. Comparison with the Vertex Formula

For a general quadratic function $f(x) = ax^2 + bx + c$ with $a > 0$, the $x$-coordinate of the vertex (where the minimum occurs) is given by:

$$
x_v = -\frac{b}{2a}.
$$

In $f(x) = x^2 - 4x + 1$, we have $a = 1$, $b = -4$, and $c = 1$:

$$
x_v = -\frac{-4}{2(1)} = \frac{4}{2} = 2.
$$

Evaluating $f$ at $x_v = 2$ gives:

$$
y_v = f(2) = 2^2 - 4(2) + 1 = -3.
$$

Both methods yield the exact same minimum point: **$(2, -3)$**.

### 3. Why Both Approaches Lead to the Same Point

* **Algebraic origin:** Differentiating the general quadratic function $f(x) = ax^2 + bx + c$ gives $f'(x) = 2ax + b$. Setting $f'(x) = 0$ yields $2ax + b = 0$, which solves directly to

$$
x = -\frac{b}{2a}.
$$

The vertex formula is literally the solution to $f'(x) = 0$ for a general parabola.
* **Geometric meaning:** The vertex of a parabola is the unique turning point where the curve stops falling and starts rising, which is also where the tangent line is horizontal (slope $0$). Therefore, finding the vertex algebraically and finding where the derivative equals zero locate the exact same point on the graph.

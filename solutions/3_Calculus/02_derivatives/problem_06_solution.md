# Problem 6. Product Rule and Trigonometry

## Question

For

$$
f(x) = x\sin x + \cos x,
$$

compute the derivative and simplify the result. Then compute $f'(0)$ and interpret the direction of the tangent line at that point.

## Solution

### 1. Computing and Simplifying the Derivative

Differentiate $f(x) = x\sin x + \cos x$ term by term. For the first term $x\sin x$, apply the product rule $(uv)' = u'v + uv'$ with $u(x) = x$ and $v(x) = \sin x$:

$$
f'(x) = \frac{d}{dx}(x\sin x) + \frac{d}{dx}(\cos x)
$$

$$
f'(x) = \left[\frac{d}{dx}(x) \cdot \sin x + x \cdot \frac{d}{dx}(\sin x)\right] + \frac{d}{dx}(\cos x)
$$

Since $\frac{d}{dx}(x) = 1$, $\frac{d}{dx}(\sin x) = \cos x$, and $\frac{d}{dx}(\cos x) = -\sin x$, we obtain:

$$
f'(x) = (1 \cdot \sin x + x\cos x) - \sin x
$$

Canceling $\sin x - \sin x = 0$ simplifies the derivative to:

$$
f'(x) = x\cos x.
$$

### 2. Computing $f'(0)$

Substitute $x = 0$ into the simplified derivative $f'(x) = x\cos x$:

$$
f'(0) = 0 \cdot \cos(0) = 0 \cdot 1 = 0.
$$

### 3. Geometric Interpretation of the Tangent Line at $x = 0$

* **Slope equal to zero:** Since $f'(0) = 0$, the line tangent to the graph of $f$ at $(0, f(0)) = (0, 1)$ has slope $m = 0$.
* **Direction of the tangent line:** A slope of $0$ means the tangent line is **horizontal** (parallel to the $x$-axis), neither rising nor falling as $x$ increases through $0$. Locally around $x = 0$, the curve levels off horizontally at height $y = 1$ (in fact, since $f''(0) = \cos(0) - 0\sin(0) = 1 > 0$, this horizontal tangent corresponds to a local minimum at $(0, 1)$).

# Problem 9. A Logarithm and the Chain Rule

## Question

For

$$
f(x) = \ln(x^2 + 1),
$$

compute the derivative. Then determine the sign of $f'(x)$ for $x < 0$, $x = 0$, and $x > 0$, and describe qualitatively how the function behaves around zero.

## Solution

### 1. Computing the Derivative Using the Chain Rule

Let the outer function be $g(u) = \ln(u)$ and the inner function be $u(x) = x^2 + 1$, so that $f(x) = g(u(x))$. Their derivatives are:

$$
g'(u) = \frac{1}{u} \qquad \text{and} \qquad u'(x) = 2x.
$$

Applying the chain rule $\frac{d}{dx}g(u(x)) = g'(u(x)) \cdot u'(x)$ gives:

$$
f'(x) = \frac{1}{x^2 + 1} \cdot (2x) = \frac{2x}{x^2 + 1}.
$$

### 2. Sign of $f'(x)$ for $x < 0$, $x = 0$, and $x > 0$

Notice that the denominator satisfies $x^2 + 1 \ge 1 > 0$ for every real number $x$, so the sign of $f'(x) = \frac{2x}{x^2 + 1}$ is completely determined by the numerator $2x$:

* **For $x < 0$:** We have $2x < 0$ and $x^2 + 1 > 0$, so $f'(x) < 0$ (**negative**).
* **At $x = 0$:** We have $2(0) = 0$ and $0^2 + 1 = 1$, so $f'(0) = 0$ (**zero**).
* **For $x > 0$:** We have $2x > 0$ and $x^2 + 1 > 0$, so $f'(x) > 0$ (**positive**).

### 3. Qualitative Behavior of the Function Around Zero

* **Decreasing on the left ($x < 0$):** Because $f'(x) < 0$ for $x < 0$, the function $f(x) = \ln(x^2 + 1)$ is strictly decreasing as $x$ approaches $0$ from the left.
* **Horizontal tangent and local minimum at $x = 0$:** Because $f'(0) = 0$, the tangent line at $(0, \ln 1) = (0, 0)$ is horizontal. Since $f'(x)$ changes sign from negative ($x < 0$) to positive ($x > 0$) at $x = 0$, the function has a strict local (and global) minimum at $x = 0$ with value $f(0) = 0$.
* **Increasing on the right ($x > 0$):** Because $f'(x) > 0$ for $x > 0$, the function is strictly increasing as $x$ moves away from $0$ to the right.

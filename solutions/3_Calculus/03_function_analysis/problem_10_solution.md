# Problem 10. Complete Function Analysis

## Question

Perform a complete analysis of

$$f(x) = \frac{x}{x^2 + 1}.$$

Include the domain, symmetry, zeros, limits, monotonicity, extrema, and convexity. Finally, create a sketch based solely on this information.

## Solution

### 1. Domain

The denominator $x^2 + 1$ satisfies $x^2 + 1 \ge 1 > 0$ for all real numbers $x$. Therefore, the function is defined, continuous, and infinitely differentiable on the entire real line:

$$\text{Domain of } f = \mathbb{R} = (-\infty, +\infty).$$

### 2. Symmetry

Evaluate $f(-x)$:

$$f(-x) = \frac{-x}{(-x)^2 + 1} = -\frac{x}{x^2 + 1} = -f(x).$$

Therefore, $f$ is an **odd function**, and its graph is symmetric with respect to the origin $(0, 0)$.

### 3. Zeros and Intercepts

Set $f(x) = 0$:

$$\frac{x}{x^2 + 1} = 0 \implies x = 0.$$

* **$x$-intercept:** $(0, 0)$.
* **$y$-intercept:** $f(0) = 0$, so $(0, 0)$.

### 4. Limits and Asymptotes

There are no vertical asymptotes because the domain is $\mathbb{R}$. For the end behavior as $x \to \pm\infty$, divide numerator and denominator by $x^2$:

$$\lim_{x \to +\infty} \frac{x}{x^2 + 1} = \lim_{x \to +\infty} \frac{\frac{1}{x}}{1 + \frac{1}{x^2}} = 0,$$

$$\lim_{x \to -\infty} \frac{x}{x^2 + 1} = \lim_{x \to -\infty} \frac{\frac{1}{x}}{1 + \frac{1}{x^2}} = 0.$$

Thus, the line **$y = 0$** (the $x$-axis) is a **horizontal asymptote** in both directions. Moreover:

* For $x > 0$, $f(x) > 0$ (the graph approaches $y = 0$ from above as $x \to +\infty$).
* For $x < 0$, $f(x) < 0$ (the graph approaches $y = 0$ from below as $x \to -\infty$).

### 5. First Derivative, Monotonicity, and Extrema

Apply the quotient rule to $f(x) = \frac{x}{x^2 + 1}$:

$$f'(x) = \frac{(1)(x^2 + 1) - x(2x)}{(x^2 + 1)^2} = \frac{1 - x^2}{(x^2 + 1)^2} = \frac{(1 - x)(1 + x)}{(x^2 + 1)^2}.$$

Since $(x^2 + 1)^2 > 0$ for all $x \in \mathbb{R}$, the sign of $f'(x)$ is determined solely by $1 - x^2$. Setting $f'(x) = 0$ gives the critical points:

$$1 - x^2 = 0 \implies x = -1 \qquad \text{and} \qquad x = 1.$$

Sign analysis of $f'(x)$:

* **For $x < -1$:** $1 - x^2 < 0 \implies f'(x) < 0$ ($f$ is **strictly decreasing** on $(-\infty, -1)$).
* **For $-1 < x < 1$:** $1 - x^2 > 0 \implies f'(x) > 0$ ($f$ is **strictly increasing** on $(-1, 1)$).
* **For $x > 1$:** $1 - x^2 < 0 \implies f'(x) < 0$ ($f$ is **strictly decreasing** on $(1, +\infty)$).

Extrema:

* At $x = -1$, $f'(x)$ changes from negative to positive $\implies$ **local (and global) minimum** at $\left(-1, -\frac{1}{2}\right)$, since $f(-1) = \frac{-1}{1 + 1} = -\frac{1}{2}$.
* At $x = 1$, $f'(x)$ changes from positive to negative $\implies$ **local (and global) maximum** at $\left(1, \frac{1}{2}\right)$, since $f(1) = \frac{1}{1 + 1} = \frac{1}{2}$.

### 6. Second Derivative, Convexity, and Inflection Points

Differentiate $f'(x) = \frac{1 - x^2}{(x^2 + 1)^2}$ using the quotient rule:

$$f''(x) = \frac{(-2x)(x^2 + 1)^2 - (1 - x^2) \cdot 2(x^2 + 1)(2x)}{(x^2 + 1)^4}.$$

Factor out $2x(x^2 + 1)$ from the numerator and cancel one factor of $(x^2 + 1)$:

$$f''(x) = \frac{2x\bigl[-(x^2 + 1) - 2(1 - x^2)\bigr]}{(x^2 + 1)^3} = \frac{2x(x^2 - 3)}{(x^2 + 1)^3} = \frac{2x(x - \sqrt{3})(x + \sqrt{3})}{(x^2 + 1)^3}.$$

Since $(x^2 + 1)^3 > 0$ for all $x \in \mathbb{R}$, setting $f''(x) = 0$ gives the candidate inflection points:

$$x = -\sqrt{3}, \qquad x = 0, \qquad x = \sqrt{3}.$$

Sign analysis of $f''(x)$:

* **For $x < -\sqrt{3}$:** $f''(x) < 0$ $\implies$ $f$ is **concave (concave down)** on $(-\infty, -\sqrt{3})$.
* **For $-\sqrt{3} < x < 0$:** $f''(x) > 0$ $\implies$ $f$ is **convex (concave up)** on $(-\sqrt{3}, 0)$.
* **For $0 < x < \sqrt{3}$:** $f''(x) < 0$ $\implies$ $f$ is **concave (concave down)** on $(0, \sqrt{3})$.
* **For $x > \sqrt{3}$:** $f''(x) > 0$ $\implies$ $f$ is **convex (concave up)** on $(\sqrt{3}, +\infty)$.

Since $f''(x)$ changes sign at all three points, all three are **inflection points**:

* $I_1 = \left(-\sqrt{3}, -\frac{\sqrt{3}}{4}\right) \approx (-1.732, -0.433)$, since $f(-\sqrt{3}) = \frac{-\sqrt{3}}{3 + 1} = -\frac{\sqrt{3}}{4}$.
* $I_2 = (0, 0)$, since $f(0) = 0$.
* $I_3 = \left(\sqrt{3}, \frac{\sqrt{3}}{4}\right) \approx (1.732, 0.433)$, since $f(\sqrt{3}) = \frac{\sqrt{3}}{3 + 1} = \frac{\sqrt{3}}{4}$.

### 7. Summary Table

| Feature | Result |
| :--- | :--- |
| **Domain** | $\mathbb{R} = (-\infty, +\infty)$ |
| **Symmetry** | Odd function (symmetric about the origin) |
| **Zeros / Intercepts** | $(0, 0)$ |
| **Horizontal Asymptote** | $y = 0$ as $x \to \pm\infty$ |
| **Increasing** | $(-1, 1)$ |
| **Decreasing** | $(-\infty, -1) \cup (1, +\infty)$ |
| **Global Minimum** | $\left(-1, -\frac{1}{2}\right)$ |
| **Global Maximum** | $\left(1, \frac{1}{2}\right)$ |
| **Convex (Concave Up)** | $(-\sqrt{3}, 0) \cup (\sqrt{3}, +\infty)$ |
| **Concave (Concave Down)** | $(-\infty, -\sqrt{3}) \cup (0, \sqrt{3})$ |
| **Inflection Points** | $\left(-\sqrt{3}, -\frac{\sqrt{3}}{4}\right)$, $(0, 0)$, $\left(\sqrt{3}, \frac{\sqrt{3}}{4}\right)$ |

### 8. Sketch of the Graph

```text
                    y
                    ^
                    |
   0.5              |     max (1, 1/2)
                    |      .--.
                    |     /    \  I_3 (sqrt(3), sqrt(3)/4)
                    |    /      '--..__
  ------------------+---/--------------'------> x
  -sqrt(3)  -1      |  0      1   sqrt(3)  (y = 0)
        __..--'     | /
I_1 (-sqrt(3),      |/
   -sqrt(3)/4) \    /
                '--'
  -0.5       min (-1, -1/2)

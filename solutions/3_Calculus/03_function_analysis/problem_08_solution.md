# Problem 8. The Second Derivative

## Question

For

$$f(x) = x^4 - 4x^2,$$

find the local extrema, intervals of convexity and concavity, and inflection points. Sketch the graph and mark all identified features on it.

## Solution

### 1. Domain and First Derivative (Local Extrema)

The function $f(x) = x^4 - 4x^2$ is a polynomial, so it is defined and infinitely differentiable for all real numbers $x \in \mathbb{R}$.

Computing the first derivative:

$$f'(x) = 4x^3 - 8x = 4x(x^2 - 2) = 4x(x - \sqrt{2})(x + \sqrt{2}).$$

Setting $f'(x) = 0$ gives the critical points:

$$x = -\sqrt{2}, \qquad x = 0, \qquad x = \sqrt{2}.$$

Evaluating the function at each critical point:

* $f(-\sqrt{2}) = (-\sqrt{2})^4 - 4(-\sqrt{2})^2 = 4 - 8 = -4$
* $f(0) = 0^4 - 4(0)^2 = 0$
* $f(\sqrt{2}) = (\sqrt{2})^4 - 4(\sqrt{2})^2 = 4 - 8 = -4$

### 2. Second Derivative (Convexity, Concavity, and Inflection Points)

Computing the second derivative:

$$f''(x) = 12x^2 - 8 = 4(3x^2 - 2).$$

First, apply the **Second Derivative Test** to classify the critical points:

* At $x = -\sqrt{2}$: $f''(-\sqrt{2}) = 12(2) - 8 = 16 > 0$ $\implies$ **local (and global) minimum** at $(-\sqrt{2}, -4)$.
* At $x = 0$: $f''(0) = -8 < 0$ $\implies$ **local maximum** at $(0, 0)$.
* At $x = \sqrt{2}$: $f''(\sqrt{2}) = 12(2) - 8 = 16 > 0$ $\implies$ **local (and global) minimum** at $(\sqrt{2}, -4)$.

Next, set $f''(x) = 0$ to find the candidate inflection points:

$$12x^2 - 8 = 0 \implies x^2 = \frac{8}{12} = \frac{2}{3} \implies x = \pm \sqrt{\frac{2}{3}} = \pm \frac{\sqrt{6}}{3} \approx \pm 0.816.$$

Analyzing the sign of $f''(x) = 4(3x^2 - 2)$ on the resulting intervals:

* **For $x < -\sqrt{\frac{2}{3}}$:** $f''(x) > 0$ $\implies$ $f$ is **convex (concave up)** on $\left(-\infty, -\sqrt{\frac{2}{3}}\right)$.
* **For $-\sqrt{\frac{2}{3}} < x < \sqrt{\frac{2}{3}}$:** $f''(x) < 0$ $\implies$ $f$ is **concave (concave down)** on $\left(-\sqrt{\frac{2}{3}}, \sqrt{\frac{2}{3}}\right)$.
* **For $x > \sqrt{\frac{2}{3}}$:** $f''(x) > 0$ $\implies$ $f$ is **convex (concave up)** on $\left(\sqrt{\frac{2}{3}}, +\infty\right)$.

Since $f''(x)$ changes sign at both $x = -\sqrt{\frac{2}{3}}$ and $x = \sqrt{\frac{2}{3}}$, both are **inflection points**. Computing their $y$-coordinates:

$$f\left(\pm\sqrt{\frac{2}{3}}\right) = \left(\frac{2}{3}\right)^2 - 4\left(\frac{2}{3}\right) = \frac{4}{9} - \frac{8}{3} = \frac{4 - 24}{9} = -\frac{20}{9} \approx -2.222.$$

Thus, the inflection points are:

$$I_1 = \left(-\sqrt{\frac{2}{3}}, -\frac{20}{9}\right) \qquad \text{and} \qquad I_2 = \left(\sqrt{\frac{2}{3}}, -\frac{20}{9}\right).$$

### 3. Summary of Features

| Feature | Point(s) / Interval(s) |
| :--- | :--- |
| **Local Maximum** | $(0, 0)$ |
| **Local (and Global) Minima** | $(-\sqrt{2}, -4)$ and $(\sqrt{2}, -4)$ |
| **Inflection Points** | $\left(-\sqrt{\frac{2}{3}}, -\frac{20}{9}\right)$ and $\left(\sqrt{\frac{2}{3}}, -\frac{20}{9}\right)$ |
| **Convex (Concave Up)** | $\left(-\infty, -\sqrt{\frac{2}{3}}\right) \cup \left(\sqrt{\frac{2}{3}}, +\infty\right)$ |
| **Concave (Concave Down)** | $\left(-\sqrt{\frac{2}{3}}, \sqrt{\frac{2}{3}}\right)$ |

*(Additional intercepts: $f(x) = x^2(x^2 - 4) = 0 \implies x = -2, 0, 2$.)*

### 4. Sketch of the Graph

```text
          y
          ^
   |      |      |
---+------+------+---> x
  -2    (0,0)    2
    \   /   \   /
     \ /     \ /
      *       *      <-- y = -20/9 (~ -2.22): Inflection Points I_1, I_2
       \     /
        \___/        <-- y = -4: Local Minima at (-sqrt(2), -4) and (sqrt(2), -4)

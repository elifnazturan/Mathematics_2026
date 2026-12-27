# Problem 1. A Cubic Polynomial

## Question

Analyze the monotonicity and extrema properties of

$$f(x) = x^3 - 3x^2 + 2.$$

Sketch the graph based on the obtained results and mark the critical points.

## Solution

### 1. Domain, Intercepts, and End Behavior

* **Domain:** $f(x) = x^3 - 3x^2 + 2$ is a polynomial, so its domain is $\mathbb{R}$.
* **End behavior:**

$$\lim_{x \to -\infty} (x^3 - 3x^2 + 2) = -\infty, \qquad \lim_{x \to +\infty} (x^3 - 3x^2 + 2) = +\infty.$$

* **Intercepts:** At $x = 0$, $f(0) = 2$. Notice that $f(1) = 1 - 3 + 2 = 0$, so $(x - 1)$ is a factor:

$$f(x) = (x - 1)(x^2 - 2x - 2).$$

Thus the roots are $x = 1$ and $x = 1 \pm \sqrt{3}$ (approximately $-0.732$, $1$, and $2.732$).

### 2. First Derivative and Critical Points

Differentiating term by term gives:

$$f'(x) = 3x^2 - 6x = 3x(x - 2).$$

Since $f'$ is defined everywhere on $\mathbb{R}$, the critical points occur where $f'(x) = 0$:

$$x_1 = 0 \qquad \text{and} \qquad x_2 = 2.$$

Evaluating $f$ at these points:

$$f(0) = 0^3 - 3(0)^2 + 2 = 2,$$

$$f(2) = 2^3 - 3(2)^2 + 2 = 8 - 12 + 2 = -2.$$

So the critical points on the graph are $(0, 2)$ and $(2, -2)$.

### 3. Monotonicity and Local Extrema

Sign analysis of $f'(x) = 3x(x - 2)$:

| Interval | Sign of $f'(x)$ | Behavior of $f(x)$ |
| :--- | :--- | :--- |
| $(-\infty, 0)$ | $+$ | Strictly increasing |
| $(0, 2)$ | $-$ | Strictly decreasing |
| $(2, +\infty)$ | $+$ | Strictly increasing |

* **Local maximum:** At $x = 0$, $f'$ changes from positive to negative, so $f$ has a **local maximum** of $f(0) = 2$ at $(0, 2)$.
* **Local minimum:** At $x = 2$, $f'$ changes from negative to positive, so $f$ has a **local minimum** of $f(2) = -2$ at $(2, -2)$.
* **Global extrema:** Because $f(x) \to \pm\infty$ as $x \to \pm\infty$, the function has no global maximum or global minimum.

### 4. Second Derivative and Inflection Point (Helpful for Sketching)

$$f''(x) = 6x - 6 = 6(x - 1).$$

* For $x < 1$, $f''(x) < 0$ (concave down).
* For $x > 1$, $f''(x) > 0$ (concave up).
* At $x = 1$, there is an inflection point at $(1, 0)$.

### 5. Graph Sketch with Critical Points Marked

```text
          y
          ^
          |        (0, 2) [local max]
          |          *
          |        /   \
          |       /     \
  --------+------*-------+-------*--------> x
   (-0.73,0)    |   (1,0) \     /(2.73,0)
          |     |    (inf) \   /
          |     |             *
          |                 (2, -2) [local min]

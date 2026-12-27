# Problem 12. A Function with an Absolute Value

## Question

Analyze

$$f(x) = \vert{}x^2 - 4\vert{}.$$

First sketch $x^2 - 4$. Then explain the effect of the absolute value. Identify the points where the derivative does not exist and justify this geometrically.

## Solution

### 1. Analysis and Sketch of $g(x) = x^2 - 4$

Consider the inner quadratic function $g(x) = x^2 - 4$:

* **Domain:** $\mathbb{R} = (-\infty, +\infty)$.
* **Symmetry:** $g(-x) = (-x)^2 - 4 = x^2 - 4 = g(x)$, so $g$ is an **even function** (symmetric about the $y$-axis).
* **Zeros ($x$-intercepts):** $x^2 - 4 = 0 \implies (x - 2)(x + 2) = 0 \implies x = -2$ and $x = 2$.
* **Vertex ($y$-intercept and global minimum):** $(0, -4)$, since $g'(x) = 2x = 0 \implies x = 0$ and $g''(x) = 2 > 0$.
* **Sign of $g(x)$:**
  * $g(x) > 0$ for $x \in (-\infty, -2) \cup (2, +\infty)$ (above the $x$-axis).
  * $g(x) < 0$ for $x \in (-2, 2)$ (below the $x$-axis).

```text
          y
          ^
   \      |      /
    \     |     /
-----+----+----+-----> x
    -2    |    2
      \   |   /
       \  |  /
        '-+-'  (0, -4)
          y
          ^
   \   .-'+-.   /   (0, 4)  [local max]
    \ /   |  \ /
     V    |   V
-----+----+----+-----> x
    -2    0    2
 [global minima]

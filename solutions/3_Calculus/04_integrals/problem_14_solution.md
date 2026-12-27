# Problem 14. A Piecewise-Defined Function

## Question

Let

$$f(x) = \begin{cases} x + 1, & -1 \le x < 1, \\ 2, & 1 \le x \le 3. \end{cases}$$

Sketch the graph, decide where to split the integral, compute

$$\int_{-1}^{3} f(x) \, dx,$$

and verify the result geometrically.

## Solution

### 1. Sketch of the Graph and Where to Split the Integral

Because the formula for $f(x)$ changes at $x = 1$, we split the integral at $x = 1$ into $[-1, 1]$ and $[1, 3]$. On $[-1, 1]$, $f(x) = x + 1$ rises linearly from $(-1, 0)$ to $(1, 2)$; on $[1, 3]$, $f(x) = 2$ is a horizontal segment from $(1, 2)$ to $(3, 2)$.

```text
  y
  ^
2 +       .-----------.
  |      /  (area = 4)
1 +     /
  |    / (area = 2)
--+---+-------+-------> x
 -1   0       1       3

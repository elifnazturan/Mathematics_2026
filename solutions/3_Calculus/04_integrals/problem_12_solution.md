# Problem 12. Symmetry, Sign, and Absolute Value

## Question

Compare

$$\int_{-2}^{2} x \, dx$$

and

$$\int_{-2}^{2} \vert{}x\vert{} \, dx.$$

Before calculating, estimate the results from symmetry and a sketch, then perform the calculations and explain the difference between them.

## Solution

### 1. Estimate from Symmetry and Sketch

* **For $\int_{-2}^{2} x \, dx$:** The function $f(x) = x$ is odd ($f(-x) = -f(x)$), so its graph is symmetric with respect to the origin on $[-2, 2]$. The signed area below the $x$-axis on $[-2, 0]$ has the same magnitude as the area above the $x$-axis on $[0, 2]$, so they cancel out to an estimated value of **$0$**.
* **For $\int_{-2}^{2} \vert{}x\vert{} \, dx$:** The function $\vert{}x\vert{}$ is even ($\vert{}-x\vert{} = \vert{}x\vert{}$) and non-negative everywhere. On $[-2, 2]$, its graph forms two congruent right triangles of base $2$ and height $2$, each of area $\frac{1}{2} \cdot 2 \cdot 2 = 2$. Thus, the estimated total area is **$2 + 2 = 4$**.

```text
          y
          ^
     2    |  \        /        \        /
          |   \      /          \      /
          |    \    /            \    /
  --------+-----+--+--------------+--+------> x
         -2     |  0              2
                |  (y = x: -2 on [-2,0], +2 on [0,2];
                |   y = |x|: +2 on [-2,0] and +2 on [0,2])

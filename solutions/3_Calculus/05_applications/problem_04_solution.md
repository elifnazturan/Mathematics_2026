# Problem 4. Area Between Curves

## Question

Find the area of the region bounded by the graphs of

$$
y = x
$$

and

$$
y = x^2.
$$

First find the intersection points and justify which function is greater on the relevant interval.

## Solution

### 1. Intersection Points

To find where the two curves intersect, set their $y$-values equal:

$$
x^2 = x \implies x^2 - x = 0 \implies x(x - 1) = 0.
$$

Thus, the intersection points occur at $x = 0$ and $x = 1$, giving the points $(0, 0)$ and $(1, 1)$.

### 2. Which Function Is Greater on $[0, 1]$

Test the midpoint $x = \frac{1}{2} \in (0, 1)$:

* $y_1\!\left(\frac{1}{2}\right) = \frac{1}{2} = 0.5$
* $y_2\!\left(\frac{1}{2}\right) = \left(\frac{1}{2}\right)^2 = \frac{1}{4} = 0.25$

Since $x - x^2 = x(1 - x) > 0$ for all $x \in (0, 1)$, the line $y = x$ lies above the parabola $y = x^2$ on $[0, 1]$.

### 3. Computing the Area

Integrate the difference (upper minus lower) over $[0, 1]$:

$$
A = \int_{0}^{1} \left(x - x^2\right) dx = \left[ \frac{x^2}{2} - \frac{x^3}{3} \right]_{0}^{1} = \left(\frac{1}{2} - \frac{1}{3}\right) - 0 = \frac{1}{6}.
$$

The area of the bounded region is $\frac{1}{6}$.

# Problem 2. Maximum Area of a Rectangle

## Question

A rectangle has a perimeter of $40$.

1. Express the area as a function of the length of one side.
2. Determine the domain of this function arising from the geometry of the problem.
3. Find the dimensions that give the largest area.
4. Justify that the point found actually gives the maximum value.

## Solution

### 1. Area as a Function of One Side

Let the side lengths of the rectangle be $x$ and $y$. The perimeter condition is:

$$
2(x + y) = 40 \implies x + y = 20 \implies y = 20 - x.
$$

Substituting $y = 20 - x$ into the area formula $A = x y$ gives:

$$
A(x) = x(20 - x) = 20x - x^2.
$$

### 2. Geometric Domain

For a non-degenerate rectangle, both side lengths must be strictly positive:

$$
x > 0 \qquad \text{and} \qquad y = 20 - x > 0 \implies x < 20.
$$

Therefore, the domain of $A(x)$ is:

$$
\text{Domain of } A = (0, 20).
$$

### 3. Dimensions Giving the Largest Area

Differentiate $A(x) = 20x - x^2$ with respect to $x$:

$$
A'(x) = 20 - 2x.
$$

Set $A'(x) = 0$ to find the critical point:

$$
20 - 2x = 0 \implies x = 10.
$$

Then the other side length is:

$$
y = 20 - 10 = 10.
$$

Thus, the dimensions giving the largest area are **$10 \times 10$** (a square), with maximum area:

$$
A(10) = 10 \cdot 10 = 100.
$$

### 4. Justification of the Maximum

* **Second derivative test:** $A''(x) = -2 < 0$ for all $x \in (0, 20)$, so the function is strictly concave down everywhere on its domain. Hence $x = 10$ is a strict global maximum.
* **First derivative test:** For $x \in (0, 10)$, $A'(x) = 20 - 2x > 0$ ($A$ increases); for $x \in (10, 20)$, $A'(x) = 20 - 2x < 0$ ($A$ decreases).

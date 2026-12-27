# Problem 9. Minimizing the Material Used for a Can

## Question

A closed cylinder has fixed volume $V$.

1. Write the volume constraint.
2. Eliminate one of the variables.
3. Express the surface area as a function of the radius $r$.
4. Find the relation between the height $h$ and the radius $r$ for which the material usage is minimal.

Interpret the obtained relation geometrically.

## Solution

### 1. Volume Constraint

For a closed right circular cylinder of radius $r > 0$ and height $h > 0$, the fixed volume constraint is:

$$
V = \pi r^2 h.
$$

### 2. Eliminating One Variable

Solving the volume constraint for $h$ gives:

$$
h = \frac{V}{\pi r^2}.
$$

### 3. Surface Area as a Function of $r$

The total surface area of a closed cylinder consists of two circular bases and one lateral side:

$$
A(r, h) = 2\pi r^2 + 2\pi r h.
$$

Substituting $h = \frac{V}{\pi r^2}$ eliminates $h$:

$$
A(r) = 2\pi r^2 + 2\pi r \left(\frac{V}{\pi r^2}\right) = 2\pi r^2 + \frac{2V}{r}.
$$

### 4. Optimal Relation Between $h$ and $r$

Differentiating $A(r)$ with respect to $r$:

$$
A'(r) = 4\pi r - \frac{2V}{r^2}.
$$

Setting $A'(r) = 0$:

$$
4\pi r = \frac{2V}{r^2} \implies V = 2\pi r^3.
$$

Since $A''(r) = 4\pi + \frac{4V}{r^3} > 0$ for all $r > 0$, this critical point gives a global minimum. Substituting $V = \pi r^2 h$ into $V = 2\pi r^3$:

$$
\pi r^2 h = 2\pi r^3 \implies h = 2r.
$$

### 5. Geometric Interpretation

Material usage is minimal when the **height of the cylinder equals its diameter** ($h = 2r$). Equivalently, the axial cross-section of the can is a square, which balances the cost of the top and bottom circular lids against the lateral wall.

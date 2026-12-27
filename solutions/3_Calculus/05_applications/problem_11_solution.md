# Problem 11. Volume of a Solid of Revolution

## Question

The region under the graph

$$
y = \sqrt{x}, \qquad x \in [0, 4],
$$

is rotated about the $x$-axis.

1. Construct the integral describing the volume using the disk method.
2. Compute the volume.
3. Explain where the factor $\pi y^2$ in the integral comes from.

## Solution

### 1. Integral via the Disk Method

Rotating the region under $y = \sqrt{x}$ for $x \in [0, 4]$ about the $x$-axis produces a solid whose cross-section perpendicular to the $x$-axis at position $x$ is a disk of radius $R(x) = y = \sqrt{x}$. Using the disk method:

$$
V = \int_{0}^{4} \pi \bigl(y(x)\bigr)^2 \, dx = \int_{0}^{4} \pi (\sqrt{x})^2 \, dx = \int_{0}^{4} \pi x \, dx.
$$

### 2. Computing the Volume

Evaluating the definite integral:

$$
V = \pi \int_{0}^{4} x \, dx = \pi \left[ \frac{x^2}{2} \right]_{0}^{4} = \pi \left(\frac{4^2}{2} - 0\right) = 8\pi.
$$

### 3. Origin of the Factor $\pi y^2$

Partitioning $[0, 4]$ into thin slices of thickness $\Delta x$, each slice is approximately a circular cylinder (disk) whose radius equals the height of the curve above the $x$-axis, namely $r = y$. The area of that circular cross-section is:

$$
A(x) = \pi r^2 = \pi y^2,
$$

so the volume of a thin slice is approximately $\pi y^2 \, \Delta x$. Summing over all slices and taking the limit $\Delta x \to 0$ yields the integral $\int \pi y^2 \, dx$.

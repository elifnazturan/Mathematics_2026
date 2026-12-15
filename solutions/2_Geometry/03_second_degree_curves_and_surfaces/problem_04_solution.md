# Exercise 4. Parabola

## Question

For

$$y^2 = 12x,$$

identify the vertex, axis of symmetry, and opening direction. Find points on the parabola for $x = 3$ and use them to make a sketch.

## Solution

### 1. Vertex, Axis of Symmetry, and Opening Direction

Comparing the given equation $y^2 = 12x$ with the canonical form of a horizontal parabola

$$y^2 = 4px,$$

we identify $4p = 12$, which gives the focal parameter $p = 3$:

* **Vertex:** $(0, 0)$
* **Axis of symmetry:** The $x$-axis, given by $y = 0$ (since replacing $y$ with $-y$ leaves $(-y)^2 = 12x$ unchanged)
* **Opening direction:** To the right (in the positive $x$-direction), because $y^2 \ge 0$ implies $12x \ge 0 \implies x \ge 0$ (equivalently, $4p = 12 > 0$)

### 2. Finding Points on the Parabola for $x = 3$

Substituting $x = 3$ into $y^2 = 12x$ yields

$$y^2 = 12 \cdot 3 = 36$$

Taking square roots gives two symmetric values of $y$:

$$y = \pm \sqrt{36} = \pm 6$$

Thus, the two points on the parabola with $x = 3$ are

$$P_1 = (3, 6) \qquad \text{and} \qquad P_2 = (3, -6)$$

*(Note: Since $p = 3$, these two points are the endpoints of the latus rectum passing through the focus $F = (3, 0)$.)*

### 3. Sketch of the Parabola

The parabola has its vertex at the exact origin $(0, 0)$, opens symmetrically to the right about the $x$-axis ($y = 0$), and passes through $(3, 6)$ and $(3, -6)$:

```text
               y
               ^
            6 -+----------- * (3, 6)
               |         .'
               |       .'
               |     .'
               |   .'
    -----------*--+--------+--------> x
            (0,0) |        3
               |   '.
               |     '.
               |       '.
               |         '.
           -6 -+----------- * (3, -6)

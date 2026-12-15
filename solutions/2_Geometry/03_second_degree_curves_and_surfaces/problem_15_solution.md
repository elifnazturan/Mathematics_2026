# Exercise 15. Recognition and Sketch Without a Given Name

## Question

Consider the two equations:

$$
4x^2 + 9y^2 - 8x + 36y + 4 = 0,
$$

$$
4x^2 + y^2 = z^2.
$$

For the first equation, reduce it to canonical form, recognize the curve, give its most important features, and make a sketch.

For the second equation, do not begin by using a ready-made name for the surface. First describe the cross-sections $z = c$ and the cross-sections by the planes $x = 0$ and $y = 0$, paying attention to the different scales along the axes. Only then identify the surface and make a sketch.

## Solution

### 1. First Equation: $4x^2 + 9y^2 - 8x + 36y + 4 = 0$

#### Completing the Square and Canonical Form

Group the $x$-terms and $y$-terms and factor out the leading coefficients:

$$
4(x^2 - 2x) + 9(y^2 + 4y) + 4 = 0
$$

Complete the square inside each parenthesis:

$$
x^2 - 2x = (x - 1)^2 - 1, \qquad y^2 + 4y = (y + 2)^2 - 4
$$

Substitute these back into the equation:

$$
4\bigl[(x - 1)^2 - 1\bigr] + 9\bigl[(y + 2)^2 - 4\bigr] + 4 = 0
$$

$$
4(x - 1)^2 - 4 + 9(y + 2)^2 - 36 + 4 = 0
$$

$$
4(x - 1)^2 + 9(y + 2)^2 = 36
$$

Dividing both sides by $36$ gives the canonical form:

$$
\frac{(x - 1)^2}{9} + \frac{(y + 2)^2}{4} = 1
$$

#### Recognition and Key Features

* **Curve type:** Shifted ellipse centered at $(1, -2)$ (horizontal major axis, since the larger denominator $9$ is under $(x - 1)^2$).
* **Center:** $(h, k) = (1, -2)$
* **Semi-axes:** $a = \sqrt{9} = 3$ (semi-major axis along $x$) and $b = \sqrt{4} = 2$ (semi-minor axis along $y$)
* **Vertices and co-vertices:**
  * Major vertices: $(1 \pm 3, -2) = (4, -2)$ and $(-2, -2)$
  * Co-vertices: $(1, -2 \pm 2) = (1, 0)$ and $(1, -4)$
* **Focal distance and foci:** $c = \sqrt{a^2 - b^2} = \sqrt{9 - 4} = \sqrt{5}$, so the foci are at $(1 \pm \sqrt{5}, -2)$
* **Eccentricity:** $e = \frac{c}{a} = \frac{\sqrt{5}}{3}$

#### Sketch

The ellipse is centered at $(1, -2)$, so its top co-vertex $(1, 0)$ is tangent to the $x$-axis ($y = 0$), its bottom co-vertex is at $(1, -4)$, and its horizontal vertices are at $(-2, -2)$ and $(4, -2)$:

                   y
                   ^
                   |    (1,0)
    ---------------+------*----------------> x
                (0,0) .-'   '-.
                   .-'         '-.
         (-2,-2)  *     (1,-2)    *  (4,-2)
                   '-.         .-'
                   |  '-.   .-'
                   |      *
                   |    (1,-4)

---

### 2. Second Equation: $4x^2 + y^2 = z^2$

#### Horizontal Cross-Sections $z = c$

Setting $z = c$ gives

$$
4x^2 + y^2 = c^2 \iff \frac{x^2}{(c/2)^2} + \frac{y^2}{c^2} = 1 \quad (c \neq 0)
$$

* For $c \neq 0$: An **ellipse** centered at $(0, 0, c)$ with semi-axis $\frac{|c|}{2}$ along the $x$-axis and semi-axis $|c|$ along the $y$-axis. Because the coefficient of $x^2$ is $4$ whereas the coefficient of $y^2$ is $1$, the ellipse is **narrower along $x$ and twice as wide along $y$** (aspect ratio $\frac{\text{semi-axis}_y}{\text{semi-axis}_x} = 2$).
* For $c = 0$: $4x^2 + y^2 = 0$, which has only the single real solution $(x, y, z) = (0, 0, 0)$ (a point).

#### Vertical Cross-Section $x = 0$ (in the $yz$-plane)

Setting $x = 0$ gives

$$
y^2 = z^2 \iff z = \pm y
$$

In the $yz$-plane, this is **two intersecting straight lines** through the origin with slopes $+1$ and $-1$ (at $45^\circ$ and $135^\circ$ from the positive $y$-axis).

#### Vertical Cross-Section $y = 0$ (in the $xz$-plane)

Setting $y = 0$ gives

$$
4x^2 = z^2 \iff z = \pm 2x
$$

In the $xz$-plane, this is **two intersecting straight lines** through the origin with slopes $+2$ and $-2$ (steeper than in the $yz$-plane because of the factor $4$ in front of $x^2$).

#### Surface Identification and Sketch

* **Surface type:** **Elliptic cone** with vertex at the origin $(0, 0, 0)$ and axis along the $z$-axis, having elliptical cross-sections whose $y$-semi-axis is twice their $x$-semi-axis.
* **Sketch:** At any nonzero height $z = c$, the horizontal cross-section is an ellipse stretched twice as wide along the $y$-direction (semi-axis $|c|$) as along the $x$-direction (semi-axis $|c|/2$):

                       z
                       ^
                 .-----*-----.   (ellipse at z = c > 0: y-semi-axis = 2 * x-semi-axis)
                * \    |    / *
                 '-\---*---/-'
                    \  |  /
                     \ | /
        -------------- * --------------> y
                     / | \  (0,0,0)
                    /  |  \
                 .-/---*---\-.
                * /    |    \ *
                 '-----*-----'   (ellipse at z = -c < 0: y-semi-axis = 2 * x-semi-axis)
                       |

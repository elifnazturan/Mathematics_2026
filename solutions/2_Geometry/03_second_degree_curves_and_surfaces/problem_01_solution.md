# Exercise 1. Recognizing Curves from Canonical Form

## Question

Recognize the curves

$$
x^2 + y^2 = 9,
$$

$$
\frac{x^2}{16} + \frac{y^2}{9} = 1,
$$

$$
y^2 = 8x,
$$

$$
\frac{x^2}{9} - \frac{y^2}{4} = 1.
$$

For each one, identify the most important features and make a sketch. Explain which parts of the equation let you recognize the type of curve.

## Solution

### 1. Curve 1: $x^2 + y^2 = 9$

* **Type of curve:** Circle centered at the origin.
* **How to recognize it from the equation:** Both $x^2$ and $y^2$ appear with equal positive coefficients ($1$ and $1$) and no mixed $xy$-term, matching the canonical circle form $x^2 + y^2 = r^2$ with $r^2 = 9$.
* **Key features:**
  * **Center:** $(0, 0)$
  * **Radius:** $r = \sqrt{9} = 3$
  * **Intercepts:** $(\pm 3, 0)$ and $(0, \pm 3)$
  * **Symmetry:** Symmetric about the $x$-axis, the $y$-axis, and the origin.
* **Sketch:**

                   y
                   ^
                 (0,3)
               .---*---.
             .'    |    '.
            /      |      \
      -----*-------+-------*-----> x
        (-3,0)   (0,0)   (3,0)
            \      |      /
             '.    |    .'
               '---*---'
                (0,-3)

---

### 2. Curve 2: $\frac{x^2}{16} + \frac{y^2}{9} = 1$

* **Type of curve:** Horizontal ellipse centered at the origin.
* **How to recognize it from the equation:** Both $x^2$ and $y^2$ are added together with positive but unequal denominators ($16 \neq 9$), matching $\frac{x^2}{a^2} + \frac{y^2}{b^2} = 1$. Since the larger denominator $a^2 = 16$ is under $x^2$, the major axis lies along the $x$-axis.
* **Key features:**
  * **Center:** $(0, 0)$
  * **Semi-axes:** $a = \sqrt{16} = 4$ (semi-major axis), $b = \sqrt{9} = 3$ (semi-minor axis)
  * **Vertices & Co-vertices:** Vertices at $(\pm 4, 0)$; co-vertices at $(0, \pm 3)$
  * **Foci:** $c = \sqrt{a^2 - b^2} = \sqrt{16 - 9} = \sqrt{7}$, so the foci are at $(\pm \sqrt{7}, 0)$
  * **Eccentricity:** $e = \frac{c}{a} = \frac{\sqrt{7}}{4}$
* **Sketch:**

                     y
                     ^
                   (0,3)
               .-----*-----.
            .-'      |      '-.
           /         |         \
      ----*----------+----------*----> x
       (-4,0)      (0,0)      (4,0)
           \         |         /
            '-.      |      .-'
               '-----*-----'
                  (0,-3)

---

### 3. Curve 3: $y^2 = 8x$

* **Type of curve:** Parabola opening to the right with vertex at the origin.
* **How to recognize it from the equation:** One variable ($y$) is squared while the other ($x$) appears only to the first power, matching the canonical parabola form $y^2 = 4px$. Since the coefficient $4p = 8 > 0$, the parabola opens in the positive $x$-direction.
* **Key features:**
  * **Vertex:** $(0, 0)$
  * **Focal parameter:** $4p = 8 \implies p = 2$
  * **Focus:** $(p, 0) = (2, 0)$
  * **Directrix:** $x = -p \implies x = -2$
  * **Axis of symmetry:** The $x$-axis ($y = 0$), with domain $x \ge 0$
* **Sketch:**

                 y
                 ^        * (2, 4)
                 |      .'
                 |    .'
                 |  .'
      -----------*-+------+--------> x
              (0,0)|    (2,0)
                 |  '.
                 |    '.
                 |      '.
                 |        * (2, -4)

---

### 4. Curve 4: $\frac{x^2}{9} - \frac{y^2}{4} = 1$

* **Type of curve:** Horizontal hyperbola centered at the origin.
* **How to recognize it from the equation:** Both $x^2$ and $y^2$ appear, separated by a minus sign, matching $\frac{x^2}{a^2} - \frac{y^2}{b^2} = 1$. Because the $x^2$-term is positive and the $y^2$-term is negative, the transverse axis is horizontal and the two branches open left and right.
* **Key features:**
  * **Center:** $(0, 0)$
  * **Semi-axes:** $a = \sqrt{9} = 3$ (semi-transverse axis), $b = \sqrt{4} = 2$ (semi-conjugate axis)
  * **Vertices:** $(\pm 3, 0)$ (no $y$-intercepts)
  * **Foci:** $c = \sqrt{a^2 + b^2} = \sqrt{9 + 4} = \sqrt{13}$, so the foci are at $(\pm \sqrt{13}, 0)$
  * **Asymptotes:** $y = \pm \frac{b}{a}x = \pm \frac{2}{3}x$
  * **Eccentricity:** $e = \frac{c}{a} = \frac{\sqrt{13}}{3}$
* **Sketch:**

                     y
         '.          ^          .'
           '.        |        .'
             \       |       /
              |      |      |
      --------*------+------*--------> x
           (-3,0)  (0,0)  (3,0)
              |      |      |
             /       |       \
           .'        |        '.
         .'          |          '.

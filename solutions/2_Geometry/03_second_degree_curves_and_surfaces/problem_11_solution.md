# Exercise 11. Two Similar Surfaces

## Question

Compare

$$
x^2 + y^2 - z^2 = 1
$$

and

$$
x^2 + y^2 - z^2 = -1.
$$

For several values $z = c$, check whether the cross-section exists and what its radius is. Based on this, describe qualitatively the difference between the surfaces and make sketches.

## Solution

### 1. Cross-Sections $z = c$ for Both Surfaces

Setting $z = c$ (for $c \in \mathbb{R}$) gives the horizontal cross-section equation for each surface:

* **Surface 1 ($x^2 + y^2 - z^2 = 1$):**

$$
x^2 + y^2 = 1 + c^2
$$

Since $1 + c^2 \ge 1 > 0$ for every real number $c$, the cross-section **exists for all $c \in \mathbb{R}$** and is a circle of radius

$$
r_1(c) = \sqrt{1 + c^2}.
$$

* **Surface 2 ($x^2 + y^2 - z^2 = -1$):**

$$
x^2 + y^2 = c^2 - 1
$$

A circle of real points exists if and only if $c^2 - 1 \ge 0$, i.e., $|c| \ge 1$. For $|c| < 1$, $c^2 - 1 < 0$, so the cross-section is empty. When $|c| \ge 1$, the radius is

$$
r_2(c) = \sqrt{c^2 - 1}.
$$

Evaluating several specific horizontal planes $z = c$:

| Plane $z = c$ | Surface 1: $x^2 + y^2 = 1 + c^2$ | Surface 2: $x^2 + y^2 = c^2 - 1$ |
| :--- | :--- | :--- |
| $z = 0$ | Circle of radius $r_1 = \sqrt{1} = 1$ | Empty set ($x^2 + y^2 = -1$, no real points) |
| $z = \pm \frac{1}{2}$ | Circle of radius $r_1 = \sqrt{\frac{5}{4}} = \frac{\sqrt{5}}{2}$ | Empty set ($x^2 + y^2 = -\frac{3}{4}$, no real points) |
| $z = \pm 1$ | Circle of radius $r_1 = \sqrt{2}$ | Single point $(0, 0, \pm 1)$ ($r_2 = 0$) |
| $z = \pm 2$ | Circle of radius $r_1 = \sqrt{5}$ | Circle of radius $r_2 = \sqrt{3}$ |
| $z = \pm 3$ | Circle of radius $r_1 = \sqrt{10}$ | Circle of radius $r_2 = \sqrt{8} = 2\sqrt{2}$ |

### 2. Qualitative Difference Between the Surfaces

* **Surface 1 ($x^2 + y^2 - z^2 = 1$ — Hyperboloid of One Sheet):**
  * It forms a **single, connected** hourglass- or waist-shaped surface extending infinitely in both the $+z$ and $-z$ directions.
  * Every horizontal plane $z = c$ intersects the surface in a circle. The narrowest cross-section ("throat" or "waist") occurs at $z = 0$ with minimum radius $r_1(0) = 1$, and as $|c|$ increases, the circular cross-sections widen smoothly without any break.

* **Surface 2 ($x^2 + y^2 - z^2 = -1$ — Hyperboloid of Two Sheets):**
  * It consists of **two separate, disconnected** bowl-shaped components (sheets) separated by an empty gap across the slab $-1 < z < 1$.
  * The upper sheet lies in the region $z \ge 1$ with its lowest point (vertex) at $(0, 0, 1)$, and the lower sheet lies in the region $z \le -1$ with its highest point (vertex) at $(0, 0, -1)$. As $|c|$ grows above $1$, each sheet opens outward in circular cross-sections of radius $\sqrt{c^2 - 1}$.

### 3. Qualitative Sketches

* **Surface 1: $x^2 + y^2 - z^2 = 1$ (One connected sheet, waist radius $1$ at $z = 0$):**

                z
                ^
           *----*----*   (circle at z = 2, r = sqrt(5))
            \   |   /
             *--*--*     (minimum waist at z = 0, r = 1)
            /   |   \
           *----*----*   (circle at z = -2, r = sqrt(5))

* **Surface 2: $x^2 + y^2 - z^2 = -1$ (Two disconnected sheets for $z \ge 1$ and $z \le -1$):**

                z
                ^
           *----*----*   (circle at z = 2, r = sqrt(3))
            \   |   /
             \  |  /
              \ * /      (upper vertex at (0, 0, 1))
                |
        --------+--------> y   (gap: no points for -1 < z < 1)
                |
              / * \      (lower vertex at (0, 0, -1))
             /  |  \
            /   |   \
           *----*----*   (circle at z = -2, r = sqrt(3))

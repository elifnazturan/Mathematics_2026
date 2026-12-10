# Exercise 10. Paraboloids

## Question

Compare

$$
z = x^2 + y^2
$$

and

$$
z = x^2 - y^2.
$$

For each surface, describe the cross-sections $x = 0$, $y = 0$, and $z = c$, then make a qualitative sketch.

## Solution

### 1. Surface 1: $z = x^2 + y^2$ (Elliptic / Circular Paraboloid)

* **Cross-section $x = 0$ (in the $yz$-plane):**

$$
z = y^2
$$

This is a **parabola** with vertex at the origin $(0, 0, 0)$ opening **upward** along the positive $z$-axis.

* **Cross-section $y = 0$ (in the $xz$-plane):**

$$
z = x^2
$$

This is also a **parabola** with vertex at $(0, 0, 0)$ opening **upward** along the positive $z$-axis.

* **Horizontal cross-sections $z = c$:**

$$
x^2 + y^2 = c
$$

  * For $c > 0$: A **circle** of radius $r = \sqrt{c}$ centered at $(0, 0, c)$, growing wider as $c$ increases.
  * For $c = 0$: A **single point** at the origin $(0, 0, 0)$ (the global minimum / vertex of the bowl).
  * For $c < 0$: **Empty set** (no real points, since $x^2 + y^2 \ge 0$).

* **Qualitative Sketch ($z = x^2 + y^2$, upward-opening bowl):**

                z
                ^
           *----*----*   (circle at z = c > 0)
            \   |   /
             \  |  /
              \ | /
        ------- * -------> y
               / (0,0,0)
              x

---

### 2. Surface 2: $z = x^2 - y^2$ (Hyperbolic Paraboloid / Saddle Surface)

* **Cross-section $x = 0$ (in the $yz$-plane):**

$$
z = -y^2
$$

This is a **parabola** with vertex at $(0, 0, 0)$ opening **downward** along the negative $z$-axis.

* **Cross-section $y = 0$ (in the $xz$-plane):**

$$
z = x^2
$$

This is a **parabola** with vertex at $(0, 0, 0)$ opening **upward** along the positive $z$-axis.

* **Horizontal cross-sections $z = c$:**

$$
x^2 - y^2 = c
$$

  * For $c > 0$: A **hyperbola** opening along the $x$-direction with vertices at $(\pm \sqrt{c}, 0, c)$.
  * For $c = 0$: **Two intersecting lines** $y = x$ and $y = -x$ in the $xy$-plane (since $x^2 - y^2 = (x - y)(x + y) = 0$).
  * For $c < 0$: Rewriting as $y^2 - x^2 = -c > 0$, a **hyperbola** opening along the $y$-direction with vertices at $(0, \pm \sqrt{-c}, c)$.

* **Qualitative Sketch ($z = x^2 - y^2$, saddle surface):**

                z
                ^
          *     |     *   (upward parabola along x: z = x^2)
           \    |    /
            \  _*_  /
             \/   \/      (saddle point at (0,0,0))
             /\   /\
            *  \ /  *     (downward parabola along y: z = -y^2)
                |

---

### 3. Direct Comparison of the Two Surfaces

| Feature | $z = x^2 + y^2$ | $z = x^2 - y^2$ |
| :--- | :--- | :--- |
| **Surface name** | Elliptic (circular) paraboloid | Hyperbolic paraboloid |
| **Vertical trace $x = 0$** | Upward parabola ($z = y^2$) | Downward parabola ($z = -y^2$) |
| **Vertical trace $y = 0$** | Upward parabola ($z = x^2$) | Upward parabola ($z = x^2$) |
| **Level curves $z = c$ ($c \neq 0$)** | Circles for $c > 0$; empty for $c < 0$ | Hyperbolas for both $c > 0$ and $c < 0$ |
| **Level curve $z = 0$** | Single point $(0, 0, 0)$ | Two intersecting lines $y = \pm x$ |
| **Behavior at $(0, 0, 0)$** | Local and global minimum (bowl) | Saddle point (min along $x$, max along $y$) |

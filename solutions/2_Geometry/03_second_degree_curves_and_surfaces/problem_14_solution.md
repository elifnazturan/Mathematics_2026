# Exercise 14. Cone and Cylinder

## Question

Compare

$$
x^2 + y^2 = z^2
$$

and

$$
x^2 + y^2 = 4.
$$

For each surface, describe the cross-sections $z = c$, $x = 0$, and $y = 0$, make a sketch, and explain why the radius of the cross-section depends on $z$ in the first case but is constant in the second.

## Solution

### 1. Surface 1: $x^2 + y^2 = z^2$ (Circular Cone)

* **Cross-sections $z = c$ (horizontal planes):**

$$
x^2 + y^2 = c^2
$$

  * For $c \neq 0$: A **circle** centered at $(0, 0, c)$ with radius $r(c) = |c|$.
  * For $c = 0$: A **single point** at the origin $(0, 0, 0)$ (the vertex/apex of the cone).

* **Cross-section $x = 0$ (in the $yz$-plane):**

$$
y^2 = z^2 \iff y = \pm z
$$

This gives **two intersecting lines** $z = y$ and $z = -y$ meeting at the origin $(0, 0, 0)$.

* **Cross-section $y = 0$ (in the $xz$-plane):**

$$
x^2 = z^2 \iff x = \pm z
$$

This gives **two intersecting lines** $z = x$ and $z = -x$ meeting at the origin $(0, 0, 0)$.

* **Sketch ($x^2 + y^2 = z^2$, double cone with vertex at $(0, 0, 0)$):**

                  z
                  ^
            *     |     *
             \    |    /
              \   |   /
               \  |  /
        --------\ * /--------> y
                 \ /
                  *  (0,0,0)
                 / \
                /   \
               *     *
              /       \

---

### 2. Surface 2: $x^2 + y^2 = 4$ (Circular Cylinder)

* **Cross-sections $z = c$ (horizontal planes):**

$$
x^2 + y^2 = 4
$$

For **every** real constant $c \in \mathbb{R}$, this is a **circle** of fixed radius $r = 2$ centered at $(0, 0, c)$.

* **Cross-section $x = 0$ (in the $yz$-plane):**

$$
y^2 = 4 \iff y = \pm 2
$$

For all $z \in \mathbb{R}$, this gives **two parallel vertical lines** $y = 2$ and $y = -2$ in the $yz$-plane.

* **Cross-section $y = 0$ (in the $xz$-plane):**

$$
x^2 = 4 \iff x = \pm 2
$$

For all $z \in \mathbb{R}$, this gives **two parallel vertical lines** $x = 2$ and $x = -2$ in the $xz$-plane.

* **Sketch ($x^2 + y^2 = 4$, vertical cylinder of radius $2$ along the $z$-axis):**

                  z
                  ^
            *-----*-----*   (circle of radius 2)
            |     |     |
            |     |     |
            |     |     |
        ----+-----*-----+----> y
            |  (0,0,0)  |
            |     |     |
            *-----*-----*   (circle of radius 2)
                  |

---

### 3. Why the Radius Depends on $z$ for the Cone but Is Constant for the Cylinder

* **For the cone $x^2 + y^2 = z^2$:** The variable $z$ explicitly appears on the right-hand side of the equation. Moving along the $z$-axis changes the value of $z^2$, so the circle radius $r = |z|$ scales linearly with $|z|$—shrinking to $0$ at $z = 0$ and expanding outward as $|z|$ grows.
* **For the cylinder $x^2 + y^2 = 4$:** The variable $z$ does not appear in the equation at all. The constraint $x^2 + y^2 = 4$ is independent of height $z$, so shifting along the $z$-axis translates the exact same circle of radius $2$ unchanged in every horizontal plane $z = c$.

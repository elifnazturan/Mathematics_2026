# Problem 11. A Parameter and the Number of Extrema

## Question

For

$$
f_a(x) = x^3 - 3ax,
$$

determine the number and nature of the critical points depending on $a$. Separate the parameter cases and justify why the structure of the graph changes.

## Solution

### 1. First and Second Derivatives

For every real parameter $a \in \mathbb{R}$, the function $f_a(x) = x^3 - 3ax$ is a polynomial, so it is defined and infinitely differentiable on $\mathbb{R}$.

Computing the first and second derivatives with respect to $x$:

$$
f_a'(x) = 3x^2 - 3a = 3(x^2 - a),
$$

$$
f_a''(x) = 6x.
$$

Critical points occur where $f_a'(x) = 0$, which is equivalent to the equation:

$$
x^2 = a.
$$

The number of real solutions to $x^2 = a$ depends entirely on the sign of $a$.

### 2. Case-by-Case Analysis

#### Case 1: $a < 0$

* **Critical points:** Since $a < 0$, the equation $x^2 = a$ has **no real solutions**. Therefore, $f_a$ has **0 critical points**.
* **Monotonicity and extrema:** For all $x \in \mathbb{R}$, $x^2 \ge 0 > a$, so $f_a'(x) = 3(x^2 - a) > 0$. The function is **strictly increasing** everywhere on $(-\infty, +\infty)$ and has **no local extrema**.

#### Case 2: $a = 0$

* **Critical points:** The equation $x^2 = 0$ has **1 real solution**: $x = 0$. Thus, $f_0(x) = x^3$ has **1 critical point** at $(0, 0)$.
* **Nature of the critical point:** We have $f_0'(x) = 3x^2 \ge 0$, which is strictly positive for both $x < 0$ and $x > 0$. Because $f_0'(x)$ does **not** change sign at $x = 0$, this point is **not a local extremum**. Instead, since $f_0''(x) = 6x$ changes sign from negative ($x < 0$) to positive ($x > 0$), $(0, 0)$ is a **horizontal (stationary) inflection point**.
* **Monotonicity:** The function is still **strictly increasing** on $(-\infty, +\infty)$.

#### Case 3: $a > 0$

* **Critical points:** The equation $x^2 = a$ has **2 distinct real solutions**:

$$
x_1 = -\sqrt{a} \qquad \text{and} \qquad x_2 = \sqrt{a}.
$$

Thus, $f_a$ has **2 critical points**.

* **Nature of the critical points (Second Derivative Test):**
  * At $x_1 = -\sqrt{a}$: $f_a''(-\sqrt{a}) = -6\sqrt{a} < 0$, so $x_1 = -\sqrt{a}$ is a **local maximum**. Its function value is:

$$
f_a(-\sqrt{a}) = (-\sqrt{a})^3 - 3a(-\sqrt{a}) = -a\sqrt{a} + 3a\sqrt{a} = 2a\sqrt{a}.
$$

  * At $x_2 = \sqrt{a}$: $f_a''(\sqrt{a}) = 6\sqrt{a} > 0$, so $x_2 = \sqrt{a}$ is a **local minimum**. Its function value is:

$$
f_a(\sqrt{a}) = (\sqrt{a})^3 - 3a(\sqrt{a}) = a\sqrt{a} - 3a\sqrt{a} = -2a\sqrt{a}.
$$

* **Monotonicity:**
  * **Strictly increasing** on $(-\infty, -\sqrt{a})$ and $(\sqrt{a}, +\infty)$ where $f_a'(x) > 0$.
  * **Strictly decreasing** on $(-\sqrt{a}, \sqrt{a})$ where $f_a'(x) < 0$.

### 3. Summary Table

| Parameter Case | Number of Critical Points | Critical Point(s) | Nature | Local Extrema |
| :--- | :--- | :--- | :--- | :--- |
| $a < 0$ | $0$ | None | — | None |
| $a = 0$ | $1$ | $(0, 0)$ | Stationary inflection point | None |
| $a > 0$ | $2$ | $(-\sqrt{a}, 2a\sqrt{a})$, $(\sqrt{a}, -2a\sqrt{a})$ | Local max, Local min | 1 local max and 1 local min |

### 4. Why the Structure of the Graph Changes

Geometrically, the parameter $a$ shifts the parabola $y = f_a'(x) = 3x^2 - 3a$ vertically:

* When **$a < 0$**, the entire parabola $y = f_a'(x)$ lies strictly above the $x$-axis, so the slope of $f_a$ is always positive and the cubic curve rises smoothly without ever flattening out.
* At the **threshold $a = 0$**, the vertex of the parabola $y = f_a'(x)$ just touches the $x$-axis at $x = 0$. The graph of $f_0(x) = x^3$ develops a single flat (horizontal) tangent at the origin, marking the transition between having no turning points and having two.
* When **$a > 0$**, the parabola $y = f_a'(x)$ dips below the $x$-axis between $-\sqrt{a}$ and $\sqrt{a}$, creating a negative-slope interval between two positive-slope intervals. Consequently, the cubic curve splits into a rising–falling–rising shape with one local maximum at $x = -\sqrt{a}$ and one local minimum at $x = \sqrt{a}$.

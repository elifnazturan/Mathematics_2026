# Exercise 5. Hyperbola and Asymptotes

## Question

For

$$
\frac{x^2}{16} - \frac{y^2}{9} = 1,
$$

find the intercepts with the $x$-axis, the asymptotes, and make a sketch. Explain why the asymptotes describe the behavior of the curve far from the center.

## Solution

### 1. Intercepts with the $x$-Axis

Comparing the equation with the standard horizontal hyperbola $\frac{x^2}{a^2} - \frac{y^2}{b^2} = 1$, we have $a^2 = 16 \implies a = 4$ and $b^2 = 9 \implies b = 3$.

To find the $x$-intercepts, set $y = 0$:

$$
\frac{x^2}{16} - \frac{0^2}{9} = 1 \implies \frac{x^2}{16} = 1 \implies x^2 = 16 \implies x = \pm 4
$$

Thus, the vertices (and $x$-intercepts) of the hyperbola are

$$
(-4, 0) \qquad \text{and} \qquad (4, 0)
$$

*(Note: Setting $x = 0$ gives $-\frac{y^2}{9} = 1 \implies y^2 = -9$, which has no real solutions, so there are no $y$-intercepts.)*

### 2. Equations of the Asymptotes

For a horizontal hyperbola $\frac{x^2}{a^2} - \frac{y^2}{b^2} = 1$ centered at $(0, 0)$, the asymptotes are given by $y = \pm \frac{b}{a}x$. With $a = 4$ and $b = 3$, the two asymptotes are

$$
y = \frac{3}{4}x \qquad \text{and} \qquad y = -\frac{3}{4}x
$$

### 3. Sketch of the Hyperbola and Its Asymptotes

In the sketch below, the dashed lines (`:` / `.`) represent the asymptotes $y = \pm \frac{3}{4}x$ passing through the origin $(0, 0)$, while the two distinct curved branches (`(` and `)`) represent the hyperbola in the regions $x \le -4$ and $x \ge 4$, touching the $x$-axis at the vertices $(-4, 0)$ and $(4, 0)$ and bending outward toward the asymptotes:

                       y
        .              ^              .
         '.   \        |        /   .'
           '.  \       |       /  .'
             '. |      |      | .'
               '|      |      |'
    ------------*------+------*------------> x
             (-4,0)  (0,0)  (4,0)
               .|      |      |.
             .' |      |      | '.
           .'  /       |       \  '.
         .'   /        |        \   '.
        '              |              '

*(Legend: `.` / `'` = asymptotes $y = \pm \frac{3}{4}x$; curved branches `|` / `\` / `/` passing through $(\pm 4, 0)$ = hyperbola $\frac{x^2}{16} - \frac{y^2}{9} = 1$.)*

### 4. Why the Asymptotes Describe the Behavior Far from the Center

Solving the hyperbola equation $\frac{x^2}{16} - \frac{y^2}{9} = 1$ explicitly for $y$ when $|x| \ge 4$ gives

$$
\frac{y^2}{9} = \frac{x^2}{16} - 1 = \frac{x^2}{16}\left(1 - \frac{16}{x^2}\right)
$$

Taking square roots yields

$$
y = \pm \frac{3}{4}x\sqrt{1 - \frac{16}{x^2}}
$$

As $|x| \to \infty$ (far from the center $(0, 0)$), the term $\frac{16}{x^2} \to 0$, so $\sqrt{1 - \frac{16}{x^2}} \to 1$. Even more precisely, the vertical distance between a point on the hyperbola and the corresponding line $y = \pm \frac{3}{4}x$ is

$$
\left|\frac{3}{4}|x| - \frac{3}{4}|x|\sqrt{1 - \frac{16}{x^2}}\right| = \frac{3}{4}|x| \cdot \frac{\frac{16}{x^2}}{1 + \sqrt{1 - \frac{16}{x^2}}} = \frac{12}{|x|\left(1 + \sqrt{1 - \frac{16}{x^2}}\right)} \xrightarrow{|x| \to \infty} 0
$$

Because this vertical separation shrinks to $0$ as $|x|$ grows large, the branches of the hyperbola approach the straight lines $y = \pm \frac{3}{4}x$ arbitrarily closely without ever intersecting them.

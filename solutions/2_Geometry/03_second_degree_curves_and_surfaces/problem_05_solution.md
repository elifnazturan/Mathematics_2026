# Exercise 5. Hyperbola and Asymptotes

## Question

For

$$
\frac{x^2}{16} - \frac{y^2}{9} = 1,
$$

find the intercepts with the $x$-axis, the asymptotes, and make a sketch. Explain why the asymptotes describe the behavior of the curve far from the center.

## Solution

### 1. Intercepts with the $x$-Axis

Comparing the given equation with the canonical form of a horizontal hyperbola

$$
\frac{x^2}{a^2} - \frac{y^2}{b^2} = 1,
$$

we identify $a^2 = 16 \implies a = 4$ and $b^2 = 9 \implies b = 3$.

To find the $x$-intercepts, set $y = 0$:

$$
\frac{x^2}{16} - \frac{0^2}{9} = 1 \implies x^2 = 16 \implies x = \pm 4
$$

Thus, the intercepts with the $x$-axis (the vertices of the hyperbola) are

$$
(-4, 0) \qquad \text{and} \qquad (4, 0)
$$

*(Note: Setting $x = 0$ gives $-\frac{y^2}{9} = 1$, which has no real solutions, so there are no $y$-intercepts.)*

### 2. Equations of the Asymptotes

For a horizontal hyperbola $\frac{x^2}{a^2} - \frac{y^2}{b^2} = 1$, the asymptotes are obtained by replacing the $1$ on the right-hand side with $0$:

$$
\frac{x^2}{16} - \frac{y^2}{9} = 0 \iff \frac{y^2}{9} = \frac{x^2}{16} \iff y^2 = \frac{9}{16}x^2
$$

Taking square roots gives the two asymptote lines:

$$
y = \frac{3}{4}x \qquad \text{and} \qquad y = -\frac{3}{4}x
$$

### 3. Sketch of the Hyperbola and Its Asymptotes

The hyperbola has center $(0, 0)$, vertices at $(\pm 4, 0)$, and opens left and right along the two asymptotes $y = \pm \frac{3}{4}x$:

                y
                ^
            \   |   /
             \  |  /   y = (3/4)x
              \ | /
        *      \|/      *
      --+-------+-------+--------> x
       -4       0       4
        *      /|\      *
              / | \
             /  |  \   y = -(3/4)x
            /   |   \

### 4. Why the Asymptotes Describe the Curve Far from the Center

Solving $\frac{x^2}{16} - \frac{y^2}{9} = 1$ for $y$ in terms of $x$ (for $|x| \ge 4$) gives

$$
y = \pm \frac{3}{4}\sqrt{x^2 - 16} = \pm \frac{3}{4}|x|\sqrt{1 - \frac{16}{x^2}}
$$

As $|x| \to \infty$ (far from the center $(0, 0)$), the term $\frac{16}{x^2} \to 0$, so $\sqrt{1 - \frac{16}{x^2}} \to 1$. More precisely, the vertical distance between the upper branch $y = \frac{3}{4}\sqrt{x^2 - 16}$ and the line $y = \frac{3}{4}x$ (for $x > 0$) is

$$
\frac{3}{4}\left(x - \sqrt{x^2 - 16}\right) = \frac{3}{4} \cdot \frac{x^2 - (x^2 - 16)}{x + \sqrt{x^2 - 16}} = \frac{12}{x + \sqrt{x^2 - 16}} \xrightarrow{x \to \infty} 0
$$

Because the constant $1$ on the right-hand side of $\frac{x^2}{16} - \frac{y^2}{9} = 1$ becomes negligible compared to the large values of $\frac{x^2}{16}$ and $\frac{y^2}{9}$ far from the origin, the hyperbola approaches the lines $\frac{x^2}{16} - \frac{y^2}{9} = 0$ (i.e., $y = \pm \frac{3}{4}x$) arbitrarily closely.

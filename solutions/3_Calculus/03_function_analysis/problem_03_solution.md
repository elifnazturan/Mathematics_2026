# Problem 3. A Rational Function

## Question

Analyze the domain, zeros, asymptotes, and monotonicity of the function

$$f(x) = \frac{x + 1}{x - 2}.$$

Finally, sketch a graph consistent with all the obtained information.

## Solution

### 1. Domain

The function $f(x) = \frac{x + 1}{x - 2}$ is defined everywhere except where the denominator equals zero:

$$x - 2 = 0 \implies x = 2.$$

Therefore, the domain of $f$ is:

$$D_f = \mathbb{R} \setminus \{2\} = (-\infty, 2) \cup (2, +\infty).$$

### 2. Zeros and $y$-Intercept

* **Zero ($x$-intercept):** Set $f(x) = 0$. A fraction is zero when its numerator is zero (and the denominator is nonzero):

$$x + 1 = 0 \implies x = -1.$$

Since $-1 \in D_f$, the unique zero is **$x = -1$**, giving the $x$-intercept $(-1, 0)$.

* **$y$-Intercept:** Evaluate $f(0)$:

$$f(0) = \frac{0 + 1}{0 - 2} = -\frac{1}{2}.$$

So the graph crosses the $y$-axis at $\left(0, -\frac{1}{2}\right)$.

### 3. Asymptotes

#### Vertical Asymptote

Since the denominator vanishes at $x = 2$ while the numerator equals $2 + 1 = 3 \neq 0$, check the one-sided limits as $x \to 2$:

* As $x \to 2^-$: $x + 1 \to 3 > 0$ and $x - 2 \to 0^-$, so

$$\lim_{x \to 2^-} \frac{x + 1}{x - 2} = -\infty.$$

* As $x \to 2^+$: $x + 1 \to 3 > 0$ and $x - 2 \to 0^+$, so

$$\lim_{x \to 2^+} \frac{x + 1}{x - 2} = +\infty.$$

Thus, **$x = 2$** is a **vertical asymptote**.

#### Horizontal Asymptote

Evaluate the limits as $x \to \pm\infty$ by dividing numerator and denominator by $x$:

$$\lim_{x \to \pm\infty} \frac{x + 1}{x - 2} = \lim_{x \to \pm\infty} \frac{1 + \frac{1}{x}}{1 - \frac{2}{x}} = \frac{1}{1} = 1.$$

Thus, **$y = 1$** is a **horizontal asymptote** (at both $-\infty$ and $+\infty$). Since a horizontal asymptote exists at both ends, there is no oblique (slant) asymptote.

### 4. Monotonicity (First Derivative)

Differentiate $f(x) = \frac{x + 1}{x - 2}$ using the quotient rule:

$$f'(x) = \frac{1 \cdot (x - 2) - (x + 1) \cdot 1}{(x - 2)^2} = \frac{x - 2 - x - 1}{(x - 2)^2} = \frac{-3}{(x - 2)^2}.$$

For every $x \in D_f$ (i.e., $x \neq 2$), we have $(x - 2)^2 > 0$, while the numerator is $-3 < 0$. Therefore:

$$f'(x) < 0 \quad \text{for all } x \in (-\infty, 2) \cup (2, +\infty).$$

This means $f$ has no critical points and no local extrema, and it is **strictly decreasing** on each interval of its domain:

* strictly decreasing on **$(-\infty, 2)$**,
* strictly decreasing on **$(2, +\infty)$**.

*(Note: $f$ is not decreasing across the whole domain as a single interval because of the vertical asymptote at $x = 2$; for instance, $f(0) = -\frac{1}{2} < 4 = f(3)$.)*

### 5. Graph Consistent with All Obtained Information

Summary of key features:

* **Domain:** $(-\infty, 2) \cup (2, +\infty)$
* **Vertical asymptote:** $x = 2$
* **Horizontal asymptote:** $y = 1$
* **$x$-intercept (zero):** $(-1, 0)$
* **$y$-intercept:** $\left(0, -\frac{1}{2}\right)$
* **Monotonicity:** strictly decreasing on $(-\infty, 2)$ and strictly decreasing on $(2, +\infty)$

```text
               y
               ^      :
               |      : |
               |      : |
               |      : \
               |      :  \
      _ _ _ _ _|_ _ _ : _ '._ _ _ _ _ _  (horizontal asymptote y = 1)
   ---..__     |      :      '--..__
          \    |      :
  ---------*---+------+-----------------> x
         (-1,0)|      :
               * (0,-1/2)
               |\     :
               | |    :
               | |    :
               |    x = 2
               |  (vertical
               |  asymptote)

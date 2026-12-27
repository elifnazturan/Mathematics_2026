# Problem 13. A Logarithm and an Asymptote

## Question

Perform a complete analysis of

$$f(x) = \frac{\ln x}{x}, \qquad x > 0.$$

Find the maximum value and the behavior at the endpoints of the domain. Explain what information is necessary for an accurate sketch.

## Solution

### 1. Domain and Intercepts

The function is explicitly defined on the open interval

$$\text{Domain of } f = (0, +\infty).$$

It is continuous and infinitely differentiable everywhere on $(0, +\infty)$.

To find the zeros ($x$-intercepts), set $f(x) = 0$:

$$\frac{\ln x}{x} = 0 \implies \ln x = 0 \implies x = 1.$$

* **$x$-intercept:** $(1, 0)$.
* **$y$-intercept:** None, since $x = 0$ is not in the domain.
* **Sign of $f(x)$:**
  * For $0 < x < 1$: $\ln x < 0$ and $x > 0 \implies f(x) < 0$.
  * For $x > 1$: $\ln x > 0$ and $x > 0 \implies f(x) > 0$.

### 2. Behavior at the Endpoints of the Domain (Asymptotes)

* **As $x \to 0^+$ (left endpoint):** Since $\ln x \to -\infty$ and $\frac{1}{x} \to +\infty$, we have

$$\lim_{x \to 0^+} \frac{\ln x}{x} = -\infty.$$

Thus, the vertical line **$x = 0$** (the $y$-axis) is a **vertical asymptote**.

* **As $x \to +\infty$ (right endpoint):** The limit has the indeterminate form $\frac{\infty}{\infty}$. Applying L'Hôpital's rule gives:

$$\lim_{x \to +\infty} \frac{\ln x}{x} = \lim_{x \to +\infty} \frac{\frac{1}{x}}{1} = \lim_{x \to +\infty} \frac{1}{x} = 0.$$

Thus, the horizontal line **$y = 0$** (the positive $x$-axis) is a **horizontal asymptote** as $x \to +\infty$. Since $f(x) > 0$ for $x > 1$, the graph approaches $y = 0$ from above.

### 3. First Derivative, Monotonicity, and Maximum Value

Applying the quotient rule to $f(x) = \frac{\ln x}{x}$:

$$f'(x) = \frac{\left(\frac{1}{x}\right) \cdot x - (\ln x) \cdot 1}{x^2} = \frac{1 - \ln x}{x^2}.$$

Since $x^2 > 0$ for all $x > 0$, the sign of $f'(x)$ depends strictly on $1 - \ln x$. Setting $f'(x) = 0$:

$$1 - \ln x = 0 \implies \ln x = 1 \implies x = e \approx 2.718.$$

Sign analysis of $f'(x)$:

* **For $0 < x < e$:** $\ln x < 1 \implies 1 - \ln x > 0 \implies f'(x) > 0$, so $f$ is **strictly increasing** on $(0, e)$.
* **For $x > e$:** $\ln x > 1 \implies 1 - \ln x < 0 \implies f'(x) < 0$, so $f$ is **strictly decreasing** on $(e, +\infty)$.

Since $f'(x)$ changes sign from positive to negative at $x = e$, the function attains a **local (and global) maximum** at $x = e$. The maximum value is:

$$f(e) = \frac{\ln e}{e} = \frac{1}{e} \approx 0.368.$$

Thus, the maximum point is $\left(e, \frac{1}{e}\right)$.

### 4. Second Derivative, Convexity, and Inflection Point

Differentiate $f'(x) = \frac{1 - \ln x}{x^2}$ using the quotient rule:

$$f''(x) = \frac{\left(-\frac{1}{x}\right)x^2 - (1 - \ln x)(2x)}{x^4} = \frac{-x - 2x(1 - \ln x)}{x^4} = \frac{2\ln x - 3}{x^3}.$$

Since $x^3 > 0$ for all $x > 0$, setting $f''(x) = 0$ gives:

$$2\ln x - 3 = 0 \implies \ln x = \frac{3}{2} \implies x = e^{3/2} = e\sqrt{e} \approx 4.482.$$

Sign analysis of $f''(x)$:

* **For $0 < x < e^{3/2}$:** $f''(x) < 0$ $\implies$ $f$ is **concave (concave down)** on $\left(0, e^{3/2}\right)$.
* **For $x > e^{3/2}$:** $f''(x) > 0$ $\implies$ $f$ is **convex (concave up)** on $\left(e^{3/2}, +\infty\right)$.

Thus, there is an **inflection point** at $x = e^{3/2}$, with $y$-coordinate:

$$f\left(e^{3/2}\right) = \frac{\ln(e^{3/2})}{e^{3/2}} = \frac{3}{2e^{3/2}} \approx 0.335.$$

### 5. What Information Is Necessary for an Accurate Sketch

To draw an accurate sketch of $f(x) = \frac{\ln x}{x}$, the following key features are essential:

* **Domain restriction ($x > 0$):** Ensures the graph exists strictly to the right of the $y$-axis.
* **Vertical asymptote ($x = 0$, $f(x) \to -\infty$):** Shows that the curve plunges downward steeply near the $y$-axis.
* **Zero / $x$-intercept at $(1, 0)$:** Marks the exact point where the function crosses from negative to positive values.
* **Global maximum at $\left(e, \frac{1}{e}\right) \approx (2.718, 0.368)$:** Locates the single peak and separates the increasing interval $(0, e)$ from the decreasing interval $(e, +\infty)$.
* **Inflection point at $\left(e^{3/2}, \frac{3}{2e^{3/2}}\right) \approx (4.482, 0.335)$:** Shows where the curve transitions from bending downward (concave) to bending upward (convex) as it flattens out.
* **Horizontal asymptote ($y = 0$ as $x \to +\infty$):** Explains why the tail stays strictly positive and gradually approaches the $x$-axis without touching it again.

### 6. Sketch of the Graph

```text
  y
  ^
  |              max (e, 1/e)
  |                .--.
  |               /    \   I (e^(3/2), 3/(2e^(3/2)))
  |              /      '--..__
--+-------------+--------------+--------> x
  0             1    e      e^(3/2)   (y = 0)
  |            /
  |           /
  |          /
  |         |
  |         |
  x = 0 (VA, -> -infty)

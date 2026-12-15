# Exercise 9. One-Sided Limits and Asymptote

## Question

Analyze the left- and right-hand limits of

$$f(x) = \frac{1}{x - 2}$$

as $x \to 2$. Does the two-sided limit exist? Interpret the result on a sketch of the graph and identify the vertical asymptote.

## Solution

### 1. Left-Hand and Right-Hand Limits as $x \to 2$

* **Left-hand limit ($x \to 2^-$):** As $x$ approaches $2$ from the left ($x < 2$), the denominator $x - 2$ approaches $0$ through negative values ($x - 2 < 0$). Since the numerator is fixed at $+1$, the fraction $\frac{1}{x - 2}$ becomes negative and grows without bound in magnitude:

$$\lim_{x \to 2^-} \frac{1}{x - 2} = -\infty$$

* **Right-hand limit ($x \to 2^+$):** As $x$ approaches $2$ from the right ($x > 2$), the denominator $x - 2$ approaches $0$ through positive values ($x - 2 > 0$). With numerator $+1$, the fraction $\frac{1}{x - 2}$ becomes positive and grows without bound:

$$\lim_{x \to 2^+} \frac{1}{x - 2} = +\infty$$

### 2. Existence of the Two-Sided Limit

The two-sided limit $\lim_{x \to 2} \frac{1}{x - 2}$ **does not exist** (not even as an infinite limit in $\mathbb{R}$), for two reasons:

1. Neither one-sided limit is a finite real number; both diverge to infinity.
2. The left-hand limit ($-\infty$) and the right-hand limit ($+\infty$) do not agree.

### 3. Vertical Asymptote and Graphical Interpretation

* **Vertical asymptote:** Because at least one of the one-sided limits at $x = 2$ is $\pm \infty$, the vertical line

$$x = 2$$

is a **vertical asymptote** of the graph of $f$.

* **Graphical interpretation:** Near $x = 2$, the graph splits into two opposite vertical branches hugging the line $x = 2$: as $x$ approaches $2$ from the left, the curve plunges downward toward $-\infty$; as $x$ approaches $2$ from the right, the curve shoots upward toward $+\infty$. Far from $x = 2$, the curve approaches the horizontal asymptote $y = 0$ as $x \to \pm \infty$.

```text
               y
               ^           |  /
               |           | /  (f(x) -> +inf as x -> 2+)
               |           |/
    -----------+-----------+-----------> x
              /|           2
             / |           |
            /  |           |
 (f(x) -> -inf as x -> 2-)

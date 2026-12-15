# Exercise 6. From a Sequence to a Function — Limit at Infinity

## Question

Compute

$$
\lim_{x \to \infty} \frac{3x^2 - x + 1}{5x^2 + 4x - 2}.
$$

Compare the method with Exercise 1. Explain what changes when moving from $n$ to a real variable $x$, and what remains unchanged.

## Solution

### 1. Step-by-Step Computation

To evaluate the limit as $x \to \infty$, divide both the numerator and the denominator by the highest power of $x$ in the expression, which is $x^2$ (valid for $x > 0$):

$$
\lim_{x \to \infty} \frac{3x^2 - x + 1}{5x^2 + 4x - 2} = \lim_{x \to \infty} \frac{\frac{3x^2}{x^2} - \frac{x}{x^2} + \frac{1}{x^2}}{\frac{5x^2}{x^2} + \frac{4x}{x^2} - \frac{2}{x^2}}
$$

Simplifying each term gives:

$$
\lim_{x \to \infty} \frac{3 - \frac{1}{x} + \frac{1}{x^2}}{5 + \frac{4}{x} - \frac{2}{x^2}}
$$

As $x \to \infty$, every term with $x$ in the denominator approaches $0$:

$$
\lim_{x \to \infty} \frac{1}{x} = 0, \qquad \lim_{x \to \infty} \frac{1}{x^2} = 0, \qquad \lim_{x \to \infty} \frac{4}{x} = 0, \qquad \lim_{x \to \infty} \frac{2}{x^2} = 0
$$

Applying the algebraic limit laws yields:

$$
\frac{3 - 0 + 0}{5 + 0 - 0} = \frac{3}{5}
$$

### 2. Comparison with Exercise 1

#### What Remains Unchanged

* **Algebraic technique:** In both Exercise 1 and Exercise 6, we factor out (or divide numerator and denominator by) the highest-degree power ($n^2$ in Exercise 1, $x^2$ in Exercise 6) to isolate the leading coefficients.
* **Dominant-term principle:** Lower-degree terms ($-x + 1$ and $4x - 2$) become negligible relative to $x^2$ for arbitrarily large inputs, so the limit is determined entirely by the ratio of the leading coefficients ($\frac{3}{5}$ here, compared to $\frac{4}{2} = 2$ in Exercise 1).
* **Limit laws:** Sum, difference, constant-multiple, and quotient rules for limits apply in the exact same way.

#### What Changes When Moving from $n$ to a Real Variable $x$

* **Domain of the argument:** In Exercise 1, $n \in \mathbb{N}$ takes only discrete positive integer values ($n = 1, 2, 3, \dots$), so $n \to \infty$ means stepping through natural numbers. Here, $x \in \mathbb{R}$ is a continuous real variable that takes *all* sufficiently large real values (including non-integers).
* **Geometric interpretation:** A sequence limit describes the eventual height of discrete points $(n, a_n)$, whereas $\lim_{x \to \infty} f(x) = \frac{3}{5}$ describes the continuous curve $y = f(x)$ approaching a **horizontal asymptote** $y = \frac{3}{5}$ as $x$ moves endlessly to the right.
* **Domain restrictions for finite $x$:** While $5x^2 + 4x - 2$ has no integer roots, as a real rational function it has vertical asymptotes where $5x^2 + 4x - 2 = 0$ (at $x = \frac{-2 \pm \sqrt{14}}{5}$). Because we take $x \to \infty$, we restrict attention to $x > \frac{-2 + \sqrt{14}}{5}$, safely away from any division by zero.

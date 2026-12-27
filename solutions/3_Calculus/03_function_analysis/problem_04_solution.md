# Problem 4. A Function with Two Vertical Asymptotes

## Question

Analyze

$$
f(x) = \frac{1}{x^2 - 1}.
$$

Determine the domain, asymptotes, sign, and monotonicity of the function on the intervals of its domain. Explain why each interval must be analyzed separately.

## Solution

### 1. Domain

The function $f(x) = \frac{1}{x^2 - 1}$ is defined for all real numbers $x$ such that the denominator is nonzero:

$$
x^2 - 1 \neq 0 \implies (x - 1)(x + 1) \neq 0 \implies x \neq -1 \quad \text{and} \quad x \neq 1.
$$

Therefore, the domain is the union of three disjoint open intervals:

$$
D_f = (-\infty, -1) \cup (-1, 1) \cup (1, +\infty).
$$

### 2. Asymptotes

* **Vertical asymptotes:** At the excluded points $x = -1$ and $x = 1$, the numerator is $1 \neq 0$ while the denominator approaches $0$. Checking the one-sided limits:
  * As $x \to -1^-$: $x^2 - 1 \to 0^+ \implies \lim_{x \to -1^-} f(x) = +\infty$.
  * As $x \to -1^+$: $x^2 - 1 \to 0^- \implies \lim_{x \to -1^+} f(x) = -\infty$.
  * As $x \to 1^-$: $x^2 - 1 \to 0^- \implies \lim_{x \to 1^-} f(x) = -\infty$.
  * As $x \to 1^+$: $x^2 - 1 \to 0^+ \implies \lim_{x \to 1^+} f(x) = +\infty$.

  Thus, **$x = -1$** and **$x = 1$** are both vertical asymptotes.

* **Horizontal asymptote:** As $x \to \pm \infty$, the denominator grows without bound:

$$
\lim_{x \to \pm \infty} \frac{1}{x^2 - 1} = 0.
$$

  Thus, **$y = 0$** (the $x$-axis) is a horizontal asymptote.

### 3. Sign of $f(x)$

Since the numerator $1$ is always positive, the sign of $f(x)$ depends solely on the sign of $x^2 - 1 = (x + 1)(x - 1)$:

* **On $(-\infty, -1)$:** $x^2 - 1 > 0 \implies f(x) > 0$ (**positive**).
* **On $(-1, 1)$:** $x^2 - 1 < 0 \implies f(x) < 0$ (**negative**).
* **On $(1, +\infty)$:** $x^2 - 1 > 0 \implies f(x) > 0$ (**positive**).

### 4. Monotonicity on Each Interval

Compute the first derivative by rewriting $f(x) = (x^2 - 1)^{-1}$ and applying the chain rule:

$$
f'(x) = -(x^2 - 1)^{-2} \cdot (2x) = \frac{-2x}{(x^2 - 1)^2}.
$$

Since the denominator $(x^2 - 1)^2$ is strictly positive everywhere in the domain, the sign of $f'(x)$ is determined entirely by the numerator $-2x$. Notice that $f'(x) = 0$ at $x = 0$ (which lies inside the middle interval $(-1, 1)$):

* **On $(-\infty, -1)$:** $x < 0 \implies -2x > 0 \implies f'(x) > 0$. The function is **strictly increasing**.
* **On $(-1, 0)$:** $x < 0 \implies -2x > 0 \implies f'(x) > 0$. The function is **strictly increasing**.
* **At $x = 0$:** $f'(0) = 0$, giving a local maximum at $(0, f(0)) = (0, -1)$.
* **On $(0, 1)$:** $x > 0 \implies -2x < 0 \implies f'(x) < 0$. The function is **strictly decreasing**.
* **On $(1, +\infty)$:** $x > 0 \implies -2x < 0 \implies f'(x) < 0$. The function is **strictly decreasing**.

### 5. Why Each Interval Must Be Analyzed Separately

The points $x = -1$ and $x = 1$ are vertical asymptotes where $f(x)$ is undefined and disconnected. Monotonicity and sign theorems require a function to be defined (and continuous) on a connected interval:

* **Sign changes across asymptotes:** Although the function never equals zero, it jumps from $+\infty$ (just to the left of $x = -1$) to $-\infty$ (just to the right of $x = -1$), and vice versa at $x = 1$.
* **Monotonicity cannot be combined across breaks:** Even though $f'(x) > 0$ on both $(-\infty, -1)$ and $(-1, 0)$, the function is **not** increasing on their union $(-\infty, -1) \cup (-1, 0)$ because values to the left of $-1$ are positive while values between $-1$ and $0$ are negative (e.g., $-2 < -0.5$, yet $f(-2) = \frac{1}{3} > -\frac{4}{3} = f(-0.5)$). Similarly, $(0, 1)$ and $(1, +\infty)$ cannot be merged into a single decreasing interval.

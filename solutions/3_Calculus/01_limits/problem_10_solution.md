# Exercise 10. Continuity of a Piecewise Function

## Question

Let

$$
f(x) = \begin{cases}
x + 1, & x < 2, \\
x^2 - 1, & x \ge 2.
\end{cases}
$$

Find whether $f$ is continuous at $x = 2$. Explicitly compare the left-hand limit, the right-hand limit, and the value of the function at $x = 2$.

## Solution

### 1. Value of the Function at $x = 2$

Since the condition $x \ge 2$ applies at $x = 2$, we use the second branch $f(x) = x^2 - 1$:

$$
f(2) = 2^2 - 1 = 4 - 1 = 3
$$

### 2. Left-Hand Limit as $x \to 2^-$

For $x < 2$, the function is defined by $f(x) = x + 1$. Taking the limit as $x$ approaches $2$ from the left gives:

$$
\lim_{x \to 2^-} f(x) = \lim_{x \to 2^-} (x + 1) = 2 + 1 = 3
$$

### 3. Right-Hand Limit as $x \to 2^+$

For $x > 2$ (part of $x \ge 2$), the function is defined by $f(x) = x^2 - 1$. Taking the limit as $x$ approaches $2$ from the right gives:

$$
\lim_{x \to 2^+} f(x) = \lim_{x \to 2^+} (x^2 - 1) = 2^2 - 1 = 4 - 1 = 3
$$

### 4. Comparison and Conclusion on Continuity at $x = 2$

Comparing the three quantities at $x = 2$:

* **Left-hand limit:** $\lim_{x \to 2^-} f(x) = 3$
* **Right-hand limit:** $\lim_{x \to 2^+} f(x) = 3$
* **Two-sided limit:** Since $\lim_{x \to 2^-} f(x) = \lim_{x \to 2^+} f(x) = 3$, the two-sided limit exists and equals $\lim_{x \to 2} f(x) = 3$
* **Function value:** $f(2) = 3$

Because all three values match—

$$
\lim_{x \to 2^-} f(x) = \lim_{x \to 2^+} f(x) = f(2) = 3
$$

—the function $f$ **is continuous** at $x = 2$.

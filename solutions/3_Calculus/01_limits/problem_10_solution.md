# Exercise 10. Continuity of a Piecewise Function

## Question

Find $a$ so that

$$
f(x) = \begin{cases}
ax + 1, & x < 2, \\
x^2 - 1, & x \ge 2
\end{cases}
$$

is continuous at $x = 2$. Explicitly compare the left-hand limit, the right-hand limit, and the value of the function at $x = 2$.

## Solution

### 1. Value of the Function at $x = 2$

Since the condition $x \ge 2$ includes $x = 2$, we use the second branch $f(x) = x^2 - 1$:

$$
f(2) = 2^2 - 1 = 4 - 1 = 3.
$$

### 2. Left-Hand Limit as $x \to 2^-$

For $x < 2$, the function is defined by $f(x) = ax + 1$. Taking the limit as $x$ approaches $2$ from the left gives:

$$
\lim_{x \to 2^-} f(x) = \lim_{x \to 2^-} (ax + 1) = 2a + 1.
$$

### 3. Right-Hand Limit as $x \to 2^+$

For $x > 2$ (part of $x \ge 2$), the function is defined by $f(x) = x^2 - 1$. Taking the limit as $x$ approaches $2$ from the right gives:

$$
\lim_{x \to 2^+} f(x) = \lim_{x \to 2^+} (x^2 - 1) = 2^2 - 1 = 4 - 1 = 3.
$$

### 4. Explicit Comparison and Solving for $a$

For $f$ to be continuous at $x = 2$, the left-hand limit, the right-hand limit, and the value of the function at $x = 2$ must all be equal:

$$
\lim_{x \to 2^-} f(x) = \lim_{x \to 2^+} f(x) = f(2).
$$

Comparing the three quantities:

* **Left-hand limit:** $\lim_{x \to 2^-} f(x) = 2a + 1$
* **Right-hand limit:** $\lim_{x \to 2^+} f(x) = 3$
* **Function value at $x = 2$:** $f(2) = 3$

The right-hand limit and the function value already match ($\lim_{x \to 2^+} f(x) = f(2) = 3$). Setting the left-hand limit equal to $3$ gives:

$$
2a + 1 = 3
$$

$$
2a = 2
$$

$$
a = 1.
$$

### 5. Verification

Substituting $a = 1$ back into the left-hand limit confirms that all three quantities agree:

$$
\lim_{x \to 2^-} f(x) = 2(1) + 1 = 3 = \lim_{x \to 2^+} f(x) = f(2).
$$

Therefore, $f$ is continuous at $x = 2$ if and only if **$a = 1$**.

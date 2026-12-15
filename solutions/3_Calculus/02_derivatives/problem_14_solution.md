# Problem 14. Continuity and Differentiability of a Piecewise Function

## Question

Investigate the behavior at $x = 0$ of

$$
f(x) = \begin{cases}
x^2, & x \ge 0, \\
ax, & x < 0.
\end{cases}
$$

For which values of $a$ is the function continuous? For which values do the one-sided derivatives exist and agree? For which value of $a$ is the function differentiable? Explain why continuity alone is not sufficient.

## Solution

### 1. Continuity at $x = 0$

To check continuity at $x = 0$, compute the function value, the right-hand limit, and the left-hand limit:

* **Function value at $x = 0$:** Using the branch $x \ge 0$, we have $f(0) = 0^2 = 0$.
* **Right-hand limit ($x \to 0^+$):** For $x > 0$, $f(x) = x^2$, so

$$
\lim_{x \to 0^+} f(x) = \lim_{x \to 0^+} x^2 = 0.
$$

* **Left-hand limit ($x \to 0^-$):** For $x < 0$, $f(x) = ax$, so

$$
\lim_{x \to 0^-} f(x) = \lim_{x \to 0^-} (ax) = a \cdot 0 = 0.
$$

Because

$$
\lim_{x \to 0^-} f(x) = 0 = \lim_{x \to 0^+} f(x) = f(0)
$$

for **every real number $a \in \mathbb{R}$**, the function $f$ is continuous at $x = 0$ for **all $a \in \mathbb{R}$**.

### 2. Existence and Agreement of the One-Sided Derivatives at $x = 0$

Compute the right-hand derivative $f'_+(0)$ and the left-hand derivative $f'_-(0)$ from the definition:

* **Right-hand derivative ($x \to 0^+$):**

$$
f'_+(0) = \lim_{h \to 0^+} \frac{f(0 + h) - f(0)}{h} = \lim_{h \to 0^+} \frac{h^2 - 0}{h} = \lim_{h \to 0^+} h = 0.
$$

* **Left-hand derivative ($x \to 0^-$):**

$$
f'_-(0) = \lim_{h \to 0^-} \frac{f(0 + h) - f(0)}{h} = \lim_{h \to 0^-} \frac{ah - 0}{h} = \lim_{h \to 0^-} a = a.
$$

Both one-sided derivatives exist for every $a \in \mathbb{R}$ ($f'_+(0) = 0$ and $f'_-(0) = a$). They **agree** ($f'_-(0) = f'_+(0)$) if and only if

$$
a = 0.
$$

### 3. Differentiability at $x = 0$

A function is differentiable at $x = 0$ if and only if both one-sided derivatives exist and are equal. Therefore, $f$ is differentiable at $x = 0$ only for

$$
a = 0
$$

(in which case $f'(0) = 0$).

### 4. Why Continuity Alone Is Not Sufficient

* **Continuity means connected, not smooth:** Continuity at $x = 0$ guarantees that the two branches meet at the same point $(0, 0)$ without a jump or hole, which holds for every $a \in \mathbb{R}$.
* **Different slopes still form a corner:** For any $a \neq 0$, the line $y = ax$ approaches $(0, 0)$ from the left with slope $a$, while the parabola $y = x^2$ leaves $(0, 0)$ to the right with slope $0$. Because $a \neq 0$, the graph forms a sharp corner ("kink") at $(0, 0)$—there is no unique tangent line—so $f$ is continuous at $x = 0$ yet not differentiable there.

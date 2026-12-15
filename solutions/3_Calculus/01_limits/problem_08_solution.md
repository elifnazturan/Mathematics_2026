# Exercise 8. Square Root in a Function Limit

## Question

Compute

$$
\lim_{x \to 4} \frac{\sqrt{x} - 2}{x - 4}
$$

by rationalizing the numerator. Compare this idea with Exercise 3, which involves a sequence.

## Solution

### 1. Identifying the Indeterminate Form and Rationalizing the Numerator

Direct substitution of $x = 4$ gives

$$
\frac{\sqrt{4} - 2}{4 - 4} = \frac{2 - 2}{0} = \frac{0}{0},
$$

which is an indeterminate form of type $\frac{0}{0}$.

To remove the indeterminacy, multiply and divide by the conjugate of the numerator, $\sqrt{x} + 2$:

$$
\lim_{x \to 4} \frac{\sqrt{x} - 2}{x - 4} = \lim_{x \to 4} \frac{(\sqrt{x} - 2)(\sqrt{x} + 2)}{(x - 4)(\sqrt{x} + 2)}
$$

Using the difference of squares identity $(a - b)(a + b) = a^2 - b^2$ in the numerator gives $(\sqrt{x})^2 - 2^2 = x - 4$:

$$
\lim_{x \to 4} \frac{x - 4}{(x - 4)(\sqrt{x} + 2)}
$$

### 2. Canceling the Common Factor and Evaluating the Limit

As $x \to 4$ with $x \neq 4$, we have $x - 4 \neq 0$, so we can cancel the common factor $x - 4$:

$$
\lim_{x \to 4} \frac{x - 4}{(x - 4)(\sqrt{x} + 2)} = \lim_{x \to 4} \frac{1}{\sqrt{x} + 2}
$$

Since $\sqrt{x} + 2$ is continuous at $x = 4$, substituting $x = 4$ yields:

$$
\frac{1}{\sqrt{4} + 2} = \frac{1}{2 + 2} = \frac{1}{4}
$$

### 3. Comparison with Exercise 3 (Sequence Limit)

* **Same algebraic mechanism:** Both exercises use conjugate multiplication and the difference of squares $(a - b)(a + b) = a^2 - b^2$ to eliminate a square root and expose a canceling factor.
* **Different indeterminate forms and cancellations:** In Exercise 3, $\lim_{n \to \infty}\left(\sqrt{n^2 + 5n} - n\right)$ starts as $\infty - \infty$, and rationalizing cancels the dominant $n^2$ terms to turn the expression into a $\frac{\infty}{\infty}$ ratio that settles at $\frac{5}{2}$. Here, $\lim_{x \to 4}\frac{\sqrt{x} - 2}{x - 4}$ starts as $\frac{0}{0}$, and rationalizing creates the vanishing factor $x - 4$ in the numerator so it cancels directly with $x - 4$ in the denominator.
* **Discrete sequence vs. continuous variable:** Exercise 3 tracks a discrete sequence index $n \to \infty$, whereas this exercise tracks a continuous real variable $x \to 4$ approaching a finite point (where the function has a removable hole at $\left(4, \frac{1}{4}\right)$).

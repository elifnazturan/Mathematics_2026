# Exercise 3. Square Root and Removing an Indeterminate Form

## Question

Compute

$$
\lim_{n \to \infty} \left(\sqrt{n^2 + 5n} - n\right).
$$

Use the conjugate expression and explain why this transformation removes the difficulty.

## Solution

### 1. Identifying the Indeterminate Form

As $n \to \infty$, we have $\sqrt{n^2 + 5n} \to \infty$ and $n \to \infty$, so the expression has the indeterminate form $\infty - \infty$. Because two large quantities are subtracted from one another, the limit cannot be read off directly without rewriting the expression.

### 2. Step-by-Step Computation Using the Conjugate

Multiply and divide by the conjugate expression $\sqrt{n^2 + 5n} + n$:

$$
\lim_{n \to \infty} \left(\sqrt{n^2 + 5n} - n\right) = \lim_{n \to \infty} \frac{\left(\sqrt{n^2 + 5n} - n\right)\left(\sqrt{n^2 + 5n} + n\right)}{\sqrt{n^2 + 5n} + n}
$$

Apply the difference of squares identity $(a - b)(a + b) = a^2 - b^2$ in the numerator:

$$
\lim_{n \to \infty} \frac{\left(\sqrt{n^2 + 5n}\right)^2 - n^2}{\sqrt{n^2 + 5n} + n} = \lim_{n \to \infty} \frac{(n^2 + 5n) - n^2}{\sqrt{n^2 + 5n} + n} = \lim_{n \to \infty} \frac{5n}{\sqrt{n^2 + 5n} + n}
$$

Now divide both the numerator and the denominator by $n$ (using $\sqrt{n^2} = n$ for $n > 0$):

$$
\lim_{n \to \infty} \frac{\frac{5n}{n}}{\frac{\sqrt{n^2 + 5n}}{n} + \frac{n}{n}} = \lim_{n \to \infty} \frac{5}{\sqrt{\frac{n^2 + 5n}{n^2}} + 1} = \lim_{n \to \infty} \frac{5}{\sqrt{1 + \frac{5}{n}} + 1}
$$

Since $\lim_{n \to \infty} \frac{5}{n} = 0$, evaluating the limit gives:

$$
\frac{5}{\sqrt{1 + 0} + 1} = \frac{5}{1 + 1} = \frac{5}{2}
$$

### 3. Why This Transformation Removes the Difficulty

* **Cancellation of the dominant $n^2$ terms:** Rationalizing the numerator via the identity $(a - b)(a + b) = a^2 - b^2$ eliminates the square root in the numerator and explicitly cancels out the competing leading terms $n^2 - n^2$, leaving only the lower-degree linear term $5n$.
* **Conversion from $\infty - \infty$ to $\frac{\infty}{\infty}$:** Moving the conjugate to the denominator replaces the unstable subtraction $\sqrt{n^2 + 5n} - n$ ($\infty - \infty$) with the sum $\sqrt{n^2 + 5n} + n$ ($\infty + \infty$). In a sum of two positive terms growing at the same rate $n$, there is no cancellation—both terms reinforce each other with leading order $2n$, allowing standard division by the highest power $n$ to reveal the finite ratio $\frac{5}{2}$.

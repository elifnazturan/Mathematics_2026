# Exercise 1. Dominant Terms in a Sequence

## Question

Compute

$$
\lim_{n \to \infty} \frac{4n^2 - 3n + 1}{2n^2 + 5n - 7}.
$$

Explain why the highest-degree terms determine the result.

## Solution

### 1. Step-by-Step Computation

To evaluate the limit as $n \to \infty$, divide both the numerator and the denominator by the highest power of $n$ appearing in the expression, which is $n^2$:

$$
\lim_{n \to \infty} \frac{4n^2 - 3n + 1}{2n^2 + 5n - 7} = \lim_{n \to \infty} \frac{\frac{4n^2}{n^2} - \frac{3n}{n^2} + \frac{1}{n^2}}{\frac{2n^2}{n^2} + \frac{5n}{n^2} - \frac{7}{n^2}}
$$

Simplifying each term yields:

$$
\lim_{n \to \infty} \frac{4 - \frac{3}{n} + \frac{1}{n^2}}{2 + \frac{5}{n} - \frac{7}{n^2}}
$$

As $n \to \infty$, every term with $n$ in the denominator approaches $0$:

$$
\lim_{n \to \infty} \frac{3}{n} = 0, \qquad \lim_{n \to \infty} \frac{1}{n^2} = 0, \qquad \lim_{n \to \infty} \frac{5}{n} = 0, \qquad \lim_{n \to \infty} \frac{7}{n^2} = 0
$$

Applying the quotient rule for limits gives:

$$
\frac{4 - 0 + 0}{2 + 0 - 0} = \frac{4}{2} = 2
$$

### 2. Why the Highest-Degree Terms Determine the Result

Factoring out the leading term $n^2$ from both the numerator and the denominator makes the relative sizes of the terms explicit:

$$
\frac{4n^2 - 3n + 1}{2n^2 + 5n - 7} = \frac{n^2\left(4 - \frac{3}{n} + \frac{1}{n^2}\right)}{n^2\left(2 + \frac{5}{n} - \frac{7}{n^2}\right)} = \frac{4 - \frac{3}{n} + \frac{1}{n^2}}{2 + \frac{5}{n} - \frac{7}{n^2}}
$$

* **Growth rate dominance:** For very large $n$, $n^2$ grows much faster than $n$ and the constant terms. The lower-degree terms ($-3n + 1$ and $5n - 7$) become negligible percentages of the leading terms $4n^2$ and $2n^2$ because their ratios to $n^2$ vanish as $n \to \infty$.
* **Asymptotic equivalence:** Consequently, the numerator behaves asymptotically like $4n^2$ and the denominator behaves asymptotically like $2n^2$. Since the common growth factor $n^2$ cancels out, the limit is governed solely by the ratio of their leading coefficients, $\frac{4}{2} = 2$.

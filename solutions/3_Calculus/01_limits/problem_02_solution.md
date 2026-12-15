# Exercise 2. Different Growth Rates

## Question

Compute

$$
\lim_{n \to \infty} \frac{3n + 1}{n^2 + 4}, \qquad \lim_{n \to \infty} \frac{2n^3 - n}{5n^2 + 1}.
$$

Compare the two cases and make a general observation about the degrees of the polynomials in the numerator and the denominator.

## Solution

### 1. First Limit: $\lim_{n \to \infty} \frac{3n + 1}{n^2 + 4}$

Divide both the numerator and the denominator by the highest power of $n$ in the denominator, which is $n^2$:

$$
\lim_{n \to \infty} \frac{3n + 1}{n^2 + 4} = \lim_{n \to \infty} \frac{\frac{3n}{n^2} + \frac{1}{n^2}}{\frac{n^2}{n^2} + \frac{4}{n^2}} = \lim_{n \to \infty} \frac{\frac{3}{n} + \frac{1}{n^2}}{1 + \frac{4}{n^2}}
$$

As $n \to \infty$, $\frac{3}{n} \to 0$, $\frac{1}{n^2} \to 0$, and $\frac{4}{n^2} \to 0$. Therefore:

$$
\lim_{n \to \infty} \frac{3n + 1}{n^2 + 4} = \frac{0 + 0}{1 + 0} = \frac{0}{1} = 0
$$

### 2. Second Limit: $\lim_{n \to \infty} \frac{2n^3 - n}{5n^2 + 1}$

Divide both the numerator and the denominator by the highest power of $n$ in the denominator, $n^2$:

$$
\lim_{n \to \infty} \frac{2n^3 - n}{5n^2 + 1} = \lim_{n \to \infty} \frac{\frac{2n^3}{n^2} - \frac{n}{n^2}}{\frac{5n^2}{n^2} + \frac{1}{n^2}} = \lim_{n \to \infty} \frac{2n - \frac{1}{n}}{5 + \frac{1}{n^2}}
$$

As $n \to \infty$, the numerator $2n - \frac{1}{n} \to +\infty$ while the denominator $5 + \frac{1}{n^2} \to 5 > 0$. Consequently, the sequence grows without bound:

$$
\lim_{n \to \infty} \frac{2n^3 - n}{5n^2 + 1} = +\infty
$$

*(Equivalently, the sequence diverges to $+\infty$.)*

### 3. Comparison and General Observation on Polynomial Degrees

* **Comparison of the two cases:**
  * In the first limit, the denominator ($n^2 + 4$, degree $2$) grows much faster than the numerator ($3n + 1$, degree $1$), pulling the fraction down to $0$.
  * In the second limit, the numerator ($2n^3 - n$, degree $3$) grows much faster than the denominator ($5n^2 + 1$, degree $2$), pushing the fraction toward $+\infty$.
* **General rule for rational functions $\frac{P(n)}{Q(n)}$ as $n \to \infty$:** Let $\deg(P)$ and $\deg(Q)$ denote the degrees of the polynomials $P(n)$ and $Q(n)$, with leading coefficients $a_p \neq 0$ and $b_q \neq 0$:
  1. **$\deg(P) < \deg(Q)$:** The denominator dominates, so $\lim_{n \to \infty} \frac{P(n)}{Q(n)} = 0$.
  2. **$\deg(P) = \deg(Q)$:** Both grow at the same rate, so $\lim_{n \to \infty} \frac{P(n)}{Q(n)} = \frac{a_p}{b_q}$ (ratio of leading coefficients).
  3. **$\deg(P) > \deg(Q)$:** The numerator dominates, so $\lim_{n \to \infty} \frac{P(n)}{Q(n)} = \pm\infty$ (with the sign determined by the sign of $\frac{a_p}{b_q}$).

# Exercise 11. $n$-th Root

## Question

Compute

$$
\lim_{n \to \infty} \sqrt[n]{5^n + 2^n}.
$$

Explain which term is dominant and why the transformation looks different from the quotient-of-polynomials case.

## Solution

### 1. Which Term Is Dominant

Inside the radical $5^n + 2^n$, the dominant term as $n \to \infty$ is **$5^n$**. Because $5 > 2 > 0$, the exponential base $5$ grows faster than $2$, so the ratio $\left(\frac{2}{5}\right)^n \to 0$ as $n \to \infty$, making $2^n$ negligible compared to $5^n$.

### 2. Step-by-Step Computation

Factor out the dominant exponential term $5^n$ inside the $n$-th root:

$$
\lim_{n \to \infty} \sqrt[n]{5^n + 2^n} = \lim_{n \to \infty} \sqrt[n]{5^n \left(1 + \frac{2^n}{5^n}\right)} = \lim_{n \to \infty} \sqrt[n]{5^n \left(1 + \left(\frac{2}{5}\right)^n\right)}
$$

Using the product rule for roots $\sqrt[n]{ab} = \sqrt[n]{a}\,\sqrt[n]{b}$ and $\sqrt[n]{5^n} = 5$ (for $n \ge 1$):

$$
\lim_{n \to \infty} \left(5 \cdot \sqrt[n]{1 + \left(\frac{2}{5}\right)^n}\right) = \lim_{n \to \infty} \left(5 \cdot \left(1 + \left(\frac{2}{5}\right)^n\right)^{\frac{1}{n}}\right)
$$

As $n \to \infty$, we have $\left(\frac{2}{5}\right)^n \to 0$, so the expression inside the parentheses approaches $1$, while the exponent $\frac{1}{n} \to 0$. Even more directly, we can bound the expression using the squeeze principle for $n \ge 1$:

$$
5 = \sqrt[n]{5^n} \le \sqrt[n]{5^n + 2^n} \le \sqrt[n]{5^n + 5^n} = \sqrt[n]{2 \cdot 5^n} = 5 \cdot 2^{\frac{1}{n}}
$$

Since $\lim_{n \to \infty} 2^{\frac{1}{n}} = 1$, both the lower bound $5$ and the upper bound $5 \cdot 2^{\frac{1}{n}}$ converge to $5$ as $n \to \infty$. Therefore:

$$
\lim_{n \to \infty} \sqrt[n]{5^n + 2^n} = 5
$$

### 3. Why This Transformation Looks Different from the Quotient-of-Polynomials Case

* **Exponential growth vs. polynomial powers:** For a quotient of polynomials, the degree is fixed and we divide numerator and denominator by $n^k$, leaving rational terms like $\frac{c}{n^m} \to 0$ and a constant ratio of leading coefficients. Here, the base $5$ is raised to the growing power $n$ *and* the root index itself grows with $n$ ($\frac{1}{n}$-th power), so factoring out $5^n$ pulls out the constant $5$ directly rather than canceling a power of $n$.
* **Vanishing ratio vs. vanishing exponent:** In polynomial quotients, dividing by the highest power leaves terms whose numerators are constant while denominators grow ($n \to \infty$). Here, factoring out $5^n$ produces the ratio $\left(\frac{2}{5}\right)^n$ of two exponential functions with different bases (which goes to $0$ because the base $\frac{2}{5} < 1$), combined with an outer root $\sqrt[n]{\,\cdot\,}$ whose order increases with $n$.

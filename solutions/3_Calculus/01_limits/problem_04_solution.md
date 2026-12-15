# Exercise 4. Powers and Oscillation

## Question

Analyze

$$
\left(\frac{2}{3}\right)^n, \qquad \left(\frac{3}{2}\right)^n, \qquad (-1)^n, \qquad \frac{(-1)^n}{n}.
$$

Identify the type of behavior for each sequence and justify your answer.

## Solution

### 1. Sequence 1: $a_n = \left(\frac{2}{3}\right)^n$

* **Type of behavior:** **Convergent to $0$** (monotonically decreasing toward $0$).
* **Justification:** This is a geometric sequence $r^n$ with common ratio $r = \frac{2}{3}$. Since $|r| = \frac{2}{3} < 1$, each successive term is two-thirds of the previous term, so the terms shrink steadily toward $0$:

$$
\lim_{n \to \infty} \left(\frac{2}{3}\right)^n = 0
$$

*(Formally, given any $\varepsilon > 0$, choosing $N > \frac{\ln \varepsilon}{\ln(2/3)}$ guarantees $\left|\left(\frac{2}{3}\right)^n - 0\right| = \left(\frac{2}{3}\right)^n < \varepsilon$ for all $n > N$.)*

### 2. Sequence 2: $b_n = \left(\frac{3}{2}\right)^n$

* **Type of behavior:** **Divergent to $+\infty$** (unbounded exponential growth).
* **Justification:** This is a geometric sequence $r^n$ with common ratio $r = \frac{3}{2} = 1.5 > 1$. Writing $\frac{3}{2} = 1 + \frac{1}{2}$ and applying Bernoulli's inequality gives

$$
\left(\frac{3}{2}\right)^n = \left(1 + \frac{1}{2}\right)^n \ge 1 + \frac{n}{2}
$$

As $n \to \infty$, $1 + \frac{n}{2} \to +\infty$, so the sequence grows without bound:

$$
\lim_{n \to \infty} \left(\frac{3}{2}\right)^n = +\infty
$$

### 3. Sequence 3: $c_n = (-1)^n$

* **Type of behavior:** **Divergent by bounded oscillation** (no limit exists).
* **Justification:** The terms alternate endlessly between $-1$ and $1$:

$$
c_n = \begin{cases} -1, & \text{if } n \text{ is odd}, \\ 1, & \text{if } n \text{ is even}. \end{cases}
$$

Because the even-indexed subsequence $c_{2k} = 1$ converges to $1$ while the odd-indexed subsequence $c_{2k+1} = -1$ converges to $-1$ ($1 \neq -1$), the sequence cannot settle near a single number, so $\lim_{n \to \infty} (-1)^n$ does not exist.

### 4. Sequence 4: $d_n = \frac{(-1)^n}{n}$

* **Type of behavior:** **Convergent to $0$ via damped oscillation** (alternating sign with shrinking amplitude).
* **Justification:** Although the sign alternates between positive and negative on every step, the magnitude $\left|d_n\right| = \frac{1}{n}$ approaches $0$ as $n \to \infty$. For every $n \ge 1$, the terms are bounded by

$$
-\frac{1}{n} \le \frac{(-1)^n}{n} \le \frac{1}{n}
$$

Since $\lim_{n \to \infty} \left(-\frac{1}{n}\right) = 0$ and $\lim_{n \to \infty} \frac{1}{n} = 0$, the **Squeeze Theorem** implies

$$
\lim_{n \to \infty} \frac{(-1)^n}{n} = 0
$$

*(This shows that oscillation in sign does not prevent convergence as long as the oscillation amplitude vanishes as $n \to \infty$.)*

### Summary Comparison

| Sequence | Behavior Type | Limit as $n \to \infty$ | Key Reason |
| :--- | :--- | :--- | :--- |
| $\left(\frac{2}{3}\right)^n$ | Convergent (monotonic decay) | $0$ | Geometric ratio $\|r\| = \frac{2}{3} < 1$ |
| $\left(\frac{3}{2}\right)^n$ | Divergent (unbounded growth) | $+\infty$ | Geometric ratio $r = \frac{3}{2} > 1$ |
| $(-1)^n$ | Divergent (persistent oscillation) | Does not exist | Two subsequences approach $-1$ and $1$ |
| $\frac{(-1)^n}{n}$ | Convergent (damped oscillation) | $0$ | Alternating sign damped by $\frac{1}{n} \to 0$ |

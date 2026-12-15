# Exercise 5. A Classic Limit Leading to the Number $e$

## Question

Compute

$$
\lim_{n \to \infty} \left(1 + \frac{1}{n}\right)^n.
$$

Compute several values for increasing $n$. Compare the observed behavior with the value of the limit. Explain why a few values do not constitute a proof.

## Solution

### 1. Value of the Limit

By definition of Euler's number $e$, this fundamental limit is

$$
\lim_{n \to \infty} \left(1 + \frac{1}{n}\right)^n = e \approx 2.718281828459\ldots
$$

### 2. Computing Values for Increasing $n$

Let $a_n = \left(1 + \frac{1}{n}\right)^n$. Evaluating $a_n$ for several increasing values of $n$ gives:

| $n$ | Expression $\left(1 + \frac{1}{n}\right)^n$ | Approximate Decimal Value | Difference $e - a_n$ |
| :--- | :--- | :--- | :--- |
| $1$ | $(1 + 1)^1 = 2$ | $2.000000$ | $0.718282$ |
| $2$ | $\left(1 + \frac{1}{2}\right)^2 = \frac{9}{4}$ | $2.250000$ | $0.468282$ |
| $5$ | $\left(1 + \frac{1}{5}\right)^5 = \frac{7776}{3125}$ | $2.488320$ | $0.229962$ |
| $10$ | $(1.1)^{10}$ | $2.593742$ | $0.124539$ |
| $100$ | $(1.01)^{100}$ | $2.704814$ | $0.013468$ |
| $1000$ | $(1.001)^{1000}$ | $2.716924$ | $0.001358$ |
| $10000$ | $(1.0001)^{10000}$ | $2.718146$ | $0.000136$ |

### 3. Comparison of Observed Behavior with the Limit Value

* **Monotonic increase:** As $n$ increases, the sequence values $a_n$ grow steadily ($2 < 2.25 < 2.48832 < \dots$) and approach $e \approx 2.7182818$ strictly from below ($a_n < e$ for all $n \ge 1$).
* **Competing effects:** Inside the parentheses, the base $1 + \frac{1}{n}$ shrinks toward $1$, which tends to pull the value down toward $1$; simultaneously, the exponent $n$ grows toward $\infty$, which tends to push the value upward. These two opposing effects balance out at the finite limit $e \approx 2.7182818$.
* **Rate of convergence:** Notice from the last column that multiplying $n$ by $10$ reduces the error $e - a_n$ by roughly a factor of $10$ (since $e - a_n \approx \frac{e}{2n}$ for large $n$).

### 4. Why a Few Values Do Not Constitute a Proof

* **Limits depend on asymptotic tail behavior, not finitely many terms:** Changing, inspecting, or computing any finite number of terms (even up to $n = 10\,000$ or $n = 10^9$) tells us nothing with certainty about what happens for arbitrarily large $n \to \infty$. A sequence can appear to level off near one number for millions of terms and then diverge or converge to a completely different value later on.
* **Numerical approximations cannot establish exact equality:** A finite table only suggests that $a_n$ gets close to roughly $2.718$; it cannot prove that the sequence is bounded above by $3$, that it increases monotonically for *all* $n \in \mathbb{N}$, or that its exact limit is the specific irrational constant $e$ rather than a nearby number such as $2.718282$.
* **What a rigorous proof requires:** To prove convergence rigorously, one must use general algebraic or analytic arguments valid for all $n$—for instance, expanding $\left(1 + \frac{1}{n}\right)^n$ via the Binomial Theorem to show that $a_n$ is strictly increasing and bounded above by $3$ (hence convergent by the Monotone Convergence Theorem), or taking logarithms and evaluating $\lim_{n \to \infty} n \ln\left(1 + \frac{1}{n}\right) = 1$.

# Problem 11. Derivative from the Definition

## Question

Using only

$$
f'(x) = \lim_{h \to 0} \frac{f(x + h) - f(x)}{h},
$$

find the derivative of $f(x) = x^2$. Compare the result with the power rule and indicate where the limit is used in the calculation.

## Solution

### 1. Computing the Derivative from the Limit Definition

For $f(x) = x^2$, we first write out $f(x + h)$:

$$
f(x + h) = (x + h)^2 = x^2 + 2xh + h^2.
$$

Substitute $f(x + h)$ and $f(x) = x^2$ into the difference quotient:

$$
\frac{f(x + h) - f(x)}{h} = \frac{(x^2 + 2xh + h^2) - x^2}{h} = \frac{2xh + h^2}{h}.
$$

For $h \neq 0$, factor out $h$ in the numerator and simplify:

$$
\frac{2xh + h^2}{h} = \frac{h(2x + h)}{h} = 2x + h.
$$

Now apply the limit as $h \to 0$:

$$
f'(x) = \lim_{h \to 0} \frac{f(x + h) - f(x)}{h} = \lim_{h \to 0} (2x + h) = 2x + 0 = 2x.
$$

### 2. Where the Limit Is Used in the Calculation

* **Before taking the limit ($h \neq 0$):** In the difference quotient $\frac{2xh + h^2}{h}$, direct substitution of $h = 0$ would yield $\frac{0}{0}$. Because a limit as $h \to 0$ examines values of $h$ arbitrarily close to $0$ *without* setting $h = 0$, we are allowed to cancel the common factor $h$ and obtain the simplified expression $2x + h$.
* **Evaluating the limit ($h \to 0$):** Once $h$ is canceled, the limit is evaluated by letting $h$ approach $0$ in $2x + h$. Since $2x$ does not depend on $h$ and $h \to 0$, the remaining term $h$ vanishes, leaving the exact instantaneous rate of change $2x$.

### 3. Comparison with the Power Rule

* **Same result:** Applying the power rule $\frac{d}{dx}(x^n) = nx^{n-1}$ with $n = 2$ gives $\frac{d}{dx}(x^2) = 2x^{2-1} = 2x$, which matches the limit calculation exactly.
* **Conceptual role:** The power rule is a fast computational shortcut derived from the limit definition; working through the limit shows *why* the exponent $2$ comes down in front and reduces by $1$ (from the expansion $(x + h)^2 = x^2 + 2xh + h^2$, dividing by $h$, and letting $h \to 0$).

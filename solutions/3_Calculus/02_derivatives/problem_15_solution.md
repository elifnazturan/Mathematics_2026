# Problem 15. The Difference Quotient as a Check of the Derivative

## Question

Choose one function from the problem set and a point $x_0$ at which the derivative exists. Compute $f'(x_0)$ exactly, and then calculate

$$
\frac{f(x_0 + h) - f(x_0)}{h}
$$

for $h = 1$, $0.1$, and $0.01$. Compare the values with $f'(x_0)$ and explain why the difference quotient approaching a single number is consistent with the definition of the derivative, while a few computations do not replace a limit argument.

## Solution

### 1. Chosen Function, Point, and Exact Derivative

Consider the function

$$
f(x) = x^2 - 3x + 1
$$

and the point $x_0 = 2$. Differentiating term by term gives

$$
f'(x) = 2x - 3,
$$

so at $x_0 = 2$ the exact derivative is

$$
f'(2) = 2(2) - 3 = 1.
$$

### 2. Computing the Difference Quotient for $h = 1$, $0.1$, and $0.01$

For $x_0 = 2$, we have $f(2) = 2^2 - 3(2) + 1 = -1$, and

$$
f(2 + h) = (2 + h)^2 - 3(2 + h) + 1 = (4 + 4h + h^2) - (6 + 3h) + 1 = -1 + h + h^2.
$$

Thus, for any $h \neq 0$, the difference quotient simplifies to

$$
\frac{f(2 + h) - f(2)}{h} = \frac{(-1 + h + h^2) - (-1)}{h} = \frac{h + h^2}{h} = 1 + h.
$$

Evaluating this expression for each specified value of $h$:

* **For $h = 1$:**

$$
\frac{f(2 + 1) - f(2)}{1} = 1 + 1 = 2.
$$

* **For $h = 0.1$:**

$$
\frac{f(2 + 0.1) - f(2)}{0.1} = 1 + 0.1 = 1.1.
$$

* **For $h = 0.01$:**

$$
\frac{f(2 + 0.01) - f(2)}{0.01} = 1 + 0.01 = 1.01.
$$

| $h$ | $x_0 + h$ | Difference Quotient $\frac{f(2 + h) - f(2)}{h}$ | Difference from $f'(2) = 1$ |
| :--- | :--- | :--- | :--- |
| $1$ | $3$ | $2$ | $+1$ |
| $0.1$ | $2.1$ | $1.1$ | $+0.1$ |
| $0.01$ | $2.01$ | $1.01$ | $+0.01$ |

### 3. Comparison with $f'(2)$ and Why a Limit Argument Is Still Necessary

* **Consistency with the definition of the derivative:** By definition, $f'(2) = \lim_{h \to 0} \frac{f(2 + h) - f(2)}{h}$. As $h$ shrinks toward $0$ ($1 \to 0.1 \to 0.01$), the average rates of change (slopes of the secant lines through $(2, -1)$ and $(2 + h, f(2 + h))$) move closer and closer to $1$ ($2 \to 1.1 \to 1.01$), which matches the exact derivative $f'(2) = 1$.
* **Why a few computations do not replace a limit argument:** Checking only three values of $h$ inspects finitely many discrete points and cannot guarantee that the limit exists for *all* sequences or paths approaching $h \to 0$ (for example, a function with a corner or oscillation could look well-behaved at specific step sizes while lacking a two-sided limit overall). A formal limit argument establishes the behavior across every sufficiently small neighborhood around $h = 0$, rather than relying on sample calculations alone.

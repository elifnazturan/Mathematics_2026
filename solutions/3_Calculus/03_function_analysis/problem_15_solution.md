# Problem 15. Find the Error in the Monotonicity Analysis

## Question

For the function

$$
f(x) = x^3 - 3x
$$

the derivative was correctly computed as

$$
f'(x) = 3(x - 1)(x + 1).
$$

However, a student wrote the following conclusion:

> The derivative is positive between its zeros and negative outside them. Therefore, the function is decreasing on $(-\infty, -1) \cup (1, \infty)$, increasing on $(-1, 1)$, has a local minimum at $x = -1$, and a local maximum at $x = 1$.

1. Without differentiating again, explain why merely identifying the zeros of the derivative does not justify the stated sign chart, and find the error in the student's reasoning.
2. Construct the correct sign chart for $f'(x)$.
3. Give the correct intervals of monotonicity and the character of the extrema.
4. In each of the three intervals, choose one simple test point and show that the sign of the derivative confirms your classification.

## Solution

### 1. Why Identifying Zeros Is Not Enough and Finding the Error

Merely finding the zeros $x = -1$ and $x = 1$ of $f'(x)$ only tells us where $f'(x) = 0$ (i.e., where the graph crosses or touches the $x$-axis). Zeros alone split the real line into three intervals—$(-\infty, -1)$, $(-1, 1)$, and $(1, \infty)$—but they do **not** determine whether the expression is positive or negative on each interval. To justify a sign chart, one must also determine the sign of the leading coefficient (or analyze the sign of each factor, or evaluate test points).

**The student's error:** The student inverted the signs of the quadratic derivative $f'(x) = 3(x - 1)(x + 1) = 3x^2 - 3$. Because the leading coefficient is $3 > 0$, the graph of $f'(x)$ is an **upward-opening parabola**, which is **positive outside** its roots and **negative between** them. The student mistakenly treated it like a downward-opening parabola (negative outside, positive between), which reversed every interval of monotonicity and swapped the local maximum with the local minimum.

### 2. Correct Sign Chart for $f'(x)$

The factored form is $f'(x) = 3(x + 1)(x - 1)$, with zeros at $x = -1$ and $x = 1$:

| Interval / Point | $x + 1$ | $x - 1$ | $f'(x) = 3(x + 1)(x - 1)$ | Behavior of $f(x)$ |
| :--- | :---: | :---: | :---: | :--- |
| $(-\infty, -1)$ | $-$ | $-$ | $+$ | Strictly increasing |
| $x = -1$ | $0$ | $-$ | $0$ | Local maximum |
| $(-1, 1)$ | $+$ | $-$ | $-$ | Strictly decreasing |
| $x = 1$ | $+$ | $0$ | $0$ | Local minimum |
| $(1, \infty)$ | $+$ | $+$ | $+$ | Strictly increasing |

### 3. Correct Intervals of Monotonicity and Character of the Extrema

* **Strictly increasing:** on $(-\infty, -1)$ and on $(1, \infty)$ (i.e., on $(-\infty, -1) \cup (1, \infty)$ as a union of separate intervals of monotonicity).
* **Strictly decreasing:** on $(-1, 1)$.
* **Local maximum at $x = -1$:** Because $f'(x)$ changes sign from positive ($+$) to negative ($-$) as $x$ crosses $-1$. The function value is:

$$
f(-1) = (-1)^3 - 3(-1) = -1 + 3 = 2,
$$

so the local maximum point is $(-1, 2)$.

* **Local minimum at $x = 1$:** Because $f'(x)$ changes sign from negative ($-$) to positive ($+$) as $x$ crosses $1$. The function value is:

$$
f(1) = 1^3 - 3(1) = 1 - 3 = -2,
$$

so the local minimum point is $(1, -2)$.

### 4. Verification Using Test Points in Each Interval

* **Interval $(-\infty, -1)$, test point $x = -2$:**

$$
f'(-2) = 3(-2 - 1)(-2 + 1) = 3(-3)(-1) = 9 > 0.
$$

Since $f'(-2) > 0$, $f$ is strictly increasing on $(-\infty, -1)$.

* **Interval $(-1, 1)$, test point $x = 0$:**

$$
f'(0) = 3(0 - 1)(0 + 1) = 3(-1)(1) = -3 < 0.
$$

Since $f'(0) < 0$, $f$ is strictly decreasing on $(-1, 1)$.

* **Interval $(1, \infty)$, test point $x = 2$:**

$$
f'(2) = 3(2 - 1)(2 + 1) = 3(1)(3) = 9 > 0.
$$

Since $f'(2) > 0$, $f$ is strictly increasing on $(1, \infty)$.

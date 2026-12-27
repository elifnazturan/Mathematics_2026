# Exercise 9. One-Sided Limits and Asymptote

## Question

Analyze the left-hand and right-hand limits of

$$f(x) = \frac{1}{x - 2}$$

as $x \to 2$. Does the two-sided limit exist? Comment on the result using a sketch of the graph and identify the vertical asymptote.

## Solution

### 1. Left-Hand Limit as $x \to 2^-$

When $x$ approaches $2$ from the left ($x < 2$), the denominator $x - 2$ is negative and approaches $0$ ($x - 2 \to 0^-$). Dividing $1$ by arbitrarily small negative numbers yields negatively unbounded values:

$$\lim_{x \to 2^-} \frac{1}{x - 2} = -\infty.$$

### 2. Right-Hand Limit as $x \to 2^+$

When $x$ approaches $2$ from the right ($x > 2$), the denominator $x - 2$ is positive and approaches $0$ ($x - 2 \to 0^+$). Dividing $1$ by arbitrarily small positive numbers yields positively unbounded values:

$$\lim_{x \to 2^+} \frac{1}{x - 2} = +\infty.$$

### 3. Does the Two-Sided Limit Exist?

For the two-sided limit $\lim_{x \to 2} f(x)$ to exist, the left-hand and right-hand limits must agree. Here:

$$\lim_{x \to 2^-} f(x) = -\infty \neq +\infty = \lim_{x \to 2^+} f(x).$$

Therefore, the two-sided limit **does not exist**.

### 4. Vertical Asymptote and Sketch of the Graph

Because the one-sided limits at $x = 2$ are infinite, the vertical line **$x = 2$** is a **vertical asymptote** of the graph of $f(x) = \frac{1}{x - 2}$. The curve approaches this line arbitrarily closely without ever touching or crossing it.

Away from $x = 2$, as $x \to \pm \infty$, we have $f(x) = \frac{1}{x - 2} \to 0$, so the line $y = 0$ (the $x$-axis) is a horizontal asymptote. Both branches of the graph are strictly decreasing:

* For $x < 2$, the branch lies **below** the $x$-axis ($f(x) < 0$), approaching $y = 0$ as $x \to -\infty$ and tending toward $-\infty$ as $x \to 2^-$.
* For $x > 2$, the branch lies **above** the $x$-axis ($f(x) > 0$), tending toward $+\infty$ as $x \to 2^+$ and approaching $y = 0$ as $x \to +\infty$.

```text
               y
               ^       :
               |       : |
               |       : |
               |       : \
               |       :  \
               |       :   \
               |       :    '--..__
  -------------+-------+-----------+------> x
     --..__    |       :   (y = 0)
           \   |       :
            \  |       :
             | |       :
             | |       :
               |     x = 2
               |   (vertical
               |   asymptote)

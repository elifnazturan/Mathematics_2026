# Exercise 15. Difference Between Observation and Proof

## Question

Choose a sequence and a function from this set. For the sequence, compute several values for increasing values of $n$. For the function, prepare a table of values with arguments approaching the limit point from the left and from the right. Sketch the behavior of both objects.

Compare the observation with the analytical result and explain why a finite number of calculations or a sketch does not constitute proof of the existence of a limit.

## Solution

### 1. Chosen Objects and Analytical Limits

* **Chosen sequence (from Exercise 1):**

$$a_n = \frac{4n^2 - 3n + 1}{2n^2 + 5n - 7}, \qquad n \ge 2.$$

*(Note: The domain is explicitly restricted to $n \ge 2$ because for $n = 1$, the denominator equals $2(1)^2 + 5(1) - 7 = 0$, making $a_1$ undefined.)*

Analytically, dividing numerator and denominator by $n^2$ gives:

$$\lim_{n \to \infty} a_n = \lim_{n \to \infty} \frac{4 - \frac{3}{n} + \frac{1}{n^2}}{2 + \frac{5}{n} - \frac{7}{n^2}} = \frac{4}{2} = 2.$$

* **Chosen function (from Exercise 7):**

$$f(x) = \frac{x^2 - 4x + 3}{x - 3}, \qquad x \neq 3,$$

with limit point $x_0 = 3$. For all $x \neq 3$, factoring the numerator gives $f(x) = \frac{(x - 1)(x - 3)}{x - 3} = x - 1$, so analytically:

$$\lim_{x \to 3} f(x) = \lim_{x \to 3} (x - 1) = 3 - 1 = 2.$$

### 2. Numerical Values for the Sequence ($n \ge 2$, $n \to \infty$)

| $n$ | Formula Evaluation | Value of $a_n$ | Distance $\vert{}a_n - 2\vert{}$ |
| :--- | :--- | :--- | :--- |
| $2$ | $\frac{4(4) - 6 + 1}{2(4) + 10 - 7} = \frac{11}{11}$ | $1$ | $1$ |
| $5$ | $\frac{100 - 15 + 1}{50 + 25 - 7} = \frac{86}{68} = \frac{43}{34}$ | $\approx 1.264706$ | $\approx 0.735294$ |
| $10$ | $\frac{400 - 30 + 1}{200 + 50 - 7} = \frac{371}{243}$ | $\approx 1.526749$ | $\approx 0.473251$ |
| $100$ | $\frac{40000 - 300 + 1}{20000 + 500 - 7} = \frac{39701}{20493}$ | $\approx 1.937296$ | $\approx 0.062704$ |
| $1000$ | $\frac{4000000 - 3000 + 1}{2000000 + 5000 - 7} = \frac{3997001}{2004993}$ | $\approx 1.993524$ | $\approx 0.006476$ |

### 3. Table of Values for the Function Approaching $x = 3$

#### From the Left ($x \to 3^-$)

| $x$ | $f(x) = \frac{x^2 - 4x + 3}{x - 3} = x - 1$ | Distance $\vert{}f(x) - 2\vert{}$ |
| :--- | :--- | :--- |
| $2.5$ | $1.5$ | $0.5$ |
| $2.9$ | $1.9$ | $0.1$ |
| $2.99$ | $1.99$ | $0.01$ |
| $2.999$ | $1.999$ | $0.001$ |

#### From the Right ($x \to 3^+$)

| $x$ | $f(x) = \frac{x^2 - 4x + 3}{x - 3} = x - 1$ | Distance $\vert{}f(x) - 2\vert{}$ |
| :--- | :--- | :--- |
| $3.5$ | $2.5$ | $0.5$ |
| $3.1$ | $2.1$ | $0.1$ |
| $3.01$ | $2.01$ | $0.01$ |
| $3.001$ | $2.001$ | $0.001$ |

### 4. Sketches of Behavior

* **Sequence $a_n$ as $n$ increases ($n \ge 2$):**

```text
  y
  ^
2 + - - - - - - - - - - - - - - - - - - - - - - - (horizontal asymptote y = 2)
  |                                   *     *
  |                            *
  |                     *
1 +              *
  +--------+--------+--------+--------+-------> n
           2        5        10       100
  y
  ^
  |              /
  |             /
2 +----------(o)----------  (hole at (3, 2); limit from left & right is 2)
  |           /
  |          /
  +---------+-------------> x
            3

# Problem 9. Oblique Asymptote

## Question

Analyze the asymptotes of

$$
f(x) = \frac{x^2 + 1}{x - 1}.
$$

Perform polynomial division and explain why the remainder vanishes for large $|x|$.

## Solution

### 1. Domain and Vertical Asymptote

The denominator $x - 1$ equals zero when $x = 1$, so the domain of $f$ is:

$$
D_f = \mathbb{R} \setminus \{1\} = (-\infty, 1) \cup (1, +\infty).
$$

Checking the one-sided limits as $x \to 1$ (where the numerator approaches $1^2 + 1 = 2 > 0$):

* **From the left ($x \to 1^-$):** $x - 1 \to 0^-$, so

$$
\lim_{x \to 1^-} \frac{x^2 + 1}{x - 1} = -\infty.
$$

* **From the right ($x \to 1^+$):** $x - 1 \to 0^+$, so

$$
\lim_{x \to 1^+} \frac{x^2 + 1}{x - 1} = +\infty.
$$

Therefore, the line **$x = 1$** is a **vertical asymptote**.

### 2. Polynomial Division

Divide $x^2 + 1$ by $x - 1$:

1. Divide the leading term $x^2$ by $x$ to get $x$. Multiply $x(x - 1) = x^2 - x$ and subtract:

$$
(x^2 + 1) - (x^2 - x) = x + 1.
$$

2. Divide the new leading term $x$ by $x$ to get $1$. Multiply $1(x - 1) = x - 1$ and subtract:

$$
(x + 1) - (x - 1) = 2.
$$

Thus, the quotient is $x + 1$ and the remainder is $2$, which gives the decomposition:

$$
f(x) = \frac{x^2 + 1}{x - 1} = x + 1 + \frac{2}{x - 1}.
$$

### 3. Horizontal and Oblique Asymptotes

Because the degree of the numerator ($2$) is exactly one greater than the degree of the denominator ($1$), the function has **no horizontal asymptote** (as $x \to \pm\infty$, $f(x) \to \pm\infty$), and instead has an **oblique (slant) asymptote**.

From the decomposition $f(x) = (x + 1) + \frac{2}{x - 1}$, examine the difference between the function and the linear part $y = x + 1$:

$$
f(x) - (x + 1) = \frac{2}{x - 1}.
$$

Taking the limit as $x \to \pm\infty$:

$$
\lim_{x \to \pm\infty} \bigl[f(x) - (x + 1)\bigr] = \lim_{x \to \pm\infty} \frac{2}{x - 1} = 0.
$$

Therefore, the line **$y = x + 1$** is an **oblique asymptote** as $x \to +\infty$ and as $x \to -\infty$.

### 4. Why the Remainder Vanishes for Large $|x|$

* **Constant numerator vs. growing denominator:** In the remainder term $\frac{2}{x - 1}$, the numerator $2$ stays fixed while the magnitude of the denominator $|x - 1|$ grows without bound as $|x| \to \infty$.
* **Geometric meaning:** Dividing a fixed constant by an arbitrarily large positive or negative number forces the quotient toward $0$. Consequently, the vertical distance $\left|\frac{2}{x - 1}\right|$ between the graph of $f(x)$ and the line $y = x + 1$ shrinks arbitrarily close to zero for large $|x|$.
* **Side of approach:** For $x > 1$, $\frac{2}{x - 1} > 0$, so the graph approaches $y = x + 1$ from **above** as $x \to +\infty$. For $x < 1$, $\frac{2}{x - 1} < 0$, so the graph approaches $y = x + 1$ from **below** as $x \to -\infty$.
# Problem 9. Oblique Asymptote

## Question

Analyze the asymptotes of

$$
f(x) = \frac{x^2 + 1}{x - 1}.
$$

Perform polynomial division and explain why the remainder vanishes for large $|x|$.

## Solution

### 1. Domain and Vertical Asymptote

The denominator $x - 1$ equals zero when $x = 1$, so the domain of $f$ is:

$$
D_f = \mathbb{R} \setminus \{1\} = (-\infty, 1) \cup (1, +\infty).
$$

Checking the one-sided limits as $x \to 1$ (where the numerator approaches $1^2 + 1 = 2 > 0$):

* **From the left ($x \to 1^-$):** $x - 1 \to 0^-$, so

$$
\lim_{x \to 1^-} \frac{x^2 + 1}{x - 1} = -\infty.
$$

* **From the right ($x \to 1^+$):** $x - 1 \to 0^+$, so

$$
\lim_{x \to 1^+} \frac{x^2 + 1}{x - 1} = +\infty.
$$

Therefore, the line **$x = 1$** is a **vertical asymptote**.

### 2. Polynomial Division

Divide $x^2 + 1$ by $x - 1$:

1. Divide the leading term $x^2$ by $x$ to get $x$. Multiply $x(x - 1) = x^2 - x$ and subtract:

$$
(x^2 + 1) - (x^2 - x) = x + 1.
$$

2. Divide the new leading term $x$ by $x$ to get $1$. Multiply $1(x - 1) = x - 1$ and subtract:

$$
(x + 1) - (x - 1) = 2.
$$

Thus, the quotient is $x + 1$ and the remainder is $2$, which gives the decomposition:

$$
f(x) = \frac{x^2 + 1}{x - 1} = x + 1 + \frac{2}{x - 1}.
$$

### 3. Horizontal and Oblique Asymptotes

Because the degree of the numerator ($2$) is exactly one greater than the degree of the denominator ($1$), the function has **no horizontal asymptote** (as $x \to \pm\infty$, $f(x) \to \pm\infty$), and instead has an **oblique (slant) asymptote**.

From the decomposition $f(x) = (x + 1) + \frac{2}{x - 1}$, examine the difference between the function and the linear part $y = x + 1$:

$$
f(x) - (x + 1) = \frac{2}{x - 1}.
$$

Taking the limit as $x \to \pm\infty$:

$$
\lim_{x \to \pm\infty} \bigl[f(x) - (x + 1)\bigr] = \lim_{x \to \pm\infty} \frac{2}{x - 1} = 0.
$$

Therefore, the line **$y = x + 1$** is an **oblique asymptote** as $x \to +\infty$ and as $x \to -\infty$.

### 4. Why the Remainder Vanishes for Large $|x|$

* **Constant numerator vs. growing denominator:** In the remainder term $\frac{2}{x - 1}$, the numerator $2$ stays fixed while the magnitude of the denominator $|x - 1|$ grows without bound as $|x| \to \infty$.
* **Geometric meaning:** Dividing a fixed constant by an arbitrarily large positive or negative number forces the quotient toward $0$. Consequently, the vertical distance $\left|\frac{2}{x - 1}\right|$ between the graph of $f(x)$ and the line $y = x + 1$ shrinks arbitrarily close to zero for large $|x|$.
* **Side of approach:** For $x > 1$, $\frac{2}{x - 1} > 0$, so the graph approaches $y = x + 1$ from **above** as $x \to +\infty$. For $x < 1$, $\frac{2}{x - 1} < 0$, so the graph approaches $y = x + 1$ from **below** as $x \to -\infty$.

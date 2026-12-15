# Exercise 14. A $\frac{0}{0}$ Limit with Trigonometry

## Question

Compute

$$
\lim_{x \to 0} \frac{1 - \cos x}{x^2}.
$$

Justify the result using a trigonometric identity and a fundamental limit, without using L'Hôpital's rule.

## Solution

### 1. Indeterminate Form and Trigonometric Identity

Direct substitution of $x = 0$ gives

$$
\frac{1 - \cos 0}{0^2} = \frac{1 - 1}{0} = \frac{0}{0},
$$

which is an indeterminate form of type $\frac{0}{0}$.

To rewrite $1 - \cos x$, multiply the numerator and the denominator by the conjugate expression $1 + \cos x$:

$$
\frac{1 - \cos x}{x^2} = \frac{(1 - \cos x)(1 + \cos x)}{x^2(1 + \cos x)} = \frac{1 - \cos^2 x}{x^2(1 + \cos x)}
$$

Using the Pythagorean identity $\sin^2 x + \cos^2 x = 1$, we have $1 - \cos^2 x = \sin^2 x$, so:

$$
\frac{1 - \cos x}{x^2} = \frac{\sin^2 x}{x^2(1 + \cos x)} = \left(\frac{\sin x}{x}\right)^2 \cdot \frac{1}{1 + \cos x}
$$

### 2. Applying the Fundamental Limit and Evaluating

Taking the limit as $x \to 0$ (where $x \neq 0$, so $1 + \cos x \neq 0$):

$$
\lim_{x \to 0} \frac{1 - \cos x}{x^2} = \lim_{x \to 0} \left[\left(\frac{\sin x}{x}\right)^2 \cdot \frac{1}{1 + \cos x}\right]
$$

Using the fundamental trigonometric limit

$$
\lim_{x \to 0} \frac{\sin x}{x} = 1
$$

and the continuity of $\cos x$ at $x = 0$ ($\cos 0 = 1$), we obtain:

$$
\lim_{x \to 0} \left(\frac{\sin x}{x}\right)^2 = \left(\lim_{x \to 0} \frac{\sin x}{x}\right)^2 = 1^2 = 1
$$

and

$$
\lim_{x \to 0} \frac{1}{1 + \cos x} = \frac{1}{1 + \cos 0} = \frac{1}{1 + 1} = \frac{1}{2}.
$$

Multiplying these two limits together gives:

$$
\lim_{x \to 0} \frac{1 - \cos x}{x^2} = 1 \cdot \frac{1}{2} = \frac{1}{2}.
$$

*(Equivalently, using the half-angle identity $1 - \cos x = 2\sin^2\!\left(\frac{x}{2}\right)$ gives $\frac{1 - \cos x}{x^2} = \frac{1}{2}\left(\frac{\sin(x/2)}{x/2}\right)^2 \xrightarrow{x \to 0} \frac{1}{2} \cdot 1^2 = \frac{1}{2}$.)*

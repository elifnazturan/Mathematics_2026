# Problem 13. A Multi-Layer Composition

## Question

For

$$
f(x) = e^{\sin(x^2)},
$$

compute the derivative. First write the layers

$$
x \longrightarrow x^2 \longrightarrow \sin(x^2) \longrightarrow e^{\sin(x^2)}
$$

and explain why differentiation moves through them in the reverse order.

## Solution

### 1. Layers of Composition and Why Differentiation Reverses the Order

The evaluation chain from input $x$ to output $f(x)$ consists of three nested steps:

$$
x \xrightarrow{\;u = x^2\;} u \xrightarrow{\;v = \sin(u)\;} v \xrightarrow{\;f = e^v\;} f(x) = e^{\sin(x^2)}.
$$

* **Outer-to-inner chain rule:** The chain rule states that if $f(x) = h(g(u(x)))$, then
  $$
  \frac{df}{dx} = \frac{dh}{dv} \cdot \frac{dv}{du} \cdot \frac{du}{dx}.
  $$
* **Why the order is reversed:** When evaluating $f(x)$ for a given $x$, the innermost operation $x^2$ acts first, then $\sin$, and finally the outermost exponential $e^{(\cdot)}$. When differentiating, however, the outermost function wraps everything inside it, so the very first derivative rule we apply is to the outermost layer ($e^v$), followed by the derivative of the next layer in ($\sin u$), and ending with the innermost layer ($u = x^2$). Each inner layer is multiplied as a rate-of-change factor showing how fast that inner quantity changes with respect to the previous step.

### 2. Computing the Derivative Step by Step

Differentiating from the outermost layer to the innermost layer:

1. **Outermost layer ($e^v$ with $v = \sin(x^2)$):** The derivative of $e^v$ with respect to $v$ is $e^v = e^{\sin(x^2)}$.
2. **Middle layer ($\sin(u)$ with $u = x^2$):** The derivative of $\sin(u)$ with respect to $u$ is $\cos(u) = \cos(x^2)$.
3. **Innermost layer ($u = x^2$):** The derivative of $x^2$ with respect to $x$ is $2x$.

Multiplying these factors together according to the chain rule gives:

$$
f'(x) = e^{\sin(x^2)} \cdot \cos(x^2) \cdot 2x = 2x\cos(x^2)e^{\sin(x^2)}.
$$

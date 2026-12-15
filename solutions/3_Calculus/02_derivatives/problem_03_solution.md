# Problem 3. Product Rule — Why It Is Needed?

## Question

For

$$
f(x) = (x^2 + 1)e^x,
$$

compute the derivative. Then compare the correct result with the misconception

$$
f'(x) \stackrel{?}{=} (2x)e^x
$$

and explain which term is missing.

## Solution

### 1. Computing the Derivative Using the Product Rule

Let $u(x) = x^2 + 1$ and $v(x) = e^x$. Their derivatives are:

$$
u'(x) = 2x \qquad \text{and} \qquad v'(x) = e^x.
$$

Applying the product rule $(uv)' = u'v + uv'$ gives:

$$
f'(x) = \frac{d}{dx}(x^2 + 1) \cdot e^x + (x^2 + 1) \cdot \frac{d}{dx}(e^x)
$$

$$
f'(x) = (2x)e^x + (x^2 + 1)e^x = (x^2 + 2x + 1)e^x = (x + 1)^2 e^x.
$$

### 2. Comparison with the Misconception and the Missing Term

* **What the misconception does:** The expression $(2x)e^x$ differentiates the first factor $(x^2 + 1)$ to get $2x$, differentiates the second factor $e^x$ to get $e^x$, and multiplies those two derivatives together—treating the derivative of a product as if it were the product of the derivatives.
* **Which term is missing:** Comparing the true derivative with the mistaken expression,

$$
f'(x) - (2x)e^x = \bigl[(2x)e^x + (x^2 + 1)e^x\bigr] - (2x)e^x = (x^2 + 1)e^x,
$$

shows that the **missing term is $(x^2 + 1)e^x$** (which comes from keeping the first factor $u(x) = x^2 + 1$ unchanged and multiplying it by the derivative of the second factor, $v'(x) = e^x$).
* **Why that term matters:** Even at a single point such as $x = 1$, the mistaken formula gives $(2)e^1 \approx 2e$, whereas the true derivative is $(2)e^1 + (2)e^1 = 4e$—half of the actual slope.

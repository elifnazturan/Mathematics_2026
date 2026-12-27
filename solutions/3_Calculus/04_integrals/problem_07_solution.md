# Problem 7. Integration by Parts as Reversing the Product Rule

## Question

Compute

$$
\int x e^x \, dx.
$$

First write down the product rule for differentiation and explain the meaning of the integration by parts formula on this basis. Verify the result by differentiation.

## Solution

### 1. Product Rule and the Origin of Integration by Parts

For two differentiable functions $u(x)$ and $v(x)$, the product rule for differentiation states:

$$
\frac{d}{dx}\bigl[u(x)v(x)\bigr] = u'(x)v(x) + u(x)v'(x).
$$

Rearranging this equation to isolate $u(x)v'(x)$ gives:

$$
u(x)v'(x) = \frac{d}{dx}\bigl[u(x)v(x)\bigr] - u'(x)v(x).
$$

Integrating both sides with respect to $x$ yields the **integration by parts formula**:

$$
\int u(x)v'(x) \, dx = u(x)v(x) - \int u'(x)v(x) \, dx,
$$

or, written in differential notation ($du = u'(x)\,dx$ and $dv = v'(x)\,dx$):

$$
\int u \, dv = uv - \int v \, du.
$$

**Meaning:** Integration by parts allows us to trade a difficult integral ($\int u \, dv$) for a potentially simpler one ($\int v \, du$) by differentiating one factor ($u$) and integrating the other ($dv$).

### 2. Choosing $u$ and $dv$ for $\int x e^x \, dx$

We choose:

* $u = x \implies du = 1 \, dx = dx$
* $dv = e^x \, dx \implies v = \int e^x \, dx = e^x$

*(Differentiating $x$ reduces it to the constant $1$, making the new integral $\int v \, du$ much simpler to evaluate.)*

### 3. Computing the Integral

Applying the integration by parts formula $\int u \, dv = uv - \int v \, du$:

$$
\int x e^x \, dx = x e^x - \int e^x \, dx.
$$

Evaluating the remaining basic integral $\int e^x \, dx = e^x$:

$$
\int x e^x \, dx = x e^x - e^x + C = e^x(x - 1) + C,
$$

where $C \in \mathbb{R}$ is the constant of integration.

### 4. Verification by Differentiation

Differentiating the result using the product rule on $x e^x$:

$$
\frac{d}{dx}\left(x e^x - e^x + C\right) = \left(1 \cdot e^x + x \cdot e^x\right) - e^x + 0 = e^x + x e^x - e^x = x e^x.
$$

Since this matches the original integrand exactly, the result is verified.

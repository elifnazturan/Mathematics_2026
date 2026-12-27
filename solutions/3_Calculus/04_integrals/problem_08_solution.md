# Problem 8. Choosing Factors in Integration by Parts

## Question

Compute

$$
\int x \cos x \, dx.
$$

Before computing, justify why differentiating $x$ and integrating $\cos x$ is the appropriate choice (not the reverse).

## Solution

### 1. Why $u = x$ and $dv = \cos x \, dx$ Is the Right Choice

In integration by parts,

$$
\int u \, dv = uv - \int v \, du,
$$

we want the remaining integral $\int v \, du$ to be simpler than the original integral.

* Choosing **$u = x$** gives $du = dx$, which **lowers the degree** of the algebraic factor from $1$ to $0$ (eliminating $x$ from the remaining integral).
* Choosing **$dv = \cos x \, dx$** gives $v = \sin x$, which stays in the same family of elementary trigonometric functions without increasing complexity.
* **Why the reverse choice is worse:** If we set $u = \cos x$ and $dv = x \, dx$, we would get $du = -\sin x \, dx$ and $v = \frac{x^2}{2}$, leading to $\int \frac{x^2}{2} \sin x \, dx$. That increases the degree of the polynomial factor from $x$ to $x^2$ and makes the integral harder rather than simpler.

### 2. Computing the Integral by Parts

Set:

$$
u = x \implies du = dx,
$$

$$
dv = \cos x \, dx \implies v = \sin x.
$$

Applying the integration by parts formula:

$$
\int x \cos x \, dx = x \sin x - \int \sin x \, dx.
$$

Since $\int \sin x \, dx = -\cos x$, we obtain:

$$
\int x \cos x \, dx = x \sin x - (-\cos x) + C = x \sin x + \cos x + C,
$$

where $C \in \mathbb{R}$ is the constant of integration.

### 3. Verification by Differentiation

Differentiating the result with respect to $x$ using the product rule:

$$
\frac{d}{dx}\bigl(x \sin x + \cos x + C\bigr) = (1 \cdot \sin x + x \cos x) - \sin x + 0 = x \cos x.
$$

This matches the original integrand exactly.

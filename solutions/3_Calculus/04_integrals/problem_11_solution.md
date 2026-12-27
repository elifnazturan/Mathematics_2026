# Problem 11. Choose the Method First

## Question

For each integral, first state which method you choose and how you recognize it, then compute it:

1. $\int \sin(3x) \, dx$,
2. $\int x \ln x \, dx$,
3. $\int \frac{x}{\sqrt{x^2 + 1}} \, dx$.

## Solution

### 1. $\int \sin(3x) \, dx$

* **Chosen method and recognition:** Linear $u$-substitution (reversing the chain rule for a linear inner function). We recognize it because $\sin$ is composed with a linear argument $3x$, whose derivative is the constant $3$.
* **Computation:** Let $u = 3x$, so $du = 3 \, dx$ and $dx = \frac{1}{3} \, du$:

$$
\int \sin(3x) \, dx = \frac{1}{3} \int \sin(u) \, du = -\frac{1}{3} \cos(u) + C = -\frac{1}{3} \cos(3x) + C.
$$

### 2. $\int x \ln x \, dx$

* **Chosen method and recognition:** Integration by parts. We recognize it as a product of an algebraic factor ($x$) and a logarithmic factor ($\ln x$) where no factor is the derivative of the other, and $\ln x$ simplifies when differentiated.
* **Computation:** Choose $u = \ln x$ and $dv = x \, dx$, so $du = \frac{1}{x} \, dx$ and $v = \frac{x^2}{2}$:

$$
\int x \ln x \, dx = uv - \int v \, du = \frac{x^2}{2} \ln x - \int \frac{x^2}{2} \cdot \frac{1}{x} \, dx = \frac{x^2}{2} \ln x - \frac{1}{2} \int x \, dx
$$

$$
= \frac{x^2}{2} \ln x - \frac{x^2}{4} + C.
$$

### 3. $\int \frac{x}{\sqrt{x^2 + 1}} \, dx$

* **Chosen method and recognition:** Substitution ($u$-substitution). We recognize it because the numerator $x$ is (up to the constant factor $2$) the derivative of the expression $x^2 + 1$ inside the square root.
* **Computation:** Let $u = x^2 + 1$, so $du = 2x \, dx$ and $x \, dx = \frac{1}{2} \, du$:

$$
\int \frac{x}{\sqrt{x^2 + 1}} \, dx = \frac{1}{2} \int u^{-1/2} \, du = \frac{1}{2} \cdot \frac{u^{1/2}}{1/2} + C = \sqrt{u} + C = \sqrt{x^2 + 1} + C.
$$

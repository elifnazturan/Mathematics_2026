# Problem 6. When Does a Logarithm Appear from an Integral?

## Question

Compute

$$
\int \frac{2x}{x^2 + 5} \, dx.
$$

Identify the denominator as a suitable candidate for substitution, compare the numerator with its derivative, and explain the origin of the logarithm in the result.

## Solution

### 1. Identifying the Substitution Candidate and Comparing with the Numerator

Consider the denominator as our candidate for substitution:

$$
u = x^2 + 5.
$$

Differentiating $u$ with respect to $x$ gives:

$$
\frac{du}{dx} = 2x \implies du = 2x \, dx.
$$

Comparing this with the numerator of the integrand, we see that the numerator ($2x$) is **exactly the derivative of the denominator** ($x^2 + 5$). Thus, the integral has the recognizable form:

$$
\int \frac{f'(x)}{f(x)} \, dx.
$$

### 2. Computing the Integral by Substitution

Substituting $u = x^2 + 5$ and $du = 2x \, dx$ into the integral gives:

$$
\int \frac{2x}{x^2 + 5} \, dx = \int \frac{1}{u} \, du = \ln |u| + C.
$$

Substituting back $u = x^2 + 5$:

$$
\int \frac{2x}{x^2 + 5} \, dx = \ln |x^2 + 5| + C.
$$

Since $x^2 \ge 0$ for all real numbers $x$, we always have $x^2 + 5 \ge 5 > 0$. Therefore, the absolute value bars are not necessary, and the final result simplifies to:

$$
\int \frac{2x}{x^2 + 5} \, dx = \ln(x^2 + 5) + C.
$$

### 3. Explaining the Origin of the Logarithm

The logarithm appears because the power rule for integration,

$$
\int u^n \, du = \frac{u^{n+1}}{n+1} + C,
$$

fails when $n = -1$ (since dividing by $n + 1 = 0$ is undefined). Instead, we recall the fundamental derivative rule for the natural logarithm:

$$
\frac{d}{du} (\ln |u|) = \frac{1}{u}.
$$

Consequently, whenever an integral can be reduced to the form $\int \frac{1}{u} \, du$ (equivalently, $\int \frac{f'(x)}{f(x)} \, dx$), the natural logarithm $\ln |u|$ naturally arises as the antiderivative.

### 4. Verification by Differentiation

Using the chain rule to differentiate the result:

$$
\frac{d}{dx} \bigl(\ln(x^2 + 5) + C\bigr) = \frac{1}{x^2 + 5} \cdot \frac{d}{dx}(x^2 + 5) + 0 = \frac{2x}{x^2 + 5}.
$$

Since this matches the original integrand, the solution is verified.

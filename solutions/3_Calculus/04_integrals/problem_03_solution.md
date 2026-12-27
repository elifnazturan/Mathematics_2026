# Problem 3. Recognizing Basic Antiderivatives

## Question

Compute

$$
\int \left(2e^x + 3\cos x - 4\sin x\right) \, dx.
$$

Match each term with a known derivative and verify the entire result with a single differentiation.

## Solution

### 1. Matching Each Term with a Known Derivative

Using the linearity of the indefinite integral, we split the integral into separate terms and match each with its corresponding basic derivative rule:

$$
\int \left(2e^x + 3\cos x - 4\sin x\right) \, dx = 2\int e^x \, dx + 3\int \cos x \, dx - 4\int \sin x \, dx.
$$

* **First term ($2e^x$):** We know that $\frac{d}{dx}(e^x) = e^x$. Therefore, an antiderivative of $e^x$ is $e^x$, so for $2e^x$ it is **$2e^x$**.
* **Second term ($3\cos x$):** We know that $\frac{d}{dx}(\sin x) = \cos x$. Therefore, an antiderivative of $\cos x$ is $\sin x$, so for $3\cos x$ it is **$3\sin x$**.
* **Third term ($-4\sin x$):** We know that $\frac{d}{dx}(\cos x) = -\sin x$, which means $\frac{d}{dx}(-\cos x) = \sin x$. Therefore, an antiderivative of $-4\sin x$ is **$4\cos x$** (since $\frac{d}{dx}(4\cos x) = -4\sin x$).

### 2. Computing the Indefinite Integral

Combining all three antiderivatives and adding the constant of integration $C \in \mathbb{R}$ gives:

$$
\int \left(2e^x + 3\cos x - 4\sin x\right) \, dx = 2e^x + 3\sin x + 4\cos x + C.
$$

### 3. Verification by a Single Differentiation

To verify the result, differentiate the entire expression with respect to $x$:

$$
\frac{d}{dx}\left(2e^x + 3\sin x + 4\cos x + C\right) = 2\frac{d}{dx}(e^x) + 3\frac{d}{dx}(\sin x) + 4\frac{d}{dx}(\cos x) + \frac{d}{dx}(C)
$$

$$
= 2e^x + 3\cos x + 4(-\sin x) + 0 = 2e^x + 3\cos x - 4\sin x.
$$

Since this matches the original integrand exactly, the result is verified.

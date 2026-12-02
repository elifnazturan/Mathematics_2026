# Exercise 5. Angle Between Vectors

## Question

Given $u = (1, 1, 0)$ and $v = (1, 0, 1)$:

1. Use the sign of $u \cdot v$ to predict the type of angle between them.
2. Compute the angle.
3. Compare the result with your prediction.

## Solution

### 1. Predicting the Type of Angle Using the Sign of $u \cdot v$

For $u = (1, 1, 0)$ and $v = (1, 0, 1)$, the dot product is

$$
u \cdot v = 1 \cdot 1 + 1 \cdot 0 + 0 \cdot 1 = 1 + 0 + 0 = 1
$$

Since $u \cdot v = 1 > 0$ and both vectors are nonzero, $\cos\theta > 0$ for $\theta \in [0^\circ, 180^\circ]$, which predicts that the angle $\theta$ between $u$ and $v$ is **acute** ($0^\circ \le \theta < 90^\circ$).

### 2. Computing the Angle

First, compute the Euclidean norms of $u$ and $v$:

$$
|u| = \sqrt{1^2 + 1^2 + 0^2} = \sqrt{1 + 1 + 0} = \sqrt{2}
$$

$$
|v| = \sqrt{1^2 + 0^2 + 1^2} = \sqrt{1 + 0 + 1} = \sqrt{2}
$$

Using the cosine formula for the angle $\theta \in [0^\circ, 180^\circ]$ between $u$ and $v$:

$$
\cos\theta = \frac{u \cdot v}{|u|\,|v|} = \frac{1}{\sqrt{2} \cdot \sqrt{2}} = \frac{1}{2}
$$

Taking the inverse cosine on $[0^\circ, 180^\circ]$ gives

$$
\theta = \arccos\left(\frac{1}{2}\right) = 60^\circ = \frac{\pi}{3}\text{ rad}
$$

### 3. Comparing the Result with the Prediction

The computed angle $\theta = 60^\circ$ ($\frac{\pi}{3}$ radians) satisfies $0^\circ < 60^\circ < 90^\circ$, so it is indeed an **acute angle**, confirming the qualitative prediction obtained from the positive sign of $u \cdot v$.

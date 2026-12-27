# Problem 7. A Trigonometric Function

## Question

On the interval $[0, 2\pi]$, find the intervals of monotonicity and the extrema of

$$
f(x) = \sin x + \cos x.
$$

Include the endpoints of the interval and compare the values of the function at the critical points and at the endpoints.

## Solution

### 1. First Derivative and Critical Points

The function $f(x) = \sin x + \cos x$ is continuous and differentiable on $[0, 2\pi]$. Differentiating term by term gives:

$$
f'(x) = \cos x - \sin x.
$$

Set $f'(x) = 0$ to find the critical points in $(0, 2\pi)$:

$$
\cos x - \sin x = 0 \implies \sin x = \cos x.
$$

Since $\cos x = 0$ does not satisfy $\sin x = \cos x$, divide both sides by $\cos x$:

$$
\tan x = 1.
$$

On the interval $[0, 2\pi]$, the solutions to $\tan x = 1$ are:

$$
x = \frac{\pi}{4} \qquad \text{and} \qquad x = \frac{5\pi}{4}.
$$

### 2. Intervals of Monotonicity

The critical points $x = \frac{\pi}{4}$ and $x = \frac{5\pi}{4}$ divide $[0, 2\pi]$ into three subintervals. We test the sign of $f'(x) = \cos x - \sin x$ on each:

* **On $\left[0, \frac{\pi}{4}\right)$:** Choose $x = 0$:
  $f'(0) = \cos(0) - \sin(0) = 1 - 0 = 1 > 0$.
  Thus, $f$ is **strictly increasing** on $\left[0, \frac{\pi}{4}\right]$.

* **On $\left(\frac{\pi}{4}, \frac{5\pi}{4}\right)$:** Choose $x = \pi$:
  $f'(\pi) = \cos(\pi) - \sin(\pi) = -1 - 0 = -1 < 0$.
  Thus, $f$ is **strictly decreasing** on $\left[\frac{\pi}{4}, \frac{5\pi}{4}\right]$.

* **On $\left(\frac{5\pi}{4}, 2\pi\right]$:** Choose $x = \frac{3\pi}{2}$:
  $f'\left(\frac{3\pi}{2}\right) = \cos\left(\frac{3\pi}{2}\right) - \sin\left(\frac{3\pi}{2}\right) = 0 - (-1) = 1 > 0$.
  Thus, $f$ is **strictly increasing** on $\left[\frac{5\pi}{4}, 2\pi\right]$.

### 3. Function Values at Critical Points and Endpoints

Evaluate $f(x) = \sin x + \cos x$ at both endpoints ($0$ and $2\pi$) and both critical points ($\frac{\pi}{4}$ and $\frac{5\pi}{4}$):

* **Left endpoint ($x = 0$):**
  $$f(0) = \sin(0) + \cos(0) = 0 + 1 = 1.$$
* **First critical point ($x = \frac{\pi}{4}$):**
  $$f\left(\frac{\pi}{4}\right) = \sin\left(\frac{\pi}{4}\right) + \cos\left(\frac{\pi}{4}\right) = \frac{\sqrt{2}}{2} + \frac{\sqrt{2}}{2} = \sqrt{2} \approx 1.4142.$$
* **Second critical point ($x = \frac{5\pi}{4}$):**
  $$f\left(\frac{5\pi}{4}\right) = \sin\left(\frac{5\pi}{4}\right) + \cos\left(\frac{5\pi}{4}\right) = -\frac{\sqrt{2}}{2} + \left(-\frac{\sqrt{2}}{2}\right) = -\sqrt{2} \approx -1.4142.$$
* **Right endpoint ($x = 2\pi$):**
  $$f(2\pi) = \sin(2\pi) + \cos(2\pi) = 0 + 1 = 1.$$

### 4. Comparison Table and Classification of Extrema

| Point $x$ | Type of Point | Value $f(x)$ | Approximate Value | Classification on $[0, 2\pi]$ |
| :--- | :--- | :--- | :--- | :--- |
| $0$ | Left endpoint | $1$ | $1.0000$ | Local minimum (endpoint) |
| $\frac{\pi}{4}$ | Critical point | $\sqrt{2}$ | $1.4142$ | **Global (and local) maximum** |
| $\frac{5\pi}{4}$ | Critical point | $-\sqrt{2}$ | $-1.4142$ | **Global (and local) minimum** |
| $2\pi$ | Right endpoint | $1$ | $1.0000$ | Local maximum (endpoint) |

Comparing all four values gives $-\sqrt{2} < 1 < \sqrt{2}$. Therefore:

* **Global maximum:** $f\left(\frac{\pi}{4}\right) = \sqrt{2}$ at $x = \frac{\pi}{4}$ (also a local maximum).
* **Global minimum:** $f\left(\frac{5\pi}{4}\right) = -\sqrt{2}$ at $x = \frac{5\pi}{4}$ (also a local minimum).
* **Endpoint extrema:** The endpoints yield $f(0) = f(2\pi) = 1$, which lie strictly between the global minimum $-\sqrt{2}$ and global maximum $\sqrt{2}$. Because $f$ increases immediately to the right of $x = 0$, $(0, 1)$ is a local minimum on the closed interval; because $f$ increases up to $x = 2\pi$, $(2\pi, 1)$ is a local maximum on the closed interval.

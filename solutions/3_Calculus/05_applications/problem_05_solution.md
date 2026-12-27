# Problem 5. Speed to Distance

## Question

During the first five seconds, the velocity of a car is described by the function

$$
v(t) = 4t + 2 \quad [\text{m/s}].
$$

Compute the distance traveled and explain how the integral of velocity gives the change in position. Then explain what must be changed in the reasoning if the velocity also takes negative values.

## Solution

### 1. Distance Traveled

Since $v(t) = 4t + 2 \ge 2 > 0$ on $[0, 5]$, the car moves strictly in the positive direction throughout the entire interval. Therefore, the distance traveled equals the definite integral of velocity:

$$
d = \int_{0}^{5} (4t + 2) \, dt = \left[ 2t^2 + 2t \right]_{0}^{5} = \bigl(2(5)^2 + 2(5)\bigr) - 0 = 50 + 10 = 60\text{ m}.
$$

### 2. How the Integral of Velocity Gives the Change in Position

By definition, velocity is the derivative of position with respect to time: $v(t) = s'(t)$. Applying the Fundamental Theorem of Calculus gives:

$$
\int_{0}^{5} v(t) \, dt = s(5) - s(0) = \Delta s.
$$

Geometrically, partitioning $[0, 5]$ into thin subintervals of length $\Delta t$ approximates the change in position on each slice by $v(t_i)\,\Delta t$; summing these contributions and taking the limit $\Delta t \to 0$ yields the net change in position.

### 3. Adjustment When Velocity Takes Negative Values

If $v(t)$ changes sign on $[a, b]$, then $\int_{a}^{b} v(t) \, dt$ gives **net displacement** (signed change in position), because intervals with $v(t) < 0$ contribute negatively and cancel part of the forward motion. To compute the **total distance traveled**, you must:

1. Find the zeros of $v(t)$ inside $(a, b)$ and split the integral at those points.
2. Integrate $|v(t)|$ on each subinterval (equivalently, take the absolute value of each subinterval's displacement before summing):

$$
d = \int_{a}^{b} |v(t)| \, dt = \sum_{k} \left| \int_{t_{k-1}}^{t_k} v(t) \, dt \right|.
$$

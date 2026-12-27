# Problem 1. Motion — From Position to Velocity

## Question

The position of a point is given by

$$
s(t) = t^3 - 6t^2 + 9t + 2, \qquad t \ge 0.
$$

1. Determine the velocity and the acceleration.
2. Find the times when the point is at rest.
3. Determine the intervals on which the point moves in the positive direction and on which intervals it moves in the negative direction along the axis.

## Solution

### 1. Velocity and Acceleration

Velocity is the first derivative of position with respect to time:

$$
v(t) = s'(t) = 3t^2 - 12t + 9 = 3(t^2 - 4t + 3) = 3(t - 1)(t - 3).
$$

Acceleration is the second derivative of position (the derivative of velocity) with respect to time:

$$
a(t) = v'(t) = s''(t) = 6t - 12 = 6(t - 2).
$$

### 2. Times When the Point Is at Rest

The point is at rest when $v(t) = 0$ (for $t \ge 0$):

$$
3(t - 1)(t - 3) = 0 \implies t = 1 \qquad \text{or} \qquad t = 3.
$$

Positions at these instants:

* $s(1) = 1^3 - 6(1)^2 + 9(1) + 2 = 6$
* $s(3) = 3^3 - 6(3)^2 + 9(3) + 2 = 27 - 54 + 27 + 2 = 2$

### 3. Intervals of Motion in the Positive and Negative Directions

Analyzing the sign of $v(t) = 3(t - 1)(t - 3)$ on $[0, +\infty)$:

* **Positive direction ($v(t) > 0$):** on $[0, 1)$ and on $(3, +\infty)$ (i.e., $[0, 1) \cup (3, +\infty)$).
* **Negative direction ($v(t) < 0$):** on $(1, 3)$.

| Time Interval | Sign of $v(t)$ | Direction of Motion |
| :--- | :---: | :--- |
| $[0, 1)$ | $+$ | Positive direction |
| $t = 1$ | $0$ | At rest (turning point at $s = 6$) |
| $(1, 3)$ | $-$ | Negative direction |
| $t = 3$ | $0$ | At rest (turning point at $s = 2$) |
| $(3, +\infty)$ | $+$ | Positive direction |

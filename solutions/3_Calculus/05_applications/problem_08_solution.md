# Problem 8. Number of Requests Handled by a Server

## Question

The rate at which requests arrive at a server during the first 5 minutes is described by the function

$$
r(t) = 100 + 20t \quad [\text{requests/min}], \qquad 0 \le t \le 5.
$$

1. Compute the total number of requests that arrived during this time.
2. Compute the average rate of incoming requests over this interval.
3. Compare the average rate with the values $r(0)$ and $r(5)$.

## Solution

### 1. Total Number of Requests

The total number of requests arriving on $[0, 5]$ is the definite integral of the arrival rate $r(t)$:

$$
R = \int_{0}^{5} (100 + 20t) \, dt = \left[ 100t + 10t^2 \right]_{0}^{5} = \bigl(100(5) + 10(5)^2\bigr) - 0 = 500 + 250 = 750\text{ requests}.
$$

### 2. Average Rate of Incoming Requests

Using the mean value formula for a definite integral on $[0, 5]$:

$$
\bar{r} = \frac{1}{5 - 0} \int_{0}^{5} (100 + 20t) \, dt = \frac{750}{5} = 150\text{ requests/min}.
$$

### 3. Comparison with $r(0)$ and $r(5)$

Evaluating the endpoint rates:

* $r(0) = 100 + 20(0) = 100\text{ requests/min}$
* $r(5) = 100 + 20(5) = 200\text{ requests/min}$

We have:

$$
r(0) = 100 < \bar{r} = 150 < r(5) = 200.
$$

Because $r(t)$ is linear and strictly increasing on $[0, 5]$, the average rate $\bar{r} = 150\text{ requests/min}$ lies strictly between the initial and final rates—in fact, exactly at their midpoint $\frac{r(0) + r(5)}{2} = 150\text{ requests/min}$.

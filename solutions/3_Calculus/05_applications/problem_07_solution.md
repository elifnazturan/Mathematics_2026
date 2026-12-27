# Problem 7. Exponential Growth

## Question

Assume the model is

$$
N(t) = N_0 e^{kt}, \qquad k > 0.
$$

1. Verify by differentiating that the model satisfies $N'(t) = k N(t)$.
2. Find the doubling time of the population.
3. Explain why the doubling time does not depend on $N_0$.

## Solution

### 1. Verification by Differentiation

Differentiating $N(t) = N_0 e^{kt}$ with respect to $t$ using the chain rule (where $N_0$ and $k$ are constants):

$$
N'(t) = N_0 \cdot \frac{d}{dt}\left(e^{kt}\right) = N_0 e^{kt} \cdot k = k\left(N_0 e^{kt}\right) = k N(t).
$$

Thus, the model satisfies $N'(t) = k N(t)$.

### 2. Doubling Time

Let $T_d$ be the doubling time, i.e., the time required for $N(t)$ to reach $2N_0$ (assuming $N_0 \neq 0$):

$$
N(T_d) = 2N_0 \implies N_0 e^{k T_d} = 2N_0.
$$

Dividing both sides by $N_0$:

$$
e^{k T_d} = 2.
$$

Taking the natural logarithm of both sides:

$$
k T_d = \ln 2 \implies T_d = \frac{\ln 2}{k}.
$$

### 3. Why Doubling Time Does Not Depend on $N_0$

In the equation $N_0 e^{k T_d} = 2N_0$, the initial population $N_0$ appears multiplicatively on both sides and cancels out completely. Geometrically and conceptually, exponential growth is **scale-invariant** with respect to proportional changes: every population size—whether $N_0$ or $2N_0$—grows by the same relative factor $e^{k\Delta t}$ over a given time interval $\Delta t$, so the time needed to double depends solely on the growth rate $k$.

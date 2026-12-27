# Problem 10. A Cable Through Water and Land

## Question

Point $A$ lies on one bank of a river of width $100\text{ m}$, and point $B$ lies on the other bank, $500\text{ m}$ along the bank from the point directly opposite $A$.

The cost per meter of cable underwater is twice the cost per meter of cable on land.

Build a cost function depending on the point where the cable comes out of the water, determine the domain, and find the solution that minimizes the cost.

## Solution

### 1. Geometry and Cost Function

Let $A'$ be the point on the opposite bank directly across from $A$, and let $P$ be the point on that bank where the cable exits the water, at distance $x$ from $A'$ toward $B$:

* Underwater distance: $AP = \sqrt{100^2 + x^2} = \sqrt{10000 + x^2}\text{ m}$.
* Land distance: $PB = (500 - x)\text{ m}$.

Let $c > 0$ be the cost per meter of cable on land; then the cost per meter underwater is $2c$. The total cost function is:

$$
C(x) = 2c\sqrt{10000 + x^2} + c(500 - x).
$$

### 2. Domain

Since $P$ must lie between $A'$ and $B$ along the $500\text{ m}$ bank segment:

$$
x \in [0, 500].
$$

### 3. Minimizing the Cost

Differentiate $C(x)$ with respect to $x$:

$$
C'(x) = \frac{2cx}{\sqrt{10000 + x^2}} - c = c\left(\frac{2x}{\sqrt{10000 + x^2}} - 1\right).
$$

Set $C'(x) = 0$ (noting $x > 0$ is required for the equation to hold):

$$
\frac{2x}{\sqrt{10000 + x^2}} = 1 \implies 2x = \sqrt{10000 + x^2}.
$$

Squaring both sides:

$$
4x^2 = 10000 + x^2 \implies 3x^2 = 10000 \implies x = \frac{100}{\sqrt{3}} \approx 57.74\text{ m} \in [0, 500].
$$

### 4. Endpoint and Critical-Point Comparison

Evaluate $C(x)$ at the critical point and at both endpoints:

* At $x = 0$:

$$
C(0) = 2c(100) + 500c = 700c.
$$

* At $x = \frac{100}{\sqrt{3}}$:

$$
\sqrt{10000 + \frac{10000}{3}} = \frac{200}{\sqrt{3}},
$$

$$
C\!\left(\frac{100}{\sqrt{3}}\right) = 2c\cdot\frac{200}{\sqrt{3}} + c\left(500 - \frac{100}{\sqrt{3}}\right) = c\left(500 + \frac{300}{\sqrt{3}}\right) = c\left(500 + 100\sqrt{3}\right) \approx 673.21c.
$$

* At $x = 500$:

$$
C(500) = 2c\sqrt{10000 + 250000} = 200\sqrt{26}\,c \approx 1019.80c.
$$

### 5. Conclusion

The cost is minimized when the cable emerges from the water at

$$
x = \frac{100}{\sqrt{3}} \approx 57.74\text{ m}
$$

along the bank from the point directly opposite $A$ (leaving $500 - \frac{100}{\sqrt{3}} \approx 442.26\text{ m}$ of cable on land), giving a minimum cost of $c(500 + 100\sqrt{3}) \approx 673.21c$.

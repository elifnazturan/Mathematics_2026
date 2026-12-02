# Exercise 15. Comparing Directions Using the Cosine of the Angle

## Question

Given

$$
a = (1, 2, 1), \qquad b = (2, 4, 2), \qquad c = (2, 0, 3)
$$

compute

$$
\frac{u \cdot v}{|u|\,|v|}
$$

for each pair. Order the pairs in increasing order of the angle between the vectors. Explain why (noting that the value is $1$ even when the lengths of the vectors differ).

## Solution

### 1. Computing $\frac{u \cdot v}{|u|\,|v|}$ for Each Pair

First, we compute the Euclidean norms of $a$, $b$, and $c$:

$$
|a| = \sqrt{1^2 + 2^2 + 1^2} = \sqrt{1 + 4 + 1} = \sqrt{6}
$$

$$
|b| = \sqrt{2^2 + 4^2 + 2^2} = \sqrt{4 + 16 + 4} = \sqrt{24} = 2\sqrt{6}
$$

$$
|c| = \sqrt{2^2 + 0^2 + 3^2} = \sqrt{4 + 0 + 9} = \sqrt{13}
$$

Now we evaluate $\cos\theta = \frac{u \cdot v}{|u|\,|v|}$ for each of the three pairs:

**Pair $(a, b)$:**

$$
a \cdot b = 1 \cdot 2 + 2 \cdot 4 + 1 \cdot 2 = 2 + 8 + 2 = 12
$$

$$
\frac{a \cdot b}{|a|\,|b|} = \frac{12}{\sqrt{6} \cdot 2\sqrt{6}} = \frac{12}{12} = 1
$$

**Pair $(a, c)$:**

$$
a \cdot c = 1 \cdot 2 + 2 \cdot 0 + 1 \cdot 3 = 2 + 0 + 3 = 5
$$

$$
\frac{a \cdot c}{|a|\,|c|} = \frac{5}{\sqrt{6}\sqrt{13}} = \frac{5}{\sqrt{78}} \approx 0.5661
$$

**Pair $(b, c)$:**

$$
b \cdot c = 2 \cdot 2 + 4 \cdot 0 + 2 \cdot 3 = 4 + 0 + 6 = 10
$$

$$
\frac{b \cdot c}{|b|\,|c|} = \frac{10}{2\sqrt{6}\sqrt{13}} = \frac{5}{\sqrt{78}} \approx 0.5661
$$

### 2. Ordering by Increasing Angle Between the Vectors

On the interval $[0, \pi]$, the cosine function $\cos\theta$ is strictly decreasing, so a larger cosine corresponds to a smaller angle $\theta \in [0, \pi]$. Comparing the values:

$$
1 > \frac{5}{\sqrt{78}}
$$

Therefore, the corresponding angles satisfy

$$
\theta_{(a, b)} = 0^\circ < \theta_{(a, c)} = \theta_{(b, c)} = \arccos\left(\frac{5}{\sqrt{78}}\right) \approx 55.52^\circ
$$

In increasing order of the angle between the vectors, the pairs are:

1. $(a, b)$ with angle $0^\circ$ (cosine equal to $1$)
2. $(a, c)$ and $(b, c)$ tied with angle $\arccos\left(\frac{5}{\sqrt{78}}\right) \approx 55.52^\circ$ (cosine equal to $\frac{5}{\sqrt{78}}$)

### 3. Explanation: Direction vs. Length

Dividing $u \cdot v$ by $|u|\,|v|$ normalizes both vectors to unit length ($\frac{u}{|u|}$ and $\frac{v}{|v|}$), so the quotient isolates **direction** from **magnitude (length)**. Even though $|b| = 2\sqrt{6} \neq \sqrt{6} = |a|$, we have $b = 2a$, meaning $a$ and $b$ point in the exact same direction; thus $\frac{a \cdot b}{|a|\,|b|} = 1$ and the angle between them is $0^\circ$. Likewise, because $b$ is a positive scalar multiple of $a$, the angle between $b$ and $c$ is identical to the angle between $a$ and $c$, giving the exact same cosine value $\frac{5}{\sqrt{78}}$.

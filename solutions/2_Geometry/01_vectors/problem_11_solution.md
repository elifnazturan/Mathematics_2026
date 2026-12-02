# Exercise 11. Decomposition into Parallel and Perpendicular Components

## Question

Decompose $u = (3, 4)$ into parallel and perpendicular components relative to $v = (1, 2)$. Check that

$$
u = u_{\parallel} + u_{\perp}, \qquad u_{\perp} \cdot v = 0
$$

Explain why these two checks are independent verifications.

## Solution

### 1. Computing the Parallel Component $u_{\parallel}$

The parallel component of $u = (3, 4)$ along $v = (1, 2)$ is the orthogonal projection of $u$ onto $v$:

$$
u_{\parallel} = \mathrm{proj}_v\,u = \frac{u \cdot v}{v \cdot v} v
$$

Evaluating the dot products $u \cdot v$ and $v \cdot v$:

$$
u \cdot v = 3 \cdot 1 + 4 \cdot 2 = 3 + 8 = 11
$$

$$
v \cdot v = 1^2 + 2^2 = 1 + 4 = 5
$$

Substituting these values into the projection formula gives

$$
u_{\parallel} = \frac{11}{5}(1, 2) = \left(\frac{11}{5},\; \frac{22}{5}\right)
$$

### 2. Computing the Perpendicular Component $u_{\perp}$

Subtracting $u_{\parallel}$ from $u$ yields the perpendicular component:

$$
u_{\perp} = u - u_{\parallel} = (3, 4) - \left(\frac{11}{5},\; \frac{22}{5}\right) = \left(\frac{15}{5} - \frac{11}{5},\; \frac{20}{5} - \frac{22}{5}\right) = \left(\frac{4}{5},\; -\frac{2}{5}\right)
$$

### 3. Verifying $u = u_{\parallel} + u_{\perp}$ and $u_{\perp} \cdot v = 0$

**First check ($u = u_{\parallel} + u_{\perp}$):**

$$
u_{\parallel} + u_{\perp} = \left(\frac{11}{5},\; \frac{22}{5}\right) + \left(\frac{4}{5},\; -\frac{2}{5}\right) = \left(\frac{15}{5},\; \frac{20}{5}\right) = (3, 4) = u
$$

**Second check ($u_{\perp} \cdot v = 0$):**

$$
u_{\perp} \cdot v = \frac{4}{5} \cdot 1 + \left(-\frac{2}{5}\right) \cdot 2 = \frac{4}{5} - \frac{4}{5} = 0
$$

### 4. Why These Two Checks Are Independent Verifications

Each condition tests a distinct requirement of an orthogonal decomposition, and neither condition implies the other:

* **Reconstruction ($u = u_{\parallel} + u_{\perp}$):** Verifies that no part of $u$ was lost or distorted when splitting it into two pieces—that is, the two components actually sum back to the original vector $u$. For instance, taking $u_{\parallel} = (1, 2)$ and $u_{\perp} = (2, 2)$ satisfies $u_{\parallel} + u_{\perp} = (3, 4)$, yet $u_{\perp}$ is not perpendicular to $v$.
* **Orthogonality ($u_{\perp} \cdot v = 0$):** Verifies that all of the component of $u$ along the direction of $v$ was properly removed from $u_{\perp}$ (so the projection coefficient $\frac{u \cdot v}{v \cdot v}$ was computed without error). For instance, $u_{\perp} = (2, -1)$ satisfies $u_{\perp} \cdot v = 0$, yet it has the wrong scale and would not sum with $u_{\parallel}$ to give $u$.

Together, both checks guarantee that $u_{\parallel}$ and $u_{\perp}$ form the unique orthogonal decomposition of $u$ relative to $v$.

# Problem 12. Complete Model and Computer Verification

## Question

A museum wants to create a rectangular exhibition room next to an existing straight wall. The side along the wall does not need to be built. The remaining three sides are to be constructed to two different standards: the two sides perpendicular to the wall cost $300\text{ PLN/m}$ each, while the side parallel to the wall costs $500\text{ PLN/m}$. The budget is $30{,}000\text{ PLN}$.

Build a model that maximizes the area of the room and prepare a complete analysis containing:

* definition of variables and units,
* mathematical model,
* domain resulting from the problem statement,
* computation of the derivative,
* determination and verification of the optimum,
* interpretation of the result,
* graph of the objective function,
* numerical verification of several values near the optimum found.

Finally, indicate which part of the solution required modeling the problem and which part was only the execution of the calculation. Produce the graph and computer calculations only after completing the mathematical solution, and treat them as verification.

## Solution

### 1. Definition of Variables and Units

* $x$: length of each of the two sides perpendicular to the existing wall $[\text{m}]$.
* $y$: length of the side parallel to the existing wall $[\text{m}]$.
* $A$: area of the rectangular exhibition room $[\text{m}^2]$.
* $C$: total construction cost $[\text{PLN}]$.

### 2. Mathematical Model

Using the full budget of $30{,}000\text{ PLN}$:

$$300(2x) + 500y = 30{,}000 \implies 600x + 500y = 30{,}000 \implies 6x + 5y = 300.$$

Solving for $y$:

$$y = 60 - \frac{6}{5}x.$$

The objective function (area to maximize) is:

$$A(x) = x y = x\left(60 - \frac{6}{5}x\right) = 60x - \frac{6}{5}x^2.$$

### 3. Domain

All side lengths must be strictly positive:

$$x > 0 \qquad \text{and} \qquad y = 60 - \frac{6}{5}x > 0 \implies x < 50.$$

Thus, the domain is:

$$x \in (0, 50).$$

### 4. Computation of the Derivative

Differentiating $A(x)$ with respect to $x$:

$$A'(x) = 60 - \frac{12}{5}x.$$

### 5. Determination and Verification of the Optimum

Setting $A'(x) = 0$:

$$60 - \frac{12}{5}x = 0 \implies \frac{12}{5}x = 60 \implies x = 25\text{ m}.$$

Using the second derivative test:

$$A''(x) = -\frac{12}{5} < 0.$$

Because $A''(x) < 0$ everywhere on $(0, 50)$, the critical point $x = 25\text{ m}$ yields the unique global maximum.

The corresponding parallel side length is:

$$y = 60 - \frac{6}{5}(25) = 30\text{ m}.$$

The maximum area is:

$$A(25) = 25 \cdot 30 = 750\text{ m}^2.$$

### 6. Interpretation of the Result

To maximize the exhibition area within the $30{,}000\text{ PLN}$ budget, the room should measure **$25\text{ m}$ perpendicular to the wall** and **$30\text{ m}$ parallel to the wall**, giving a maximum area of **$750\text{ m}^2$**. Notice the cost allocation at the optimum:

* Perpendicular sides: $2 \cdot 25 \cdot 300 = 15{,}000\text{ PLN}$ ($50\%$ of the budget).
* Parallel side: $30 \cdot 500 = 15{,}000\text{ PLN}$ ($50\%$ of the budget).

### 7. Graph of the Objective Function (Post-Solution Verification)

$A(x) = -\frac{6}{5}(x - 25)^2 + 750$ is a downward-opening parabola with vertex at $(25, 750)$ and intercepts at $(0, 0)$ and $(50, 0)$:

```text
  A (m^2)
  750 |            .-.
      |          .'   '.
  720 |       .-'       '-.
      |     .'             '.
    0 +----+-------+-------+----> x (m)
      0   20      25      30   50

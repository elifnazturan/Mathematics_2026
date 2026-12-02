# Exercise 3. Vector Normalization

## Question

For $v = (3, 4)$, find the unit vector $e$ with the same direction and orientation. Check that $|e| = 1$, reconstruct $v$ in the form $v = |v|\,e$, and explain what changes and what remains unchanged during normalization.

## Solution

### 1. Finding the Unit Vector $e$

First, we compute the Euclidean norm (length) of $v = (3, 4)$:

$$
|v| = \sqrt{3^2 + 4^2} = \sqrt{9 + 16} = \sqrt{25} = 5
$$

Dividing $v$ by its positive length $|v| = 5$ gives the unit vector $e$ with the same direction and orientation:

$$
e = \frac{v}{|v|} = \frac{1}{5}(3, 4) = \left(\frac{3}{5},\; \frac{4}{5}\right)
$$

### 2. Checking That $|e| = 1$

Computing the Euclidean norm of $e = \left(\frac{3}{5}, \frac{4}{5}\right)$:

$$
|e| = \sqrt{\left(\frac{3}{5}\right)^2 + \left(\frac{4}{5}\right)^2} = \sqrt{\frac{9}{25} + \frac{16}{25}} = \sqrt{\frac{25}{25}} = \sqrt{1} = 1
$$

Thus, $e$ is indeed a unit vector.

### 3. Reconstructing $v$ in the Form $v = |v|\,e$

Multiplying $e = \left(\frac{3}{5}, \frac{4}{5}\right)$ by $|v| = 5$:

$$
|v|\,e = 5\left(\frac{3}{5},\; \frac{4}{5}\right) = (3, 4) = v
$$

### 4. What Changes and What Remains Unchanged During Normalization

* **What changes:** The **magnitude (length)** of the vector changes—here it is scaled by $\frac{1}{|v|} = \frac{1}{5}$ from $|v| = 5$ to $|e| = 1$ (and correspondingly, the coordinates are scaled by $\frac{1}{5}$).
* **What remains unchanged:** Because we divide by a strictly positive scalar $|v| > 0$, both the **direction** (the line along which the vector lies) and the **orientation** (the sense in which it points along that line) remain completely unchanged.

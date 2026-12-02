# Exercise 2. Distance as Length of a Vector

## Question

The points are $A = (1, 2, 3)$ and $B = (4, -2, 6)$.

1. Form $\overrightarrow{AB}$.
2. Compute its length.
3. Compute the distance between the points using the coordinate formula.
4. Explain why both calculations give the same result.

## Solution

### 1. Forming the Displacement Vector $\overrightarrow{AB}$

Subtracting the coordinates of $A = (1, 2, 3)$ from the coordinates of $B = (4, -2, 6)$ gives

$$
\overrightarrow{AB} = (4 - 1,\; -2 - 2,\; 6 - 3) = (3, -4, 3)
$$

### 2. Computing the Length of $\overrightarrow{AB}$

Taking the Euclidean norm of $\overrightarrow{AB} = (3, -4, 3)$ yields

$$
|\overrightarrow{AB}| = \sqrt{3^2 + (-4)^2 + 3^2} = \sqrt{9 + 16 + 9} = \sqrt{34}
$$

### 3. Computing the Distance Using the Coordinate Formula

Applying the 3D Euclidean distance formula directly to $A = (1, 2, 3)$ and $B = (4, -2, 6)$ gives

$$
d(A, B) = \sqrt{(4 - 1)^2 + (-2 - 2)^2 + (6 - 3)^2} = \sqrt{3^2 + (-4)^2 + 3^2} = \sqrt{9 + 16 + 9} = \sqrt{34}
$$

### 4. Why Both Calculations Give the Same Result

The components of the displacement vector $\overrightarrow{AB} = (x_B - x_A,\; y_B - y_A,\; z_B - z_A)$ are precisely the coordinate differences $(x_B - x_A)$, $(y_B - y_A)$, and $(z_B - z_A)$ that appear inside the squares of the distance formula. Therefore, computing the length $|\overrightarrow{AB}| = \sqrt{(x_B - x_A)^2 + (y_B - y_A)^2 + (z_B - z_A)^2}$ and evaluating the coordinate distance formula $d(A, B)$ perform the exact same arithmetic operations and necessarily produce the same result, $\sqrt{34}$.

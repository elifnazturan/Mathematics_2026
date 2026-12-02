# Exercise 10. Triangle Area from Vectors

## Question

The points

$$
A = (0, 0, 0), \qquad B = (2, 1, 0), \qquad C = (1, 3, 2)
$$

form a triangle. Construct $\overrightarrow{AB}$ and $\overrightarrow{AC}$, compute the area of the parallelogram using the cross product, and then find the area of the triangle. Explain the factor $\frac{1}{2}$.

## Solution

### 1. Constructing the Side Vectors $\overrightarrow{AB}$ and $\overrightarrow{AC}$

Using $A = (0, 0, 0)$ as the initial point, the two edge vectors spanning the triangle are

$$
\overrightarrow{AB} = (2 - 0,\; 1 - 0,\; 0 - 0) = (2, 1, 0)
$$

$$
\overrightarrow{AC} = (1 - 0,\; 3 - 0,\; 2 - 0) = (1, 3, 2)
$$

### 2. Cross Product and Area of the Parallelogram

Computing the cross product $\overrightarrow{AB} \times \overrightarrow{AC}$ gives

$$
\overrightarrow{AB} \times \overrightarrow{AC} = (1 \cdot 2 - 0 \cdot 3,\; 0 \cdot 1 - 2 \cdot 2,\; 2 \cdot 3 - 1 \cdot 1) = (2, -4, 5)
$$

The area of the parallelogram spanned by $\overrightarrow{AB}$ and $\overrightarrow{AC}$ equals the Euclidean norm of their cross product:

$$
\mathrm{Area}_{\text{parallelogram}} = |\overrightarrow{AB} \times \overrightarrow{AC}| = \sqrt{2^2 + (-4)^2 + 5^2} = \sqrt{4 + 16 + 25} = \sqrt{45} = 3\sqrt{5}
$$

### 3. Area of the Triangle and Explanation of the Factor $\frac{1}{2}$

The area of triangle $ABC$ is half the area of the parallelogram spanned by $\overrightarrow{AB}$ and $\overrightarrow{AC}$:

$$
\mathrm{Area}_{\triangle ABC} = \frac{1}{2}|\overrightarrow{AB} \times \overrightarrow{AC}| = \frac{3\sqrt{5}}{2}
$$

**Why the factor $\frac{1}{2}$ appears:** The diagonal connecting $B$ and $C$ divides the parallelogram formed by $\overrightarrow{AB}$ and $\overrightarrow{AC}$ into two congruent triangles ($\triangle ABC$ and its reflected counterpart across the midpoint of $BC$). Since both triangles have the exact same base and height—and equal area—each triangle accounts for half of the total area of the parallelogram.

# Exercise 13. Are Four Points Coplanar?

## Question

Given

$$
A = (0, 0, 0), \qquad B = (1, 2, 0), \qquad C = (0, 1, 1), \qquad D = (2, 5, 1)
$$

1. Construct $\overrightarrow{AB}$ and $\overrightarrow{AC}$.
2. Find $n = \overrightarrow{AB} \times \overrightarrow{AC}$.
3. Construct $\overrightarrow{AD}$ and check whether $\overrightarrow{AD} \cdot n = 0$.
4. Based on this, decide whether $D$ lies in the plane determined by $A$, $B$, and $C$, and justify this criterion.

## Solution

### 1. Constructing $\overrightarrow{AB}$ and $\overrightarrow{AC}$

Using $A = (0, 0, 0)$ as the reference point, we form the two vectors spanning the plane through $A$, $B$, and $C$:

$$
\overrightarrow{AB} = (1 - 0,\; 2 - 0,\; 0 - 0) = (1, 2, 0)
$$

$$
\overrightarrow{AC} = (0 - 0,\; 1 - 0,\; 1 - 0) = (0, 1, 1)
$$

### 2. Finding $n = \overrightarrow{AB} \times \overrightarrow{AC}$

Computing the cross product of $\overrightarrow{AB} = (1, 2, 0)$ and $\overrightarrow{AC} = (0, 1, 1)$ gives

$$
n = \overrightarrow{AB} \times \overrightarrow{AC} = (2 \cdot 1 - 0 \cdot 1,\; 0 \cdot 0 - 1 \cdot 1,\; 1 \cdot 1 - 2 \cdot 0) = (2, -1, 1)
$$

Note that $n = (2, -1, 1) \neq (0, 0, 0)$, so $A$, $B$, and $C$ are non-collinear and uniquely determine a plane.

### 3. Constructing $\overrightarrow{AD}$ and Checking $\overrightarrow{AD} \cdot n = 0$

Constructing the displacement vector from $A = (0, 0, 0)$ to $D = (2, 5, 1)$ gives

$$
\overrightarrow{AD} = (2 - 0,\; 5 - 0,\; 1 - 0) = (2, 5, 1)
$$

Evaluating the dot product $\overrightarrow{AD} \cdot n$:

$$
\overrightarrow{AD} \cdot n = 2 \cdot 2 + 5 \cdot (-1) + 1 \cdot 1 = 4 - 5 + 1 = 0
$$

Thus, $\overrightarrow{AD} \cdot n = 0$ holds.

### 4. Conclusion and Geometric Justification

Because $\overrightarrow{AD} \cdot n = 0$, the point $D = (2, 5, 1)$ **lies in the plane** determined by $A$, $B$, and $C$ (so all four points $A$, $B$, $C$, and $D$ are coplanar).

**Justification of the criterion:** The cross product $n = \overrightarrow{AB} \times \overrightarrow{AC}$ is a normal vector perpendicular to the plane spanned by $\overrightarrow{AB}$ and $\overrightarrow{AC}$ passing through $A$. A point $D$ belongs to this plane if and only if the displacement vector $\overrightarrow{AD}$ has zero component along the normal direction $n$—that is, if and only if $\overrightarrow{AD}$ is orthogonal to $n$, which is expressed algebraically by $\overrightarrow{AD} \cdot n = 0$.

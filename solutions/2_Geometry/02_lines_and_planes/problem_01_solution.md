# Exercise 1. Line Through Two Points

## Question

Find the equation of the line passing through $A = (1, 2)$ and $B = (4, -1)$ in parametric and general form. Identify an example of a direction vector and a normal vector. Verify that both points satisfy the equation you obtained.

## Solution

### 1. Direction Vector and Parametric Form

A direction vector along the line from $A = (1, 2)$ to $B = (4, -1)$ is

$$
d = \overrightarrow{AB} = (4 - 1, -1 - 2) = (3, -3)
$$

Using $A = (1, 2)$ as the base point and parameter $t \in \mathbb{R}$, the parametric equation of the line is

$$
\begin{pmatrix} x \\ y \end{pmatrix} = \begin{pmatrix} 1 \\ 2 \end{pmatrix} + t\begin{pmatrix} 3 \\ -3 \end{pmatrix}
$$

which gives the component equations

$$
x = 1 + 3t, \qquad y = 2 - 3t, \qquad t \in \mathbb{R}
$$

### 2. General Form and Normal Vector

From $x = 1 + 3t$, we have $3t = x - 1$. Substituting $3t = x - 1$ into $y = 2 - 3t$ gives

$$
y = 2 - (x - 1) = 3 - x
$$

Rearranging terms yields the general form

$$
x + y - 3 = 0
$$

From the general equation $ax + by + c = 0$ with $a = 1$ and $b = 1$, an example of a normal vector is

$$
n = (1, 1)
$$

Checking orthogonality between the direction vector $d = (3, -3)$ and the normal vector $n = (1, 1)$ confirms consistency:

$$
d \cdot n = 3 \cdot 1 + (-3) \cdot 1 = 3 - 3 = 0
$$

### 3. Verifying That Both Points Satisfy the Equation

Substituting $A = (1, 2)$ into $x + y - 3$:

$$
1 + 2 - 3 = 0
$$

Substituting $B = (4, -1)$ into $x + y - 3$:

$$
4 + (-1) - 3 = 0
$$

Both $A = (1, 2)$ and $B = (4, -1)$ satisfy $x + y - 3 = 0$.

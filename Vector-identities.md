Vector Identities and Indicial Notation
=======================================

First and foremost, in the study of advanced textbooks on fluid physics,
the student will encounter scalars, vectors, tensors (what??) and
Indicial/index notation (who??). This chapter attempts to familiarize
students with some laws of vectors and that of the indicial notation.
The mathematics of fluid physics is largely vectorized and depicted
using an index notation.

Vector identities
-----------------

#### The Nabla operator

The nabla operator, $\vec{\nabla}$ is a vector operator that may operate
on (used on) a vector field,
$\vec{v} = v_1 \,\hat{i} + v_2\,\hat{j} + v_3\,\hat{k}$.
$$\begin{aligned}
         \vec{\nabla} &= \hat{i} \,\frac{\partial}{\partial x} + \hat{j}\,\frac{\partial}{\partial y} + 
         \hat{k}\,\frac{\partial}{\partial z}
 \end{aligned}$$

The dot product of a vector field with the nabla operator is called the
*divergence of the vector field* and is a scalar. $$\begin{aligned}
          \vec{\nabla}\cdot\vec{v} &= \frac{\partial v_1}{\partial x} + \frac{\partial v_2}{\partial y} + 
          \frac{\partial v_3}{\partial z}
  \end{aligned}$$ The divergence is shown in terms of the Cartesian
coordinate system. Use ref.@papanastasiou to find the divergence of a
vector field in other coordinate systems as this may prove useful while
solving fluid physics problems of flows inside cylinders or spherical
containers.

One of the key contributions of the divergence is that mass conservation
is expressed as a divergence.

The cross product of a vector field with the nabla operator is called
*curl of the vector field* and is a vector quantity (unlike the
divergence, which is a scalar quantity):

$\vec{\nabla}\otimes\vec{v}$ is given by the determinant

& &\
& &\
v\_1 & v\_2 & v\_3

$$\begin{aligned}
                                                                                                                                 \vec{\nabla}\otimes\vec{v} &= \hat{i}\,\left(\frac{\partial v_3}{\partial y} - \frac{\partial 
                                                                                                                                                 v_2}{\partial z}\right) - \hat{j}\,\left(\frac{\partial v_3}{\partial x} - \frac{\partial 
                                                                                                                                                 v_1}{\partial z}\right) + \hat{k}\,\left(\frac{\partial v_2}{\partial x} - \frac{\partial 
                                                                                                                                 v_1}{\partial y}\right)
                                                                                                                                         \end{aligned}$$

Now, I will turn my attention to vector identities that are often used
in evaluating fluid flow.

### Vector identities 

For this exposition, let

-   $\vec{a}, \vec{b}$ be differential vectors

-   $\phi, \psi$ are differential scalar function of $(x,y,z)$

The following vector identities would prove useful: The gradient of
$(\phi + \psi)$ is given by: $$\begin{aligned}
                                                                                                                                                            \vec{\nabla}(\phi + \psi) &= \vec{\nabla}\phi + \vec{\nabla}\psi
                                                                                                                                                    \end{aligned}$$

Some other identities: $$\begin{aligned}
                                                                                                                                                             \vec{\nabla}\cdot(\vec{a} + \vec{b}) &= \vec{\nabla}\cdot\vec{a} + \vec{\nabla}\cdot\vec{b} \equiv \text{ 
                                                                                                                                                             scalar}\\
                                                                                                                                                              \vec{\nabla}\otimes(\vec{a} + \vec{b})&= \vec{\nabla}\otimes\vec{a} + \vec{\nabla}\otimes\vec{b} \equiv 
                                                                                                                                                              \text{ vector}\\
                                                                                                                                                               \vec{\nabla}\cdot(\phi\,\vec{a}) &= (\vec{\nabla}\phi)\cdot\vec{a} + \phi(\vec{\nabla}\cdot\vec{a})\\
                                                                                                                                                                              &= (grad\,\phi)\cdot\vec{a} + \phi(div\,\vec{a}) \equiv \text{ scalar}\\
                                                                                                                                                               \vec{\nabla}\cdot(\vec{a} \otimes \vec{b}) &= \vec{b}\cdot(\vec{\nabla}\otimes \vec{a}) - 
                                                                                                                                                               \vec{A}\cdot(\vec{\nabla}\otimes\vec{b}) \equiv \text{ scalar}\\
                                                                                                                                                               \vec{\nabla}\otimes(\vec{a}\otimes\vec{b}) &= (\vec{b}\cdot\vec{\nabla})\vec{a} - 
                                                                                                                                                               \vec{b}(\vec{\nabla}\cdot\vec{a}) - (\vec{a}\cdot\vec{\nabla})\vec{b} + \vec{a}(\vec{\nabla}\cdot\vec{b}) 
                                                                                                                                                               \equiv \text{ vector}\\
                                                                                                                                                               \vec{\nabla}(\vec{a}\cdot\vec{b}) &= (\vec{b}\cdot\vec{\nabla})\vec{a} + (\vec{a}\cdot\vec{\nabla})\vec{b} 
                                                                                                                                                               + \vec{b}\otimes(\vec{\nabla}\otimes\vec{a}) + \vec{a}\otimes(\vec{\nabla}\otimes\vec{b}) \equiv \text{ 
                                                                                                                                                               vector}\\
                                                                                                                                                               \vec{\nabla}\cdot(\vec{\nabla}\phi) &= \vec{\nabla}^2\phi = \frac{\partial^2 \phi}{\partial x^2} + 
                                                                                                                                                               \frac{\partial^2 \phi}{\partial y^2} + \frac{\partial^2 \phi}{\partial x^2} \equiv \text{Laplacian}\,\phi 
                                                                                                                                                               \equiv \Delta\,\phi \equiv \text{ scalar}
                                                                                                                                                       \end{aligned}$$

$$\begin{aligned}
                                                                                                                                                               \vec{\nabla}\cdot(\vec{\nabla}\vec{a}) & = \text{Laplacian}\,\vec{a} \equiv \Delta \vec{a} \equiv \text{ 
                                                                                                                                                               vector}\\
                                                                                                                                                                \vec{\nabla}\otimes(\vec{\nabla}\phi) &= 0 \equiv \text{ curl of the gradient of a scalar is zero}\\
                                                                                                                                                                \vec{\nabla}\cdot(\vec{\nabla}\otimes\vec{a}) &= 0 \equiv \text{ divergence of the curl of a vector is zero}\\
                                                                                                                                                                \vec{\nabla}\otimes(\vec{\nabla}\otimes\vec{a}) &= \vec{\nabla}(\vec{\nabla}\cdot\vec{a}) - \Delta \vec{a} 
                                                                                                                                                                \equiv \text{ vector}
                                                                                                                                                        \end{aligned}$$

Short exposition on indicial notation
-------------------------------------

Vectors and tensors have components. Instead of painfully writing
multiple components over and over again on lines of equation that span
into pages of equation, the indicial notation is used. A vector
$\vec{a}$ is denoted using indicial notation using index (subscript) $i$
as follows:

### Basic vector and tensor operations

$$\begin{aligned}
                                                                                                                                                                 \vec{a} &= a_1\,\hat{e_1} + a_2\,\hat{e_2} + \a_3\,\hat{e_3} \\
                                                                                                                                                                  \vec{a} &= a_i
                                                                                                                                                          \end{aligned}$$

A tensor is essentially a matrix. It also may be represented using
indicial notation as follows: $$\begin{aligned}
                                                                                                                                                                   \tensor{A} &= \begin{bmatrix}
                                                                                                                                                                                           A_{11} & A_{12} & A_{13} \\
                                                                                                                                                                                                           A_{21} & A_{22} & A_{33} \\
                                                                                                                                                                                                                           A_{31} & A_{32} & A_{33}
                                                                                                                                                                                                                                          \end{bmatrix} = A_{ij}
                                                                                                                                                                   \end{aligned}$$
where $i,j \to \text{ (row, column) }$.

The Kronecker delta is $$\begin{aligned}
                                                                                                                                                                             \delta_{ij} &= \begin{bmatrix}
                                                                                                                                                                                                                    1 & 0 & 0\\
                                                                                                                                                                                                                                                   0 & 1 & 0\\
                                                                                                                                                                                                                                                                                  0 & 0 & 1
                                                                                                                                                                                                                                                                                                   \end{bmatrix}
                                                                                                                                                                             \end{aligned}$$
In indicial notation, the Kronecker delta is: $$\begin{aligned}
                                                                                                                                                                                      \delta_{ij} &= \begin{cases}
                                                                                                                                                                                                               1, i=j\\
                                                                                                                                                                                                                                0, i\neq j
                                                                                                                                                                                                                                                \end{cases}
                                                                                                                                                                                      \end{aligned}$$

The alternating unit tensor: $$\begin{aligned}
                                                                                                                                                                                               \epsilon_{ijk} &= \begin{cases}
                                                                                                                                                                                                                           1 \text{ when } ijk=123, 231 \text{ or } 312\\
                                                                                                                                                                                                                                               0 \text{ when any two indices are same}\\
                                                                                                                                                                                                                                                                   -1 \text{ when } ijk=132, 213 \text{ or } 321
                                                                                                                                                                                                                                                                                      \end{cases}
                                                                                                                                                                                               \end{aligned}$$

Vector operations may be described using the indicial notation:
$$\begin{aligned}
                                                                                                                                                                                                        a\,\vec{b} &= \vec{c} \\
                                                                                                                                                                                                            \implies a\,b_i &= c_i : a \text{ is a scalar}
                                                                                                                                                                                                             \end{aligned}$$

$$\begin{aligned}
                                                                                                                                                                                                                        \text{Dot product: }\vec{a}\cdot\vec{b} &= c\\
                                                                                                                                                                                                                            \implies a_i\,b_i &= c \text{ where (c: scalar)} \wedge \text{ (i is a dummy index)}\\\\
                                                                                                                                                                                                                             \text{Tensor product: } \vec{a}\,\vec{b} &= \tensor{c} \\
                                                                                                                                                                                                                                 \implies a_i\,b_i &= c_{ij}\\\\
                                                                                                                                                                                                                                  \text{Cross product: }\vec{a} \otimes \vec{b} &= \vec{c}\\
                                                                                                                                                                                                                                      \implies \epsilon_{ijk}\,a_j\,b_k &= c_i
                                                                                                                                                                                                                                       \end{aligned}$$

### Calculus operations

The following description/transformation of coordinates is used:
$x \to x_1, y \to x_2, z \to x_3$

Temporal derivative of scalar field: $$\begin{aligned}
                                                                                                                                                                                                                                                \frac{\partial \phi}{\partial t} &= \partial_0\,\phi \equiv \partial_t\,\phi \equiv \phi_{,t}
                                                                                                                                                                                                                                        \end{aligned}$$
Gradient (spatial derivative) of scalar field: $$\begin{aligned}
                                                                                                                                                                                                                                                 \frac{\partial \phi}{\partial x} &= \partial_1\,\phi\\
                                                                                                                                                                                                                                                  \frac{\partial \phi}{\partial y} &= \partial_2\,\phi\\
                                                                                                                                                                                                                                                   \frac{\partial \phi}{\partial z} &= \partial_3\,\phi\\
                                                                                                                                                                                                                                                    \text{collectively, } & \frac{\partial \phi}{\partial x_i} \text{ or } \partial_i\,\phi
                                                                                                                                                                                                                                            \end{aligned}$$

Gradient of a vector field: $$\begin{aligned}
                                                                                                                                                                                                                                                     \frac{\partial \vec{a}}{\partial x} &= \partial_1\,a_i\\
                                                                                                                                                                                                                                                      \frac{\partial \vec{a}}{\partial y} &= \partial_2\,a_i\\
                                                                                                                                                                                                                                                       \frac{\partial \vec{a}}{\partial z} &= \partial_3\,a_i\\
                                                                                                                                                                                                                                                        \text{collectively, } & \frac{\partial a_i}{\partial x_j} \text{ or } \partial_j\,a_i
                                                                                                                                                                                                                                                \end{aligned}$$

Divergence of a vector field: $$\begin{aligned}
                                                                                                                                                                                                                                                         \vec{\nabla}\cdot\vec{a} &= b: b\text{ is a scalar}\\
                                                                                                                                                                                                                                                             \implies \partial_i\,a_i &= b
                                                                                                                                                                                                                                                     \end{aligned}$$

Curl of a vector field: $$\begin{aligned}
                                                                                                                                                                                                                                                              \vec{\nabla}\otimes\vec{a} &= \vec{b} \\
                                                                                                                                                                                                                                                                  \implies \epsilon_{ijk}\,\partial_j\,a_k &= b_i
                                                                                                                                                                                                                                                          \end{aligned}$$

Laplacian of a vector field: $$\begin{aligned}
                                                                                                                                                                                                                                                                   \Delta \vec{a} &= \vec{b} \\
                                                                                                                                                                                                                                                                       \implies \partial_i\,\partial_i\,a_j &= b_j
                                                                                                                                                                                                                                                               \end{aligned}$$

Example problems
----------------

1.  If $\phi = 3x^2 y - y^3 z^2$, find $\vec{\nabla}$ at $(1, -2, -1)$

2.  If $\vec{r} = x\hat{i} + y\hat{j} + z\hat{k}$, show that
    $\vec{\nabla}r^n - n r^{n-2}\vec{r}$ where
    $\vec{r} = \sqrt{x^2 + y^2 + z^2}$

3.  Given $\vec{\nabla}\phi$ is a vector field, the component of
    $\vec{\nabla}\phi$ in the dirction of a unit vector, $\hat{n}$, is
    given by $\vec{\nabla}\phi\cdot\hat{n}$. This is called the
    directional derivative of $\phi$ in the $\hat{n}$ direction. Find
    the directional derivative of $\phi = x^2yz + 4xz^2$ at $(1,-2,-1)$
    in the direction of vector
    $\vec{a} = 2\hat{i} - \hat{j} -2 \hat{k}$.

4.  Prove that:

    1.  $\vec{\nabla}\cdot(\vec{a} + \vec{b}) = \vec{\nabla}\cdot\vec{a} + \vec{\nabla}\cdot\vec{b}$

    2.  $\vec{\nabla}\cdot(\phi\,\vec{a}) = (\vec{\nabla}\phi)\cdot\vec{a} + \phi(\vec{\nabla}\cdot\vec{a})$

5.  A vector is solenoidal if it’s divergence is zero. Find the contant
    $a$ so that $\vec{v}$ is solenoidal.
    $\vec{v} = (x + 3y)\hat{i} + (y-2z)\hat{j} + (x + a\,z)\hat{k}$

6.  Prove the following vector identities:

    1.  $\vec{\nabla}\otimes(\vec{a} + \vec{b}) = \vec{\nabla}\otimes\vec{a} + \vec{\nabla}\otimes\vec{b}$

    2.  $\vec{\nabla}\otimes(\phi\,\vec{a}) = (\vec{\nabla}\phi)\otimes\vec{a}  + 
                                                                                                                                                                                                                                                                                                                                                           \phi(\vec{\nabla}\otimes\vec{a})$
# Derivative
In ***Numerics***, the derivative is evaluated using the two-point formula:
```math
\frac{df}{dx} = \frac{f(x + h) - f(x - h)}{2h}
```
where $x$ is the input point and $h$ represents a small change in $x$. By default, the step size $h$ is automatically determined according to the magnitude of $x$:
```math
\begin{equation}
  h =
    \begin{cases}
      \mid x \mid \cdot \epsilon^\frac{1}{2}  & x \neq 0\\
      \epsilon^\frac{1}{2}  & x = 0\\
    \end{cases}       
\end{equation}
```
where $\epsilon$ is double precision machine epsilon. The step size $h$ can also be user-defined. 

For example, consider the simple function:
```math
f(x)=x^3
```
Differentiating with respect to $x$ gives:
```math
\frac{df}{dx} =3x^2
```
Evaluating the function at $x=2$ yields a derivative equal to 12:
```math
\frac{df}{dx} =3\cdot2^2 = 12
```
Now, let's implement this in ***Numerics***. First, we need to reference Numerics and the Mathematic namespace:
```cs
using Numerics.Mathematics;
```
Next, create the test function:
```cs
/// <summary>
/// Test function of x^3
/// </summary>
public double FX(double x)
{
    return Math.Pow(x, 3);
}
```
And then compute the derivative using the NumericalDerivative class:
```cs
double dFdx = NumericalDerivative.Derivative(FX, 2); // 12
```

# Gradient
The gradient is a vector of first-order partial derivatives of a scalar-valued function: 
```math
\nabla f = \frac{\partial f}{\partial x_i} (i=1, 2, \ldots , n)
```
For example, consider a function with three variables:
```math
f(x,y,z)=x^3+y^4+z^5
```
Differentiating with respect to each variable gives:
```math
\frac{\partial f}{\partial x} =3x^2  \quad \frac{\partial f}{\partial y} =4y^3 \quad \frac{\partial f}{\partial z} =5z^4
```
Evaluating the function at $x=2$, $y=2$, and $z=2$ yields partial derivatives equal to $12$, $32$, and $80$, respectively. 
```math
\frac{\partial f}{\partial x} =3\cdot2^2=12  \quad \frac{\partial f}{\partial y} =4\cdot2^3=32 \quad \frac{\partial f}{\partial z} =5\cdot2^4=80
```
The gradient is the vector of the first-order partial derivatives:
```math
\nabla f = \{ \frac{\partial f}{\partial x}, \frac{\partial f}{\partial y}, \frac{\partial f}{\partial z} \} = \{ 12, 32, 80\}
```
Using ***Numerics***, create the test function:
```cs
/// <summary>
/// Test function of f(x,y,z)
/// </summary>
public double FXYZ(double[] x)
{
    return Math.Pow(x[0], 3) + Math.Pow(x[1], 4) + Math.Pow(x[2], 5);
}
```
And then compute the gradient:
```cs
double dFdx = NumericalDerivative.Gradient(FXYZ, new double[] {2, 2, 2}); // {12, 32, 80}
```
# Hessian
The Hessian is a square matrix of second-order partial derivatives of a scalar-valued function:
```math
\symbf{H}_{i,j} = \frac{\partial^2 f}{\partial x_i\partial x_j}
```
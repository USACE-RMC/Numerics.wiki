Numerical differentiation is a fundamental technique in various scientific and engineering fields. Many optimization algorithms, such as gradient descent and Newton's method, rely on calculating the gradient of a function to find its minimum or maximum points. Some optimization methods, like quasi-Newton methods, use the Hessian matrix (the matrix of second-order derivatives) to determine the curvature of the function. Numerical differentiation provides a way to approximate both the gradient and the Hessian matrix efficiently.

# Derivatives
In ***Numerics***, the derivative is evaluated using the two-point formula:
```math
\frac{df}{dx} = \frac{f(x + h) - f(x - h)}{2h}
```
where $x$ is the input point and $h$ represents a small change in $x$. In ***Numerics***, the step size $h$ is automatically determined according to the magnitude of $x$:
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
Now, let's implement this in ***Numerics***. First, we need to reference _Numerics_ and the _Mathematics_ namespace:
```cs
using Numerics.Mathematics;
```
Next, create the test function:
```cs
/// <summary>
/// Test function: f(x) = x^3
/// </summary>
public double FX(double x)
{
    return Math.Pow(x, 3);
}
```
And then compute the derivative using the _NumericalDerivative_ class and the _Derivative_ method, which uses the two-point formula:
```cs
double dFdx = NumericalDerivative.Derivative(FX, 2); // 11.999999949167176
```
The accuracy of numerical differentiation depends on the smoothness of the function and the step size. For functions with discontinuities or sharp gradients, the two-point formula might not accurately capture the derivative at those points. If the function changes rapidly, a larger step size might miss important details.   

The ***Numerics*** library also provides Ridder's method for computing the numerical derivative, which can be more accurate than the two-point method in some cases. This method also outputs an estimate of the error in the derivative:

```cs
double dFdx = NumericalDerivative.RiddersMethod(FX, 2, out var err); // 11.99999994392223
```

# Gradient
The gradient is a vector of first-order partial derivatives of a scalar-valued function: 
```math
\nabla f = (\frac{\partial f}{\partial x_1}, \frac{\partial f}{\partial x_2}, \ldots , \frac{\partial f}{\partial x_n})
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
The gradient is the vector of these first-order partial derivatives:
```math
\nabla f = \{ 12, 32, 80\}
```
In ***Numerics***, the gradient is computed using the two-point formula described earlier. Let's create the test function:
```cs
/// <summary>
/// Test function: f(x, y, z) = x^3 + y^4 + z^5
/// </summary>
public double FXYZ(double[] x)
{
    return Math.Pow(x[0], 3) + Math.Pow(x[1], 4) + Math.Pow(x[2], 5);
}
```
And then compute the gradient:
```cs
double[] gradient = NumericalDerivative.Gradient(FXYZ, new double[] {2, 2, 2}); 
// {12.000000019411923, 32.000000014301264, 79.999999754774166}
```
# Hessian
The Hessian is a square matrix of second-order partial derivatives of a scalar-valued function:
```math
\mathbf{H}_{i,j} = \frac{\partial^2 f}{\partial x_i\partial x_j}
```
Using the same 3-variable function as before $f(x,y,z)=x^3+y^4+z^5$, the Hessian matrix becomes:
```math
\symbf{H} =
  \left[ {\begin{array}{ccc}
   \frac{\partial^2 f}{\partial x\partial x} & \frac{\partial^2 f}{\partial x\partial y} & \frac{\partial^2 f}{\partial x\partial z} \\
   \frac{\partial^2 f}{\partial y\partial x} & \frac{\partial^2 f}{\partial y\partial y} & \frac{\partial^2 f}{\partial y\partial z} \\
   \frac{\partial^2 f}{\partial z\partial x} & \frac{\partial^2 f}{\partial z\partial y} & \frac{\partial^2 f}{\partial z\partial z} \\
  \end{array} } \right]
```
Since none of the variables interact with each other, the Hessian reduces to:
```math
\mathbf{H} =
  \left[ {\begin{array}{ccc}
   \frac{\partial^2 f}{\partial x^2} & 0 & 0 \\
   0 & \frac{\partial^2 f}{\partial y^2} & 0 \\
   0 & 0 & \frac{\partial^2 f}{\partial z^2} \\
  \end{array} } \right]
```
Taking the second-order derivatives with respect to each variable gives:
```math
\frac{\partial^2 f}{\partial x^2} =6x  \quad \frac{\partial^2 f}{\partial y^2} =12y^2 \quad \frac{\partial^2 f}{\partial z^2} =20z^3
```
Evaluating the function at $x=2$, $y=2$, and $z=2$ yields:. 
```math
\frac{\partial^2 f}{\partial x^2} =6\cdot2=12  \quad \frac{\partial^2 f}{\partial y^2} =12\cdot2^2=48 \quad \frac{\partial^2 f}{\partial z^2} =20\cdot2^3=160
```
Now, to compute the Hessian in ***Numerics***, simply do the following:
```cs
double[,] hessian = NumericalDerivative.Hessian(FXYZ, new double[] {2, 2, 2}); 
// {12.000009765258449, 8.5443864603330376E-06, 0}
// {8.5443864603330376E-06, 48.000004883487954, 0}
// {0, 0, 159.99999349326262}
```
Now, consider another example where the function variables interact:
```math
f(x,y)=x^3-2xy-y^6
```
The Hessian matrix is:
```math
\mathbf{H} =
  \left[ {\begin{array}{cc}
   \frac{\partial^2 f}{\partial x\partial x} & \frac{\partial^2 f}{\partial x \partial y}  \\
   \frac{\partial^2 f}{\partial y\partial x} & \frac{\partial^2 f}{\partial y \partial y} \\
  \end{array} } \right]
```
Taking the second-order derivatives with respect to each variable gives:
```math
\frac{\partial^2 f}{\partial x^2} =6x  \quad \frac{\partial^2 f}{\partial x \partial y} = \frac{\partial^2 f}{\partial y \partial x} = -2 \quad \frac{\partial^2 f}{\partial y^2} = -30y^4
```
Evaluating the function at $x=2$ and $y=2$ yields:. 
```math
\frac{\partial^2 f}{\partial x^2} =6\cdot2=12  \quad \quad \frac{\partial^2 f}{\partial y^2} =-30\cdot2^4=-480
```
Create the test function:
```cs
/// <summary>
/// Test function: f(x, y) = x^3 - 2xy - y^6
/// </summary>
public double FXY(double[] x)
{
    return Math.Pow(x[0], 3) - 2 * x[0] * x[1] - Math.Pow(x[1], 6);
}
```
Now, compute the Hessian using ***Numerics***:
```cs
double[,] hessian = NumericalDerivative.Hessian(FXY, new double[] {1, 2}); 
// {11.999941410166766, -2.000001627543075}
// {-2.000001627543075, -480.00004883487958}
```
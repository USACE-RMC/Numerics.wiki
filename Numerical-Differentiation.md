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
    return Math.Pow(x, 3d);
}
```
And then compute the derivative using the NumericalDerivative class:
```cs
double dFdx = NumericalDerivative.Derivative(FX, 2.0); // 12
```

# Gradient
The gradient is a vector of first-order partial derivatives of a scalar-valued function: 
```math
\frac{\partial f}{\partial \theta_i} (i=1, 2, \ldots , n)
```
where $\theta$ is a vector of function inputs. 

# Jacobian

# Hessian
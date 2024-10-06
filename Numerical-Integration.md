Numerical integration, also known as numerical quadrature, is a fundamental technique for approximating definite integrals. It has wide-ranging applications in various scientific and engineering fields. For example, in statistics, the expected value of a random variable is calculated using an integral, and numerical integration can be employed to approximate this expected value.

# Single Dimension Integration
The ***Numerics*** library provides several methods for performing numerical integration. Each algorithm computes an approximation to a definite integral of the form:
```math
I = \int_{a}^{b}f(x)dx
```
For the first example, let's consider a simple function with a single variable:
```math
f(x)=x^3
```
Integrating from $a=0$ to $b=1$ yields the exact solution:
```math
\int_{0}^{1}f(x)dx = \frac{1}{4}x^4 \biggr|_0^1 = \frac{1}{4} \cdot 1^4 - 0 = 0.25
```
Definite integrals can be numerically solved with Riemann sums, such as the trapezoidal rule. This method works by approximating the region under the function $f(x)$ as a trapezoid and calculating its area:
```math
I =\int_{0}^{1}f(x)dx \approx \left(\frac{f(a) + f(b)}{2} \right)\cdot(b-a)
```
This approximation can be improved by partitioning (or binning) the integration interval $[a,b]$ and then applying the trapezoidal rule to each subinterval and summing the results:
```math
I =\int_{0}^{1}f(x)dx \approx \sum_{i=1}^{N} \left(\frac{f(x_{i-1}) + f(x_i)}{2} \right)\cdot(x_i-x_i)
```

Now, let's implement this in ***Numerics***. First, we need to reference _Integration_ namespace:
```cs
using Numerics.Mathematics.Integration;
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
The _Integration_ class is a static class that contains the Midpoint Rule, Trapezoidal Rule, Simpson's Rule, ang the 10-point Gauss-Legendre integration methods. Let's first compute the integral using the Trapezoidal Rule shown above method with 10 bins (or steps):
```cs
double result = Integration.TrapezoidalRule(FX, 0, 1, 10); // 0.25249999999999995
```
Increasing the number of steps will increase the accuracy. Let's compute it again using 1,000 steps:
```cs
double result = Integration.TrapezoidalRule(FX, 0, 1, 1000); // 0.25000025000000053
```
We can see that this is much more precise. 

The ***Numerics*** library also provides more sophisticated, adaptive integration routines. 

# Multidimensional Integration
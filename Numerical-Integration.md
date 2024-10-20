Numerical integration, also known as numerical quadrature, is a fundamental technique for approximating definite integrals. It has wide-ranging applications in various scientific and engineering fields. For example, in statistics, the expected value of a random variable is calculated using an integral, and numerical integration can be employed to approximate this expected value.

# Single Dimension Integration
The ***Numerics*** library provides several methods for performing numerical integration on single dimensional integrands. Each algorithm computes an approximation to a definite integral of the form:
```math
I = \int_{a}^{b}f(x)  \cdot dx
```
For the first example, let's consider a simple function with a single variable:
```math
f(x)=x^3
```
Integrating from $a=0$ to $b=1$ yields the exact solution:
```math
\int_{0}^{1}f(x)  \cdot dx = \frac{1}{4}x^4 \biggr|_0^1 = \frac{1}{4} \cdot 1^4 - 0 = 0.25
```
Definite integrals can be numerically solved using Riemann sums, such as the trapezoidal rule. This method works by approximating the region under the function $f(x)$ as a trapezoid and calculating its area:
```math
I =\int_{0}^{1}f(x) \cdot  dx \approx \left(\frac{f(a) + f(b)}{2} \right)\cdot(b-a)
```
This approximation can be improved by partitioning (or binning) the integration interval $[a,b]$ and then applying the trapezoidal rule to each subinterval and summing the results:
```math
I =\int_{0}^{1}f(x) \cdot dx \approx \sum_{i=1}^{N} \left(\frac{f(x_{i-1}) + f(x_i)}{2} \right)\cdot(x_i-x_i)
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
The _Integration_ class is a static class that contains the Midpoint Rule, Trapezoidal Rule, Simpson's Rule, and the 10-point Gauss-Legendre integration methods. Let's first compute the integral using the Trapezoidal Rule shown above method with 10 bins (or steps):
```cs
double result = Integration.TrapezoidalRule(FX, 0, 1, 10); // 0.25249999999999995
```
Increasing the number of steps will increase the accuracy. Let's compute it again using 1,000 steps:
```cs
double result = Integration.TrapezoidalRule(FX, 0, 1, 1000); // 0.25000025000000053
```
We can see that this is much more precise. 

## Adaptive Integration
The challenge with static numerical integration methods, such as the trapezoidal rule mentioned above, is that the user must specify both the limits of integration and the number of integration bins. If the integrand function has subregions with high variance, this approach can lead to large approximation errors. Many real-world integrand functions have substantial weight concentrated in narrow subregions, resulting in wasted integration bins in areas that contribute little to the total weight.

Adaptive integration, a more refined numerical integration method, adjusts subintervals within the integration bounds based on the behavior of the function. These methods concentrate subintervals in regions that contribute the most to the integral, overcoming the limitations of static approaches.

The ***Numerics*** library provides two adaptive integration routines: the Adaptive Simpson's Rule and the Adaptive Gauss-Lobatto method. 

The Adaptive Simpson’s Rule (ASR) algorithm subdivides the integration interval recursively until a user-defined tolerance is achieved. In each subinterval, Simpson’s Rule is used to approximate the region under the function $f(x)$ as a weighted average of the trapezoidal and midpoint methods:
```math
I =\int_{a}^{b}f(x) \cdot dx \approx \left[f(a) + 4 \cdot f \left(\frac{a+b}{2} \right) + f(b) \right]\cdot \left(\frac{b-a}{6} \right)
```
The criterion for determining when to stop subdividing an interval is:
```math
\frac{1}{15} \cdot \left| S(a, m) + S(m, b) - S(a,b) \right| \leq \epsilon + \epsilon \cdot \left| S(a, b) \right|
```
where $[a,b]$ is the integration interval, $m = \frac{a+b}{2}$, $S(\cdot)$ represents Simpson's Rule evaluated at those intervals, and $\epsilon$ is the absolute and relative error tolerance for the interval. Each subinterval is recursively subdivided and evaluated until the specified tolerance is met. 

More details on the ASR and Adaptive Gauss-Lobatto (AGL) methods can be found in [[1]](#1) and [[2]](#2), respectively.

To use the ASR method, follow these steps:
```cs
var asr = new AdaptiveSimpsonsRule(FX3, 0, 1);
asr.Integrate();
double result = asr.Result; // 0.25
```
For this simple test function, the ASR method requires only $5$ function evaluations to converge with an absolute and relative tolerance of $1e^{-8}$. It should be noted that the ASR method gives exact results for 3rd degree (or less) polynomials.

Alternatively, we can use the AGL method as follows:
```cs
var agl = new AdaptiveGaussLobatto(FX3, 0, 1);
agl.Integrate();
double result = agl.Result; // 0.24999999999999997
```
The AGL method requires 18 function evaluations to converge given an absolute and relative tolerance of $1e^{-8}$. 

### Mean of the Gamma Distribution
For a more challenging test problem, let's compute the mean of a Gamma distribution with a scale of $\theta = 10$ and shape $\kappa = 5$. The true mean is $\theta \cdot \kappa = 50$.  The probability density function (PDF) of the Gamma distribution is as follows:
```math
f(x) = \frac{1}{\Gamma(\kappa)\theta^{\kappa}}x^{\kappa-1}e^{-\frac{x}{\theta}}
```
The mean of a probability distribution is computed as:
```math
\mu = \mathbb{E}[X] = \int_{-\infty}^{\infty} x \cdot f(x) \cdot  dx
```


Now, let's implement this in ***Numerics***. First, we need to reference _Integration_ and _Distributions_ namespaces:
```cs
using Numerics.Mathematics.Integration;
using Numerics.Distributions;
```
Then, using the ASR method, follow these steps:
```cs
// Create the Gamma distribution to integrate
var gamma = new GammaDistribution(10, 5);
// Set integration limits
double a = gamma.InverseCDF(1E-16);
double b = gamma.InverseCDF(1 - 1E-16); 
// Create the integrand function
double I(double x)
{
  return x * gamma.PDF(x);
}
// Perform integration
var asr = new AdaptiveSimpsonsRule(I, a, b);
ast.Integrate();
double result = asr.Result; // 50.000000004866415

```
The ASR method requires $365$ function evaluations to reach convergence. 

# Multidimensional Integration

# References
<a id="1">[1]</a> 
P. J. Davis and P. Rabinowitz, Methods of Numerical Integration, 2nd ed., Mineola, New York: Dover Publications, Inc., 2007. 

<a id="2">[2]</a> 
W. H. Press, S. A. Teukolsky, W. T. Vetterling and B. P. Flannery, Numerical Recipes: The Art of Scientific Computing., 3rd ed., Cambridge, UK: Cambridge University Press, 2017. 

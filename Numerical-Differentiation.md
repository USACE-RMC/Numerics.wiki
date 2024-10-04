# Derivative
The numerical derivative is computed using the two-point formula:
```math
\frac{\partial f}{\partial \theta} = \frac{f(\theta + h) - f(\theta - h)}{2h}
```
where $h$ represents a small change in $\theta$. The step size $h$ can be user-defined, or by default it is automatically determined according to the magnitude of the function input parameter:
```math
\begin{equation}
  h =
    \begin{cases}
      |x|\cdot\epsilon^\frac{1}{2}  & x \neq 0\\
      \epsilon^\frac{1}{2}  & x = 0\\
    \end{cases}       
\end{equation}
```
where $x$ is the input parameter and $\epsilon$ is double precision machine epsilon. 


# Gradient

# Hessian
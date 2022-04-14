Constrained optimization takes into consideration the inequality (G) and equality (H) constraints of the optimization problem. These constraints impose requirements on the solution space that must be met. Generally, equality constraints H can be strongly enforced in the problem. Alternatively, inequality constraints G may not be active, and therefore cannot directly be enforced. Nevertheless, there are several ways of dealing with both types of constraints in optimization problems, being penalized and augmented Lagrange methods those most used.

## Penalized methods

Penalized methods weakly enforce the inequality constraint, transforming a constrained problem to an unconstrained one. This is done by including the constraint in the objective function through a penalization function. The choice of this function determines the characteristics of the objective function and whether the constraint is enforced such that the resulting solution must be located inside the initial feasible domain or not.

## Augmented Lagrange methods

Augmented Lagrange methods take advantage of the Lagrangian formulation

![f1]

The Lagrangian is augmented to include a penalty term with weight r for the constraints:

![f2]

Finally, the method is defined as follows:
1. Select initial values for the Lagrange multipliers &lambda; and &mu; and the penalty weights r.
2. For fixed &lambda; and &mu;, minimize L<sub>a</sub>(s, &lambda;, &mu;) with respect to s to determine the new s for this iteration step.
3. Update &lambda; and &mu; to determine &lambda;<sub>new</sub>=max(0,&lambda;+rG(s)) and &mu;<sub>new</sub>=&mu;+rH(s).
4. Repeat steps 1 to 3 until convergence.

## Implementation in Kratos?

[f1]: https://latex.codecogs.com/png.image?\dpi{110}\bg{white}L_a=F&plus;\lambda^T\mathbf{G}&plus;\mu^T\mathbf{H}&plus;\mathbf{u}^{*T}\mathbf{S}
[f2]: https://latex.codecogs.com/png.image?\dpi{110}\bg{white}L=F&plus;\lambda^T\mathbf{G}&plus;\mu^T\mathbf{H}&plus;\mathbf{u}^{*T}\mathbf{S}&plus;\frac{1}{2}\sum_{i=1}^nr_i\left&space;[\max(0,&space;\mathbf{G}_i)&space;\right&space;]^2&plus;\frac{1}{2}\sum_{j=1}^mr_j\mathbf{H}_j^2
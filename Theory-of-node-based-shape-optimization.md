# General solution scheme

ShapeOptimizationApplication solves a discretized optimization problem through node-based shape optimization. Any given discretized optimization problem can be stated as:

![f1]

with F the objective function, and G as inequality and H equality sets of constraints. They are functions of the vector s of design variables and the vector u of n<sub>dof</sub> discrete state variables. The state variables u are a solution of a set S of state equations that are calculated previously. This equation can be expressed in Lagrangian form:

![f4]

The objective of the optimization process is often the calculation of the derivative of the Lagrangian, as ![f5] to update the design variables. In a general way, this can be calculated as:

![f6]

In an optimum, the Karush-Kuhn-Tucker (KKT) conditions are fulfilled:

![f2]

where &lambda;, &mu; and u<sup>*</sup> are vectors of Lagrange multipliers for the function L. This optimization problem is solved using steepest gradient descent method. To this end, the gradient dF/ds must be calculated, generally through sensitivity analysis methods. Once dF/ds is obtained, it is used for updating the values of s with the scheme

![f3]

where &alpha;<sub>s</sub> is a line search factor,&Delta;t is the timestep size and **d** is the negative gradient dF/ds. This process is solved iteratively until reaching a minimum. Being a numerical approach, the KKT conditions are never fully fulfilled, and the objective is to approach the minimum up to a reasonable accuracy degree.

Therefore, the general shape optimization loop would be:
1. Solve primal problem.
2. Calculate response values for F and their gradient using sensitivity analysis.
3. Update design values.
4. Check convergence.

In node-based shape optimization, the nodes of the geometry discretization are directly related with the shape design variables. The differences in the methods lie in the discretization and sensitivity analysis approaches.

### References
- Bletzinger, K.-U. (2017). Shape Optimization. In Encyclopedia of Computational Mechanics Second Edition (eds E. Stein, R. Borst and T.J.R. Hughes). https://doi.org/10.1002/9781119176817.ecm2109

[f1]: https://latex.codecogs.com/png.image?\dpi{110}\bg{white}\begin{align*}&space;\text{minimize&space;}&&space;F(\mathbf{s},\mathbf{u})&&space;\\&space;\text{subject&space;to&space;}&space;&&space;\mathbf{G}(\mathbf{s},\mathbf{u})\leq&space;0&space;\\&space;&\mathbf{H}(\mathbf{s},\mathbf{u})=0&space;\end{align*}&space;
[f2]: https://latex.codecogs.com/png.image?\dpi{110}\bg{white}\begin{align*}&space;L_s&space;=&space;F_s&plus;\mathbf{\lambda}^T\mathbf{G}_s&plus;\mathbf{\mu}^T\mathbf{H}_s&plus;\mathbf{u}^{*T}\mathbf{S}_s&=0&space;&\\&space;\lambda^TL_\lambda=\lambda^T\mathbf{G}&=0;&\lambda\geq&space;0&space;\\&space;L_\mu=\mathbf{H}&=0&space;\\&space;L_{u^*}=S&=0&space;\\&space;(\cdot)_a&=\frac{\partial(\cdot)}{\partial&space;a}&space;\end{align*}&space;
[f3]: https://latex.codecogs.com/png.image?\inline&space;\dpi{110}\bg{white}s(t&plus;\Delta&space;t)&space;=&space;s(t)&space;&plus;&space;\alpha_s\mathbf{d}_s\Delta&space;t
[f4]: https://latex.codecogs.com/png.image?\dpi{110}\bg{white}L=F&plus;\lambda^T\mathbf{G}&plus;\mu^T\mathbf{H}&plus;\mathbf{u}^{*T}\mathbf{S}
[f5]: https://latex.codecogs.com/png.image?\dpi{110}\bg{white}\frac{\mathrm{d}&space;L}{\mathrm{d}&space;s}&space;=&space;\frac{\mathrm{d}&space;F}{\mathrm{d}&space;s}&space;
[f6]: https://latex.codecogs.com/png.image?\dpi{110}\bg{white}\frac{\mathrm{d}L&space;}{\mathrm{d}&space;s}=\left&space;[\frac{\partial&space;F}{\partial&space;s}&plus;\lambda^T\frac{\partial&space;\mathbf{G}}{\partial&space;s}&plus;\mu^T\frac{\partial&space;\mathbf{H}}{\partial&space;s}&plus;\mathbf{u}^{*T}\frac{\partial&space;\mathbf{S}}{\partial&space;s}&space;\right&space;]&space;&plus;&space;\left&space;[\frac{\partial&space;F}{\partial&space;\mathbf{u}}&plus;\lambda^T\frac{\partial&space;\mathbf{G}}{\partial&space;\mathbf{u}}&plus;\mu^T\frac{\partial&space;\mathbf{H}}{\partial&space;\mathbf{u}}&plus;\mathbf{u}^{*T}\frac{\partial&space;\mathbf{S}}{\partial&space;\mathbf{u}}&space;\right&space;]\frac{\mathrm{d}\mathbf{u}&space;}{\mathrm{d}&space;s}
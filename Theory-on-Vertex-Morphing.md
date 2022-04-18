Vertex morphing is based on the discretization of the design field s(&xi; t) as s<sub>h</sub>, with &xi; the field parameters and t the time. In this case, this discretization is generally made through a set of shape functions N(&xi;):

![f1]

Each of the discrete design parameters s<sub>h</sub> influence several points of the discretized geometry z<sub>h</sub>, therefore a filter function A is applied. Integrating over the surface, we obtain

![f2]

The key aspect of vertex morphing resides in this filter functions A. The discrete gradient design of the objective function can be approximated by:

![f3]

With vertex morphing, the discrete design controls s<sub>j</sub> are identified to be the design handles or _vertices_ of the design model. When the geometry and design field discretizations are the same, only the choice of a filter is to be added to the analysis model. This filter may be constant or adaptative.

### References
- Bletzinger, K.-U. (2017). Shape Optimization. In Encyclopedia of Computational Mechanics Second Edition (eds E. Stein, R. Borst and T.J.R. Hughes). https://doi.org/10.1002/9781119176817.ecm2109

[f1]: https://latex.codecogs.com/png.image?\dpi{110}\bg{white}s(\xi,t)\approx&space;s_h&space;=&space;N(\xi)_js_j(t)
[f2]: https://latex.codecogs.com/png.image?\dpi{110}\bg{white}z_h(\xi_0)=\int_\Gamma&space;A(\xi-\xi_0)N_j(\xi)s_j\mathrm{d}\Gamma
[f3]: https://latex.codecogs.com/png.image?\dpi{110}\bg{white}\frac{\mathrm{d}&space;f_\Gamma}{\mathrm{d}&space;s}\approx&space;\sum_i&space;N_i\frac{\mathrm{d}&space;f_\Gamma}{\mathrm{d}&space;s_i};&space;\text{&space;and&space;}\frac{\mathrm{d}&space;f_\Gamma}{\mathrm{d}&space;s_i}=\int_\Gamma&space;A(\xi_i-\xi)\frac{\mathrm{d}&space;f_\Gamma}{\mathrm{d}&space;z}\mathrm{d}\Gamma
# Overview
MultiFreedom Constraints (**MFC**) are functional equations that connect two or more degrees of freedom components:

~~~
 F(nodal degree of freedom)  = prescribed value
~~~

An **MFC** of this form is called multipoint or multinode (**MPC**) if it involves *DoF* components at different nodes. The constraint is called *linear* if all displacement components appear linearly on the left-hand-side, and *nonlinear* otherwise.

There are basically three methods for treating **MFC**. 

1. **Master-Slave Elimination**. The degrees of freedom involved in each MFC are separated into master and slave freedoms. The slave freedoms are then explicitly eliminated. The modified equations do not contain the slave freedoms.
2. **Penalty Augmentation**. Also called the penalty function method. Each MFC is viewed as
the presence of a fictitious elastic structural element called penalty element that enforces it approximately. This element is parametrized by a numerical weight. The exact constraint is recovered if the weight goes to infinity. The **MFC**s are imposed by augmenting the finite element model with the penalty elements.
3. **Lagrange Multiplier Adjunction**. For each MFC an additional unknown is adjoined to the master stiffness equations. Physically this set of unknowns represent constraint forces that would enforce the constraints exactly should they be applied to the unconstrained system.

These methods can be compared, the following table resumes the differences between them.

![Comparison](https://raw.githubusercontent.com/KratosMultiphysics/Documentation/master/Wiki_files/MPC_wiki/mfc_comparison.png)

The **MFC** implemented in *Kratos* is the *Master-Slave Elimination*, this will be the one presented in the [*Formulation*](#formulation) section.

# Contents
1. [Formulation][formulation]
2. [Kratos interface (how to use it)][kratos_interface]
3. [References][references]

[formulation]: #formulation
[kratos_interface]: #kratos-interface-how-to-use-it
[references]: #references

# Formulation

![](https://raw.githubusercontent.com/KratosMultiphysics/Documentation/master/Wiki_files/MPC_wiki/bar_sctruture.png)

We will use a very simple structure example in order to explain how the formulation works. This structure consists of six bar elements connected by seven nodes that can only displace in the x direction. Before imposing various multifreedom constraints discussed below, the master stiffness equations for this problem are assumed to be

![](https://raw.githubusercontent.com/KratosMultiphysics/Documentation/master/Wiki_files/MPC_wiki/kuf.png)

# Kratos interface (how to use it)

# References
[1] "MultiFreedom Constraint I " by C. Felippa. [Link](http://kis.tu.kielce.pl/mo/COLORADO_FEM/colorado/IFEM.Ch08.pdf)

[2] "MultiFreedom Constraint II " by C. Felippa. [Link](http://kis.tu.kielce.pl/mo/COLORADO_FEM/colorado/IFEM.Ch09.pdf)

[3] "Multi-Point Constraints". [Link](https://mashayekhi.iut.ac.ir/sites/mashayekhi.iut.ac.ir/files//files_course/lesson_16.pdf)
# Overview

The objective of this text is to describe qualitatively the general framework developed in the **Structural Mechanics Application** related to the "**Constitutive Law**" problem in engineering. Attention is focused on the description of various constitutive models – based on phenomenological hyperelasticity, elastoplasticity, damage, viscoelasticity and elasto-viscoplasticity.

Since this is a work-in-progress, we are going to describe the present state of the Application but some other constitutive models will be added in the future, this is why we encourage you to propose new methodologies to be implemented, we are always willing to develop some useful tools for other engineers and professionals.

At this point, there are some Constitutive Laws (CL from now on) that are available and ready to use:
* Isotropic Elasticity (2D, 3D, Axisymmetric, truss, beam)
* HyperElasticity (2D, 3D)
* Isotropic Plasticity (3D)
* Isotropic Damage (3D)
* ViscoElasticity (3D)

A description of the previous models will be done in the following paragraphs.

# Isotropic Elasticity

This is the most simple CL but also one of the most used. Isotropic materials require two material parameters only, the Young modulus E and the Poisson's ratio _v_. The constitutive matrix for isotropic materials can be directly written in global cartesian axes. If initial strains and stresses are taken into account we can write:

  **σ**=**D : ε**

being **D** the Elastic Isotropic Constitutive Matrix expressed as:
![Constitutive Matrix .](https://github.com/KratosMultiphysics/Documentation/blob/master/Wiki_files/CL%20StructuralMech/CM.PNG)

The procedure is analogous with the 2D and axisymmetric case...

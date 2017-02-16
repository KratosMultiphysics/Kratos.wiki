# Overview

As explained in the [home page](https://github.com/KratosMultiphysics/Kratos/wiki), the _Kratos_ framework is oriented towards finite element modelling. This is a major advantage when creating standard finite element formulations. In these cases, _Kratos_ will provide most of the tedious code necessary, such as assembling the matrices, solving the system, priting the results in a file, and other task that would probably be more time consuming than transcribing the formulation itself into programming code. The aim of this tutorial is to describe step by step the implementation of a really simple element using as much as possible all these tools provided by _Kratos_. This way, we'll only have to create the element, boundary conditions and then tell _Kratos_ that our problemtype is a standard **FEM**. At first the code might seem a little scary but we'll try to explain the lines as much as possible. Let's begin!

(it must be noted that the framework is completely flexible and we could create a problemtype without even creating an element that does something, for example in edge based formulations) 

# Contents
1. [Basic description of the problem and main tools of Kratos used:][dummies1]
    1. [Components:][dummies1a]
    2. [Residual-based builder and solver:][dummies1b]
2. [Structure of the problemtype and other components:][dummies2]
    1. [Python Scripts:][dummies2a]
    2. [Basic Structure of Conditions and Elements:][dummies2b]
    3. [Files needed in our application:][dummies2c]
3. [Sections of this tutorial:][dummies3]
    1. [Creating our application: PureDiffussion:][dummies3a]
    2. [Editing the main files of the application and creating elements and conditions:][dummies3b]
    3. [Creating a first problem to be solved:][dummies3c]
        1. [Launching and viewing the postprocess file:][dummies3ca]
        2. [Using the GiD problemtype:][dummies3cb]

[dummies1]: https://github.com/KratosMultiphysics/Kratos/wiki/Kratos-For-Dummies/_edit#basic-description-of-the-problem-and-main-tools-of-kratos-used
[dummies1a]: https://github.com/KratosMultiphysics/Kratos/wiki/Kratos-For-Dummies#components
[dummies1b]: https://github.com/KratosMultiphysics/Kratos/wiki/Kratos-For-Dummies/_edit#residualbased-builder-and-solver
[dummies2]: link_here
[dummies2a]: link_here
[dummies2b]: link_here
[dummies2c]: link_here
[dummies3]: link_here
[dummies3a]: link_here
[dummies3b]: link_here
[dummies3c]: link_here
[dummies3ca]: link_here
[dummies3cb]: link_here

## Basic description of the problem and main tools of _Kratos_ used:

We'll create the simplest possible finite element formulation. For that purpose we'll create an application that solves a stationary heat conduction problem for 2D. This is a diffusion only problem with only one degree of freedom (DoF) per node. 

![](http://kratos-wiki.cimne.upc.edu/images/a/a4/CodeCogsEqn.png)

![](http://kratos-wiki.cimne.upc.edu/images/a/af/Our_example_results.jpg)

In this problem we're going to use a **residualbased** formulation. _Kratos_ already has a solver so we won't have to program it.

As seen in the previous section, our problem consists of a simple rigidity matrix **K** , that depends only on the geometry and the scalar permittivity (a closer look reveals that is simply the Laplacian matrix multiplied by this scalar). The other components of our problem are **boundary conditions**, which we'll assume fixed or free, and **thermal loads**. 

### Components

The **rigidity matrix ** will be calculated element by element, adding the rigidity of each element K to the global matrix. This reveals the first tool needed in our problemtype: an element.

For the **_Dirichlet_ conditions**, since we're using a residual-based calculation we'll have to multiply our boundary conditions by the K matrix. This can be done both element-wise once we have K or at the end of the problem. We chose to do it element-wise.

Finally, for the **nodal thermal loads** we have to add them node by node and add it to the right hand side vector of the system of equations (**RHS**). To do so we'll use a tool in _Kratos_ called Condition.

As you can see, we now have our main components:

* **A solver**
* **An element** (loop in elements, including K and _Dirichlet_ conditions)
* **A condition** (loop in nodes)

### Residualbased builder and solver

What is missing is a tool to assemble all these components. We could do it "by hand", but it is much simpler if we just use a builder and solver. _Kratos_ include a residual-based builder and solver. This way we only have to declare in our problem-type that we'll be using this tool and which are the elements and conditions. And that's it. We won't even need to tell the builder to loop the nodes or elements, just declaring them and then initializing the solver is enough and the process will be done.

Of course, to do so we'll have to respect the structure for both the element and conditions, but this is achieved by simply copying an existing one and modifying it to suit our needs, as will be seen below. 
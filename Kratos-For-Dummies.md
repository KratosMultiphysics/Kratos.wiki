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

[dummies1]: link_here
[dummies1a]: link_here
[dummies1b]: link_here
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

## Basic description of the problem and main tools of Kratos used:

We'll create the simplest possible finite element formulation. For that porpuose we'll create an application that solves a stationary heat conduction problem for 2D. This is a difussion only problem with only one degree of freedom (DoF) per node. 

\\( 1/x^{2} \\)

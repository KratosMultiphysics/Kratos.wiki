![](https://i.gifer.com/3jnq.gif)

# Overview

In this second part we will modify the element and the solver in order to compute a transient non-linear problem, in other words, compute the dynamic contribution of the element. We will use the tools already available on the Kratos framework (or KratosCore), like the *Newton-Rahpson* strategy, the convergence criterion and the **BDF** scheme. 

Finally all this will be integrated in one analysis stage file, that will replace the main script file. Helping in the future the development of coupled solver.

Additionally, you can see all the tools, processes, classes, variables, etc... available on the pỳthon interface of the *KratosCore* [here](https://github.com/KratosMultiphysics/Kratos/wiki/Kratos-classes-accesible-via-python).

# Contents

1. [Adding dynamic contribution to the element][dummiesnl1_1]
2. [Updating solver to Non-linear and transient][dummiesnl1_2]
    1. [Creating a wrapper of convergence criterion][dummiesnl1_2a]
    2. [Adding the transient scheme][dummiesnl1_2b]
    3. [Using the *Newton-Rahpson* strategy][dummiesnl1_2c]
3. [Integrate into an analysis stage][dummiesnl1_3]

[dummiesnl1_1]: #adding-dynamic-contribution-to-the-element
[dummiesnl1_2]: #updating-solver-to-non-linear-and-transient
[dummiesnl1_2a]: #creating-a-wrapper-of-convergence-criterion
[dummiesnl1_2b]: #adding-the-transient-scheme
[dummiesnl1_2c]: #using-the-newton-rahpson-strategy
[dummiesnl1_3]: #integrate-into-an-analysis-stage

## Adding dynamic contribution to the element

## Updating solver to Non-linear and transient

### Creating a wrapper of convergence criterion

### Adding the transient scheme

### Using the *Newton-Rahpson* strategy

## Integrate into an analysis stage
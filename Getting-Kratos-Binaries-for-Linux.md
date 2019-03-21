This page is under construction
This page covers the process of downloading a compiled version of Kratos for Linux and how to use it to run an example. 

## Minimum requirements

* Ubuntu 14.04 or greater (other flavors of Linux are supported but not tested. Ie. Suse, CentOS, RedHat...)

## Download and Installation

You can find the Kratos binaries for Linux in the [Release Section](https://github.com/KratosMultiphysics/Kratos/releases/tag/7.0)

1 - Download the zip file for linux

2 - Extract the contents of the zip in a location of your choice

That finalizes the installation process. In order to use Kratos.

## Usage

1 - Open the `runner.sh` and set the `KRATOS_ROOT` variable to your Kratos folder. You can now use this script to run any Kratos example.

2 - Download any example of your interest from the [Examples Repo](https://github.com/KratosMultiphysics/Examples) any copy the `runner.sh` script there. 

3 - Open the terminal and execute use the runner.sh script to execute the problem:

```bash
sh runner.sh MainKratos.py
```
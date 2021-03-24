Continuous integration means that changes in a software are frequently committed to a shared repository. This has many advantages such as detecting errors sooner, less possibilities for conflicts and others. For a more detailed explanation it is recommended to take a look at the corresponding [GitHub page](https://docs.github.com/en/actions/guides/about-continuous-integration#about-continuous-integration).

In order to avoid the introduction of errors from the commits, the code is continuously checked. This can include compiling, testing, but also other things like linting or code coverage checks.

In Kratos every pull request has to pass a set of tests in order to be merged. Those checks are the compilation and testing of the Core and several Applications on different systems (e.g. Linux, Windows) with different compilers (e.g. MSVC, GCC, CLANG, Intel).
If a required check fails, the pull request cannot be merged, even if it was approved!
Most of those checks are done with [Github Actions](https://github.com/features/actions). It is a (for open source projects) free service provided by GitHub to automate tasks related to software development.

# Current configurations
Different configurations are compiled and tested, e.g. with GCC and CLANG under Linux and MSVC under Windows
For details please check the [actions configuration files in the workflows folder](https://github.com/KratosMultiphysics/Kratos/tree/master/.github/workflows)

# CI check before merging pull requests
- Compiled in 
- Required checks
- Not required checks

- Skipping workflow runs

    See the [official documentation](https://docs.github.com/en/actions/guides/about-continuous-integration#skipping-workflow-runs)

# Nightly build

# Rules for adding an application to the CI
For adding a new application to the CI, the Technical Committee decided that the following is required ([see here](https://github.com/KratosMultiphysics/Kratos/issues/6412#issuecomment-590281954)):
- The Application must have tests
- Having at least two maintainers providing continuous support in case of CI failure. In case of no support the application would be removed from the CI.
- There are timers which limit the testing time for each applications (1 minute per Application for small tests, 15 minutes per Application for nightly tests). So the total CI time cannot be abused by one application. Please note that the CI machine is considerably slower than a normal desktop.

So applications which want to be part of the CI can create a PR adding the application to it. These PRs should be approved by the Technical Committee.


# FAQ
- How to restart a build? https://docs.github.com/en/actions/managing-workflow-runs/re-running-a-workflow

- How to check a branch without opening a pull request https://docs.github.com/en/actions/managing-workflow-runs/manually-running-a-workflow
=> currently supports CI and Nightly Build

- Cancelling (redundant) builds
Also mention: https://docs.github.com/en/actions/managing-workflow-runs/canceling-a-workflow

- Checks are failing even though I didn't modify this part of the code

# Further information (not only for developers)
- Where to find the files? [here](https://github.com/KratosMultiphysics/Kratos/tree/master/.github/workflows)
- [Reference Documentation](https://docs.github.com/en/actions/reference)
- [Supported runners and hardware resources](https://docs.github.com/en/actions/using-github-hosted-runners/about-github-hosted-runners#supported-runners-and-hardware-resources)
- [Supported software](https://docs.github.com/en/actions/using-github-hosted-runners/about-github-hosted-runners#supported-software)
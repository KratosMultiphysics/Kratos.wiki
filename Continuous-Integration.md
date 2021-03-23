The continuous integration in Kratos is done with [Github Actions](https://github.com/features/actions).

# CI check before merging pull requests

# Nightly build

# Rules for adding an application to the CI
For adding a new application to the CI the Technical Committee decided that the following is required ([see here](https://github.com/KratosMultiphysics/Kratos/issues/6412#issuecomment-590281954)):
- Obviously have tests!
- Having at least two maintainers providing continuous support in case of CI failure. In case of no support the application would be removed from the CI.
- There are timers which limits the testing time for each applications (1 minute per application for small tests). So the total CI time cannot be abused by one application. Please note that the CI machine is considerably slower than a normal desktop.

So applications which want to be part of the CI can create a PR adding the application to it. These PRs should be approved by the Technical Committee.


# FAQ
- How to restart a build?

- How to check a branch without opening a pull request

- Checks are failing even though I didn't modify this part of the code
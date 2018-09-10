This page provides a list of common changes for migration from ublas to AMatrix

## Using Kratos vector and matrix aliases
It is recommended to use Kratos vector and matrix aliases instead of ones define by ublas:

* Using `Vector` for a dynamic size vector of double
* Using `Matrix` for a dynamic size matrix of double
* Replacing the `boost::numeric::ublas::vector` with `DenseVector`
* Replacing the `boost::numeric::ublas::matrix` with `DenseMatrix`
* Replacing the `boost::numeric::ublas::bounded_vector` with `BoundedVector`
* Replacing the `boost::numeric::ublas::bounded_matrix` with `BoundedMatrix`
* Replacing the `bounded_vector` with `BoundedVector`
* Replacing the `bounded_matrix` with `BoundedMatrix`
* Relplacing the `matrix<` with `DenseMatrix<` **NOTE:** the `<` character should be included in this step to avoid unnecessary changes
* Replacing the `boost::numeric::ublas::prod` with `prod`
* Replacing the `boost::numeric::ublas::trans` with `trans`


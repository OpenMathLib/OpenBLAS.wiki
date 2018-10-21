# Notes on parallelism and OpenBLAS

### Primer on BLAS and LAPACK
The OpenBLAS project aims to develop a BLAS package. BLAS only provides somewhat low-level matrix and vector operations, such as matrix-matrix and matrix-vector multiplication.
For convenience, the OpenBLAS repository also integrates the [reference LAPACK implementation](https://github.com/Reference-LAPACK). This means if you compile OpenBLAS with LAPACK enabled, and link in the resulting library, you will be able to call the LAPACK subroutines. The LAPACK subroutines typically end up calling BLAS subroutines to do most of the computational work, thus the speed LAPACK subroutines is usually determined by the speed of the underlying BLAS library.



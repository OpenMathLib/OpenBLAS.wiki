### Primer on BLAS and LAPACK
The OpenBLAS project aims to develop a BLAS package. BLAS only provides somewhat low-level matrix and vector operations, such as matrix-matrix and matrix-vector multiplication.

For convenience, the OpenBLAS repository also integrates the [reference LAPACK implementation](https://github.com/Reference-LAPACK). This means if you compile OpenBLAS with LAPACK enabled, and link in the resulting library, you will be able to call LAPACK subroutines, in addition to BLAS subroutines. The LAPACK subroutines typically end up calling BLAS subroutines to do most of the computational work, thus the speed LAPACK subroutines is usually determined by the speed of the underlying BLAS library.

### Parallelism in OpenBLAS
BLAS operations tend to be well suited to parallelization, for example the speed a matrix-matrix multiplication can greatly improved by using multiple cores. However, some BLAS operations may be bottlenecked by the memory bandwidth available, and receive limited speedup from parallelization.

Also, operations done on small vectors and matrices do not benefit at all from the parallelization of the BLAS subroutines, because the time overhead of splitting the work between the available cores outweighs the time saved. While OpenBLAS has some thresholds that prevent the parallelization of operations, that would clearly not benefit from it, the efficiency of parallelization may be low when operation on small matrices.

As of 0.3.3, OpenBLAS has two different modes 
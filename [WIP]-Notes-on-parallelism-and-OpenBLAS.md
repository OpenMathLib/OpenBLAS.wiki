# WORK IN PROGRESS
# UNVERIFIED INFORMATION
# USE AT YOUR OWN RISK

### Primer on BLAS and LAPACK
The OpenBLAS project aims to develop a BLAS package. BLAS only provides somewhat low-level matrix and vector operations, such as matrix-matrix and matrix-vector multiplication.

For convenience, the OpenBLAS repository also integrates the [reference LAPACK implementation](https://github.com/Reference-LAPACK). This means if you compile OpenBLAS with LAPACK enabled, and link in the resulting library, you will be able to call LAPACK subroutines, in addition to BLAS subroutines. The LAPACK subroutines typically end up calling BLAS subroutines to do most of the computational work, thus the speed of LAPACK subroutines is usually determined by the speed of the underlying BLAS library.

### Parallelism in OpenBLAS
BLAS operations tend to be well suited to parallelization, for example the speed a matrix-matrix multiplication can greatly improved by using multiple cores. However, some BLAS operations may be bottlenecked by the memory bandwidth available, and receive limited speedup from parallelization.

Also, operations done on small vectors and matrices do not benefit at all from the parallelization of the BLAS subroutines, because the time overhead of splitting the work between the available cores outweighs the time saved. While OpenBLAS has some thresholds that prevent the parallelization of operations, that would clearly not benefit from it, the efficiency of parallelization may be low when operation on small matrices.

### Compile time options

Threading is controlled by a global on-off switch in `Makefile.rule`. As of 0.3.3, threading is enabled by default. It can be disabled by `USE_THREAD = 0` in `Makefile.rule`. If threading is disabled, the only threading related compile time switches that still affect the compiled library will be: `NO_AFFINITY` and `FCOMMON_OPT = -frecursive`.

As of 0.3.3, OpenBLAS has two different internal modes of parallelization, chosen at compile time:
* native parallelization via pthreads, default(as of 0.3.3)
* parallelization via OpenMP, activated by uncommenting `USE_OPENMP = 1` in `Makefile.rule`

The native threading is faster, but the OpenMP mode is more flexible and may allow the parallel execution of multiple BLAS and LAPACK operations (see below).

The maximum number of threads that OpenBLAS can use for the BLAS operations is set at compile time, using `NUM_THREADS = N`. It is recommended to set `N` equal to, or lower than the number of physical cores in your machine. Using excessively large values for `N` may degrade performance, even if you set the number of threads to a sensible value at runtime.

OpenBLAS can bind the threads it spawns to specific cores and NUMA nodes. This prevents the operating system from moving the threads between cores and NUMA nodes, and provides improved memory access in NUMA systems. This feature is however disabled by default (as of 0.3.3), due to some conflicts with programs that also use multithreading. (this was noted by [the users of the R statistical computing package](https://stat.ethz.ch/pipermail/r-sig-hpc/2012-April/001348.html))
If your software does not make use of multithreading, you can safely enable affinity control by uncommenting `NO_AFFINITY = 1` in in `Makefile.rule`, and receive a speed boost, especially on NUMA systems. (dual socket, etc.)

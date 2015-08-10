* BLAS-like extensions

| Routine       | Data Types    | Description     |
| ------------- |:------------- | :---------------|
| ?gemm3m       | c,z           | gemm3m            |
| ?imatcopy     | s,d,c,z       | in-place transpositon/copying   |
| ?omatcopy     | s,d,c,z       | out-of-place transpositon/copying    |
| ?geadd        | s,d,c,z       | matrix add   |


* Utility functions
  * openblas_get_num_threads
  * openblas_set_num_threads
  * openblas_get_num_procs
  * openblas_get_parallel
  * openblas_get_config

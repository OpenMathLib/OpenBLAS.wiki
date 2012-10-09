<hr noshade="noshade">
<center>
<a href="http://github.com/xianyi/OpenBLAS/wiki/Home"> [Home]</a>
<a href="http://github.com/xianyi/OpenBLAS/wiki/Document"> [Document]</a>
<a href="http://github.com/xianyi/OpenBLAS/wiki/faq"> [FAQ]</a>
<a href="http://github.com/xianyi/OpenBLAS/wiki/download"> [Download]</a>
<a href="http://list.rdcps.ac.cn/mailman/listinfo/openblas">[Mailing List]</a>
</center>
<hr noshade="noshade">

### General questions

+ **What is OpenBLAS? Why did you create this project?**

OpenBLAS is an open source BLAS library forked from the GotoBLAS2-1.13 BSD version. Since Mr. Kazushige Goto left TACC, GotoBLAS is no longer being maintained. Thus, we created this project to continue developing OpenBLAS/GotoBLAS.

+ **What's the difference between OpenBLAS and GotoBLAS?** 

In OpenBLAS 0.2.0, we optimized level 3 BLAS on the Intel Sandy Bridge 64-bit OS. We obtained a performance comparable with that Intel MKL.  

We optimized level 3 BLAS performance on the [ICT Loongson-3A](http://en.wikipedia.org/wiki/Loongson) CPU. It outperformed GotoBLAS by 135% in a single thread and 120% in 4 threads.

We fixed some GotoBLAS bugs including a SEGFAULT bug on the new Linux kernel, MingW32/64 bugs, and a ztrmm computing error bug on Intel Nehalem.

We also added some minor features, e.g. supporting "make install", compiling without LAPACK and upgrading the LAPACK version to 3.4.2.

You can find the full list of modifications in Changelog.txt.

+ **What's the plan for Intel Sandy Bridge and AMD Bulldozer?** 

We already completed the BLAS3 tuning of Sandy Bridge on x86-64 OS. So far, we don't have plans for AMD Interlagos/Bulldozer because we don't have an AMD Interlagos/Bulldozer platform. 

+ **How about the level 3 BLAS performance on Intel Sandy Bridge?** 

We obtained a performance comparable with Intel MKL that actually outperformed Intel MKL in some cases.
Here is the result of the DGEMM subroutine's performance on Intel Core i5-2500K Windows 7 SP1 64-bit:
![Single Thread DGEMM Performance on Intel Desktop Sandy Bridge](http://xianyi.github.com/OpenBLAS/dgemm_snb_1thread.png)

+ **How can I report a bug?** 

Please file an issue at this [issue page](https://github.com/xianyi/OpenBLAS/issues) or send mail to the [OpenBLAS mailing list](http://list.rdcps.ac.cn/mailman/listinfo/openblas).

Please provide the following information: CPU, OS, compiler, and OpenBLAS compiling flags (Makefile.rule). In addition, please describe how to reproduce this bug.


### OS and Compiler

+ **How can I call an OpenBLAS function in Microsoft Visual Studio?** 

Please read [this page](How-to-use-OpenBLAS-in-Microsoft-Visual-Studio).

+ **How can I use CBLAS without C99 complex number support (e.g. in Visual Studio)?**

Zaheer has fixed this bug. You can now use the structure instead of C99 complex numbers. Please read [this issue page](http://github.com/xianyi/OpenBLAS/issues/95) for details.

+ **I get a SEGFAULT with multi-threading on Linux. What's wrong?**

This may be related to a bug in the Linux kernel 2.6.32 (?). Try applying the patch segaults.patch to disable mbind using

     patch < segfaults.patch

and see if the crashes persist. Note that this patch will lead to many compiler warnings.

+ **When I make the library, there is no such instruction: `xgetbv' error. What's wrong?**

Please use GCC 4.4 and later version. This version supports xgetbv instruction. If you use the library for Sandy Bridge with AVX instructions, you should use GCC 4.6 and later version.

On Mac OS X, please use Clang 3.1 and later version. For example, make CC=clang

For the compatibility with old compilers (GCC < 4.4), you can enable NO_AVX flag. For example, make NO_AVX=1
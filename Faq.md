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

OpenBLAS is an open source BLAS library forked from GotoBLAS2-1.13 BSD version. Becasue Mr.Kazushige Goto left TACC, GotoBLAS is not an active project. Thus, we created this project to continue developing OpenBLAS/GotoBLAS.

+ **What's the difference between OpenBLAS and GotoBLAS?** 

We optimized level 3 BLAS performance on [ICT Loongson-3A](http://en.wikipedia.org/wiki/Loongson) CPU. It outperformed GotoBLAS by 135% in single thread and 120% in 4 threads.

We fixed some bugs of GotoBLAS including SEGFAULT bug on new Linux kernel, MingW32/64 bugs, ztrmm computing error bug on Intel Nehalem.
We added some minor features, e.g. supporting "make install", compiling without LAPACK and upgrading LAPACK version into 3.4.1.

You can find the total modifications in Changelog.txt.

+ **What's the plan about Intel Sandybridge and AMD Bulldozer?** 

We focus on optimizing BLAS3 on Intel SandyBridge. In our preliminary test, we obtained the comparable DGEMM perfomrance. We plans to achieve optimized double precision BLAS 3 in 2012 Q2. We may complete BLAS3 tuning in second half year of 2012. So far, we don't have the plan about AMD Interlagos/Bulldozer. 

+ **How could I report a bug?** 

Please file an issue in this [issue page](https://github.com/xianyi/OpenBLAS/issues) or send a mail to [OpenBLAS mailing list](http://list.rdcps.ac.cn/mailman/listinfo/openblas).

Please provide the information as following, CPU, OS, Compiler, OpenBLAS compiling flags(Makefile.rule). Meanwhile, please describe how to reproduce this bug.


### OS and Compiler

+ **How could I call an OpenBLAS function in Microsoft Visual Studio?** 

Please read [this page](How-to-use-OpenBLAS-in-Microsoft-Visual-Studio).

+ **How could I use CBLAS without C99 complex number support (e.g. Visual Studio)**

Zaheer has fixed this bug. Now you can use the structure instead of C99 complex number. Please read [this issue page](http://github.com/xianyi/OpenBLAS/issues/95) for the details.

+ **I have SEGFAULT with multi-threading on Linux. What's wrong?**

This may be related to a bug in the Linux kernel 2.6.32 (?). Try applying the patch segaults.patch to disable mbind using

     patch < segfaults.patch

and see if the crashes persist. Note that this patch will lead to many compiler warnings.
## Quick Installation

### Linux

Just type `make` to compile the library.

Note
* OpenBLAS doesn't support g77. Please use gfortran or other Fortran compilers. e.g. `make FC=gfortran`.

### Windows

In order to build OpenBLAS on Windows you will need:
* MSYS (a collection of Unix tools).  We recommend this distribution: http://sourceforge.net/projects/mingwbuilds/files/external-binary-packages/
* MinGW-w64 (GCC for Windows).  Either of these work well: (1) [mingw-builds](http://sourceforge.net/projects/mingwbuilds/) or (2) rubenvb's Personal Builds: [32-bit](http://sourceforge.net/projects/mingw-w64/files/Toolchains%20targetting%20Win32/Personal%20Builds/rubenvb/
) or [64-bit](http://sourceforge.net/projects/mingw-w64/files/Toolchains%20targetting%20Win64/Personal%20Builds/rubenvb/
).

Simply download, unzip, add to the PATH environment variable and follow the usual instructions [here](https://github.com/xianyi/OpenBLAS#installation).

Note: don't be alarmed if you see the `lib` command fail.  This is optional and only needed if you would like to dynamically link OpenBLAS from within Visual Studio.  For further details see [this page](https://github.com/xianyi/OpenBLAS/wiki/How-to-use-OpenBLAS-in-Microsoft-Visual-Studio).

### Mac OSX

If your CPU is Sandy Bridge, please use Clang version 3.1 and above. The Clang 3.0 will generate the wrong AVX binary code of OpenBLAS.

### FreeBSD

You will need to install the following tools from the FreeBSD ports tree:
* lang/gcc [1]
* lang/perl5.12
* ftp/curl
* devel/gmake
* devel/patch

To compile run the command:

    $ gmake CC=gcc46 FC=gfortran46

Note that you need to build with GNU make and manually specify the compiler, otherwhise gcc 4.2 from the base system would be used.

[1]: [Removal of Fortran from the FreeBSD base system](http://www.bsdunix.ch/serendipity/index.php?/archives/345-Removal-of-Fortran-from-the-FreeBSD-base-system.html)
On Windows it is currently (as of v0.1.1) only possible to build OpenBLAS with MinGW.  The resulting library can be used from Visual Studio, however it is only possible to link dynamically.  This configuration has not been thoroughly tested and should be considered experimental.

### Incompatible x86 calling conventions

Due to incompatibilities between the calling conventions of MinGW and Visual Studio you will need to make the following modifications (**32-bit only**):

1. Use the newer GCC 4.7.0. The older GCC (<4.7.0) is ABI incompatibility for returning aggregate structures larger than 8 bytes with MSVC. 

1. Force the use of G77 calling conventions:
```
--- a/Makefile.system
+++ b/Makefile.system
@@ -382,7 +382,7 @@
 endif

 ifeq ($(F_COMPILER), GFORTRAN)
-CCOMMON_OPT += -DF_INTERFACE_GFORT
+CCOMMON_OPT += -DF_INTERFACE_G77
 FCOMMON_OPT += -Wall
 EXTRALIB += -lgfortran
 ifdef NO_BINARY_MODE
```

1. Ensure correct stack alignment
```
--- a/Makefile.rule
+++ b/Makefile.rule
@@ -118,6 +118,9 @@ else
 COMMON_OPT += -O2
 endif

+# Stack alignment: compatibility with Visual Studio
+COMMON_OPT += -mincoming-stack-boundary=2
+
 # Profiling flags
 COMMON_PROF = -pg
```

Further details on why this is necessary are listed here: http://list.rdcps.ac.cn/pipermail/openblas/2012-May/000082.html

### Build OpenBLAS on Windows OS

1. Install MinGW (GCC) compiler suite, 32-bit http://www.mingw.org/ or 64-bit http://mingw-w64.sourceforge.net/ . In addition, please install msys in MinGW.
1. Build OpenBLAS in msys shell. Usually, just type "make". Then, OpenBLAS will detect the compiler and CPU automatically. 
1. After building completion, OpenBLAS will generate the static library "libopenblas.lib" and shared dll library "libopenblas.dll" in the folder. You can type "make PREFIX=/your/installation/path install " to install the library.
1. You can use the static library with MinGW compiler. However, you cannot call the static library in MS Visual Studio. Meanwhile, because of lacking the import library, you cannot use the dll library in MS Visual Studio either.

### Generate import library

1. It requires the `lib.exe` tool in MS Visual Studio. 
1. `cd OPENBLAS_TOP_DIR/exports`
1. For 32-bit, run `lib /machine:i386 /def:libopenblas.def`. For 64-bit, run `lib /machine:X64 /def:libopenblas.def`.
1. Then, it will generate the import library "libopenblas.lib" and the export library "libopenblas.exp" in OPENBLAS_TOP_DIR/exports folder. Although the import library has the same name with the static library, they are totally different.

### Use OpenBLAS dll libray in Visual Studio
1. You can copy the import library "OPENBLAS_TOP_DIR/exports/libopenblas.lib" and dll library "libopenblas.dll" into the same folder.
1. Please follow the document about using third party dll library in MS Visual Studio 2008 or 2010. 

**Notice. If you need CBLAS, you should include cblas.h in /your/installation/path/include on Visual Studio.  Please read [this page](http://github.com/xianyi/OpenBLAS/issues/95).**
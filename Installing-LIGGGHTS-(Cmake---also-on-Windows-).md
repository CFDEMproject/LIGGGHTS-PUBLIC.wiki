This page contains inputs from [LIGGGHTS-PUBLIC fork of ParticulateFlow](https://github.com/ParticulateFlow/LIGGGHTS-PUBLIC).

The great advantage of the portable C++code allows to compile LIGGGHTS not only on the main development platforms Ubuntu and Fedora Linux, but also on Wondows. Here's how you do it with Cmake and Visual Studio.

**Table of Contents:**

* [Prerequisites](#prerequisites)
* [Installation](#installation)
  * [CMake Compilation](#cmake-compilation)
  * [Classic Compilation (discouraged)](#classic-compilation)
* [Using Binaries created with CMake](#using-cmake-binaries)
  
----------------------------------------------------------------------

<a name="prerequisites"></a>

## Prerequisites

* A C++11 and OpenMP >= 3 compliant compiler (e.g. GCC 4.8)

For Windows:
* Visual Studio (tested with VS 2015)
* for parallel computation [MS MPI](https://msdn.microsoft.com/en-us/library/bb524831%28v=vs.85%29.aspx)
* [Cygwin](https://www.cygwin.com/) with GIT and CMAKE package
* Any git tool, e.g. [git-for-windows](https://git-for-windows.github.io/)
    * Take care that you checkout **as-is** and push **unix-style**.
	  The shell-scripts that are necessary for compilation work only with unix-style line endings!

<a name="installation"></a>

## Installation

There are two ways of compiling this LIGGGHTS version. The classic method of using a
customized Makefile and a newer (recommended) way of using CMake.

<a name="cmake-compilation"></a>

### CMake Compilation
The benefit of using CMake is that it works on more platforms and it can automatically
detect the paths of required libraries. E.g. on Linux it will find the VTK library if
it is installed:

1. Configure using CMake (in the terminal or cygwin)

	```bash
	mkdir src-build
  cd src-build
  cmake ../src
	```

#### Windows

2. Compile using Visual Studio

    Open the visual studio file that was generated in your build directory (src-build).
	Change the build to RELEASE and build the whole project map. This will generate the 
	executable `liggghts.exe` in your build directory.

#### Linux

2. Compile using Make

	Serial compilation:
	```bash
	make
	```

	Parallel compilation (e.g. 4 processes):
	```bash
	make -j 4
	```
	
	Note that unlike the LIGGGHTS-PUBLIC fork of ParticulateFlow, this will create
	again one big binary file `liggghts`, because the required code change for Windows would be to big (annoying ;) ) .
	
3. Installation (optional)

	To install the generated LIGGGHTS binary to a specific location,
	an installation prefix can be defined during CMake configuration. E.g.

	```bash
	cmake ../src -DCMAKE_INSTALL_PREFIX=/opt/liggghts/
	```
	Using this configuration, compile using make and install to the target location using

	```bash
	make install
	```

<a name="classic-compilation"></a>

### Classic Compilation (discouraged - Linux only)

The classic LIGGGHTS Makefile "ubuntu" still works to compile LIGGGHTS.
This will create one large binary called `lmp_ubuntu`. Before compilation
the file `MAKE/Makefile.ubuntu` has to be edited manually to correct any library
installation paths.

```bash
cd src
make ubuntu
```
----------------------------------------------------------------------

Core developer and main author of LIGGGHTS®:
Christoph Kloss, christoph.kloss@dcs-computing.com
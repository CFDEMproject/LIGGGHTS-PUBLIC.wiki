One of the main benefits of LIGGGHTS and LAMMPS, apart from being open source, is its portable C++ code. The main development platform for LIGGGHTS are Ubuntu und Fedora Linux distributions. But every now and then someone asks for a Windows version. Here's how you do it in Cygwin.

## Prerequisites:

### Cygwin
1. Download the setup binary from [www.cygwin.com](http://www.cygwin.com). Depending on your system, choose between a 32bit and 64bit setup.
2. During installation, use the search box to narrow down the package list and select the following   packages by clicking on them (Skip should change to a version number).
 * make
 * gcc
 * gcc-core
 * gcc-g++
 * git

### MPI
Running LIGGGHTS with MPI parallelization requires an installed MPI implementation. Widely used versions are OpenMPI (www.openmpi.org) and MPICH (www.mpich.org).

#### OpenMPI (Optional)
**12.6.2014: This cygwin package seems to be currently broken. Compile and use MPICH instead!**

During installation of cygwin you need to add these extra packages:
 * openmpi
 * libopenmpi
 * libopenmpi-devel

#### MPICH (optional, compiled from source)
1. Download the latest stable release tarball from http://www.mpich.org/downloads/ and copy it into your home folder (e.g. /cygdrive/c/cygwin64/home/_USERNAME_/ )
2. Open a cygwin terminal and untar the source code in your home directory

   ```bash
   $ tar xvzf mpich-3.1.1.tar.gz
   ```
3. Compile MPICH (here it will be installed in /opt/mpich/3.1.1)

   ```bash
   $ cd mpich-3.1.1
   $ ./configure --prefix=/opt/mpich/3.1.1 --disable-fortran
   $ make
   $ make install
   ```
4. Add the following environment variable to your ~/.bashrc

   ```bash
   export PATH=/opt/mpich/3.1.1/bin:$PATH
   ```

## Installing LIGGGHTS by compiling the source code
1. Open up a Cygwin Terminal
2. Change to directory of your choice to download the source. Here we will assume you want to download the source code to your Documents folder.
    ```bash
    $ cd  ~/Documents
    ```

3. Download the LIGGGHTS source code by cloning the GIT repository:
    ```bash
    $ git clone git://github.com/CFDEMproject/LIGGGHTS-PUBLIC.git liggghts
    ```
or
    ```bash
    $ git clone https://github.com/CFDEMproject/LIGGGHTS-PUBLIC.git liggghts
    ```

4. Move to the newly created liggghts folder
    ```bash
    $ cd liggghts/
    ```
Inside this folder you should find several subdirectories:
    ```bash
    $ ls
    LICENSE		cMake		examples	python
    README		couple		lib		src
    bench		doc		potentials	tools
    ```
     

### Building a serial version (no MPI)
1. Go to the src directory
    ```bash
    $ cd src
    ```

2. Build the MPI placeholder library
    ```bash
    $ cd stubs
    $ make
    $ cd ..
    ```

3. Build the serial LIGGGHTS executable
    ```bash
    $ make serial
    ```

4. After compilation finishes run the generated lmp_serial exectuable to run LIGGGHTS:
    ```bash
    $ ./lmp_serial
    ```

5. To execute liggghts from any location you need to tell your shell where to find it. For bash this is done by adding a alias.
    ```bash
    $ echo 'alias liggghts=/destination/to/liggghts/src/folder/lmp_serial' >> ~/.bashrc
    ```
    So in our case here it would be:
    ```bash
    $ echo 'alias liggghts=/home/USERNAME/Documents/liggghts/src/lmp_serial' >> ~/.bashrc
    ```
    Note that USERNAME should be replaced with your user.

These changes will take effect after opening a new terminal.

### Building a MPI version
1. Go to the src directory
    ```bash
    $ cd src
    ```

2. Build the MPI-enabled LIGGGHTS executable
    ```bash
    $ make fedora
    ```

3. After compilation finishes run the generated lmp_fedora exectuable to run LIGGGHTS:
    ```bash
    $ ./lmp_fedora
    ```

4. To execute `liggghts` from any location you need to tell your shell where to find it. For bash this is done by adding a alias.
    ```bash
    $ echo 'alias liggghts=/destination/to/liggghts/src/folder/lmp_fedora' >> ~/.bashrc
    ```
    So in our case here it would be:
    ```bash
    $ echo 'alias liggghts=/home/USERNAME/Documents/liggghts/src/lmp_fedora' >> ~/.bashrc
    ```
    Note that USERNAME should be replaced with your user. 

These changes will take effect after opening a new terminal.

## Troubleshooting
If you encounter any `INT64_MAX` not declared errors, such as:
```
g++ -O  -DLAMMPS_GZIP  -I../STUBS    -c ../replicate.cpp
In file included from ../pointers.h:24:0,
                 from ../replicate.h:23,
                 from ../replicate.cpp:16:
../replicate.cpp: In member function ‘void LAMMPS_NS::Replicate::command(int, char**)’:
../lmptype.h:83:19: error: ‘INT64_MAX’ was not declared in this scope
 #define MAXBIGINT INT64_MAX
                   ^
../replicate.cpp:141:50: note: in expansion of macro ‘MAXBIGINT’
   if (nrep*old->natoms < 0 || nrep*old->natoms > MAXBIGINT ||
                                                  ^
Makefile:100: recipe for target 'replicate.o' failed
make[1]: *** [replicate.o] Error 1
make[1]: Leaving directory '/home/Richard/liggghts/src/Obj_serial'
Makefile:77: recipe for target 'serial' failed
make: *** [serial] Error 2
```
add the following line as **first** include in the affected files:
```c++
#include "lmptype.h"
```
Currently `update.cpp`, `run.cpp`, `output.cpp`, `replicate.cpp`, `create_atoms.cpp` must be modified manually.
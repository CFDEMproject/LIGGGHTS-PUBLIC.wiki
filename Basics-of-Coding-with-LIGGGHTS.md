# Notice
This text if based on [this page](https://sites.google.com/site/scienceuprising/code-packages/lammps/a-dissection-of-lammps-classes)

# Introduction

LAMMPS & LIGGGHTS developers have only the LAMMPS developer's [guide](https://github.com/CFDEMproject/LIGGGHTS-PUBLIC/blob/master/doc/Developer.pdf) to help them. This is a great bird's eye view of the code, but the user will probably still have difficulty understanding the guts and
bowels of each LAMMPS/LIGGGHTS class. 
This page aims to explain the key C/C++ classes used by LIGGGHTS. 

Good additional sources to complete the developers' understanding of LIGGGHTS: 
- docs/Section_modify.html (open it in a web browser), 
- a pdf by [Steve Plimpton](https://docs.google.com/viewer?a=v&pid=sites&srcid=ZGVmYXVsdGRvbWFpbnxzY2llbmNldXByaXNpbmd8Z3g6NTlhYmM2MTEzYjA5ZDEzZQ)
- The blog article of [Lykov](http://kirilllykov.github.io/blog/2012/10/13/writing-fixes-for-lammps)

This guide is based on a LAMMPS version as of 27 October 2011 or 2 Feb 2013. Later versions of LAMMPS
contains some differences, but this guide still stands. 

# Prerequisite C++ Knowledge
It is generally recommended to start with some C++ tutorials before digging into LIGGGHTS source code. This [page] (http://www.cplusplus.com/doc/tutorial/) provides a nice set of tutorials and references.

## Splitting of code into *.h and *.cpp files

LAMMPS respects the normal C++ coding etiquette.  The .h files are header files which contain the 'prototype' of the class but contains no code regarding the implementations of methods of that class.  The means a user can get a quick idea of what a class does in the .h file (given that the method names are sufficiently meaningful) and the implementation code is 'encapsulated' from the user.

Look, for example, in lammps.h and lammps.cpp.  The lammps.cpp must `#include "lammps.h"` so it has the prototype of the `lammps` class available.  Also within the lammps.cpp file contains the implementation of each of the method of the lammps class.  The scoping rules of C++ using the syntax:

```c++
CLASS_NAME::METHOD_NAME(ARG1, ARG2...)
```

In case `METHOD_NAME = CLASS_NAME` then that method is the constructor!  If `METHOD_NAME = ~CLASS_NAME` then that is the destructor.  e.g. the first method implemented in lammps.cpp: is the constructor:

```c++
LAMMPS::LAMMPS(int narg, char **arg, MPI_Comm communicator) 
{ 
    IMPLEMENTATION_CODE_HERE...
};
```

At the top of .h files are compiler directives e.g.:

```c++
#ifndef LMP_LAMMPS_H
#define LMP_LAMMPS_H
```

followed at the end of the file by:

```c++
#endif
```

All these do is prevent the users from #including the same header files more than once.  All the classes labelled red in figure 1 of here inherits from the `Pointers` parent class.  For example, in Pair.h:

```c++
class Pair : protected Pointers {
   // CODE_HERE
}
```

##Inheritance, bases classes and virtual functions/methods
The syntax is as follows for declaring a new class 'CHILD' that inherits from 'PARENT':

```c++
class CHILD : PARENT {
    // Public and Private Methods and Members in here.
};
```

LIGGGHTS uses the concept of `virtual` functions in the base classes to ensure the user implements these methods.  The best way to understand this is with an example.  Consider the Base class `Pair`, the associated source files are `pair.h` and `pair.cpp`.  Inside `pair.h` within the class prototype is the declaration at about line 90:

```c++
virtual void compute(int, int) = 0;
```

Note the `virtual` keyword and that it ends `=0`, these are hallmarks of a virtual function.  Now, the `=0` should not be taken for it's literal meaning - a function ('compute' in this case) cannot be set 'equal zero' (a variable, can, however), this is C++'s way of defining a virtual function.  Any child class of the base class `Pair` MUST implement a `compute()` method - the compiler will complain if this isn't done and for good reason - it is probable that elsewhere in the code a `Pair` child class instance will have it's `compute()` method called, and if it isn't implemented then the code won't compile anyway.  It makes intuitive sense that every child class of `Pair` should have a `compute()` method.  Please note, virtual methods are defined in the .h file - the corresponding .cpp file will contain nothing regarding the virtual function.

##Pointers
LIGGGHTS works a lot with pointers. Be sure you understand this concept, [here is a funny video about pointers](https://www.youtube.com/watch?v=f-pJlnpkLp0) 

##MPI (e.g., OpenMPI)
It is important to understand the principle behind the message passing interface (MPI), because all the LIGGGHTS code is fully parallel. 
This is a short [tutorial on MPI](http://lam.fries.net/tutorials/one-step/ezstart.php).

If your main() is defined as follows:  

```c++
int main (int argc, char **argv)
```

`argc` is an integer containing the number of command line arguments and `**argv` is an array containing the arguments.

If you forget everything about MPI's remember this:
"Everything between `MPI_Init()` and `MPI_Finalize()` are performed on separate processor, where the 'mpirun -np X' wrapper determined the number of processors."

Incredibly, LAMMPS' 'main.cpp' is the shortest sources file I've seen being a mere 40 lines long and it contains the `MPI_Init()` and `MPI_Finalize()` calls, below is a slimmed-down version of main.cpp:

        
```c++
#include "mpi.h"

int main(int argc, char **argv)
{
     MPI_Init(&argc,&argv);

     LAMMPS *lammps = new LAMMPS(argc,argv,MPI_COMM_WORLD);
     lammps->input->file();
     delete lammps;

     MPI_Finalize();
}
```

So we clearly see that all functional code is in fact sandwiched between `MPI_Init(&argc,&argv)` and `MPI_Finalize()`.  This means the instance of the LAMMPS' class above is performed on all processors.  `MPI_COMM_WORLD` is of type `MPI_Comm` as can be seen in the constructor of the LAMMPS class (in lammps.cpp):
        
```c++
LAMMPS::LAMMPS(int narg, char **arg, MPI_Comm communicator)
```

The instance of `MPI_Comm` called `communicator` is then passed to an instance of the 'Universe' class called `universe` (again in lammps.cpp):

```c++
universe = new Universe(this,communicator);
```

Within the `Universe` class the pointers `me` and `nprocs` are given the values corresponding to the current processor's rank and the total number of processors respectively (in universe.cpp):

```c++
uworld = communicator;
MPI_Comm_rank(uworld,&me);
MPI_Comm_size(uworld,&nprocs);
```

MPI code is scattered all over LAMMPS and I endeavour to explain certain nuggets within the context of the following sections.  For example, `MPI_Allreduce()` is described in the section 'The Compute Class'.  Other important MPI commands are:  `MPI_Bcast()`, `MPI_Scatter()`, `MPI_Gather()`.  It is also helpful to understand `MPI_Datatype`.  There really isn't much to coding with MPI as long as you remember it is just away to pass information between the processors.
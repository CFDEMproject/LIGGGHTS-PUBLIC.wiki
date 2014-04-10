# Notice
This text if based on https://sites.google.com/site/scienceuprising/code-packages/lammps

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

Look, for example, in lammps.h and lammps.cpp.  The lammps.cpp must '#include "lammps.h"' so it has the prototype of the 'lammps' class available.  Also within the lammps.cpp file contains the implementation of each of the method of the lammps class.  The scoping rules of C++ using the syntax:

`CLASS_NAME::METHOD_NAME(ARG1, ARG2...)`

In case `METHOD_NAME = CLASS_NAME` then that method is the constructor!  If `METHOD_NAME = ~CLASS_NAME` then that is the destructor.  e.g. the first method implemented in lammps.cpp: is the constructor:

`LAMMPS::LAMMPS(int narg, char **arg, MPI_Comm communicator) 
{ 
    IMPLEMENTATION_CODE_HERE...
};
`


At the top of .h files are compiler directives e.g.:

`#ifndef LMP_LAMMPS_H`
`#define LMP_LAMMPS_H`

followed at the end of the file by:

`#endif`

All these do is prevent the users from #including the same header files more than once.  All the classes labelled red in figure 1 of here inherits from the 'Pointers' parent class.  For example, in Pair.h:

`class Pair : protected Pointers {
   \\CODE_HERE
}`

##Inheritance, bases classes and virtual functions/methods
The syntax is as follows for declaring a new class 'CHILD' that inherits from 'PARENT':

`class CHILD : PARENT {
    \\Public and Private Methods and Members in here.
};`

LIGGGHTS uses the concept of 'virtual' functions in the base classes to ensure the user implements these methods.  The best way to understand this is with an example.  Consider the Base class 'Pair', the associated source files are 'pair.h' and 'pair.cpp'.  Inside 'pair.h' within the class prototype is the declaration at about line 90:

`virtual void compute(int, int) = 0;`

Note the 'virtual' keyword and that it ends '=0', these are hallmarks of a virtual function.  Now, the '=0' should not be taken for it's literal meaning - a function ('compute' in this case) cannot be set 'equal zero' (a variable, can, however), this is C++'s way of defining a virtual function.  Any child class of the base class 'Pair' MUST implement a compute() method - the compiler will complain if this isn't done and for good reason - it is probable that elsewhere in the code a Pair child class instance will have it's compute() method called, and if it isn't implemented then the code won't compile anyway.  It makes intuitive sense that every child class of 'Pair' should have a compute() method.  Please note, virtual methods are defined in the .h file - the corresponding .cpp file will contain nothing regarding the virtual function.

##MPI (e.g., OpenMPI)
It is important to understand the principle behind the message passing interface (MPI), because all the LIGGGHTS code is fully parallel. 
This is a short [tutorial on MPI](http://lam.fries.net/tutorials/one-step/ezstart.php).
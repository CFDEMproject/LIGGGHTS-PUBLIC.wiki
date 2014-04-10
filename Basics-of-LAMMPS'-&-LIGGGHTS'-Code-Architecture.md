(this text if based on https://sites.google.com/site/scienceuprising/code-packages/lammps)

LAMMPS & LIGGGHTS developers have only the LAMMPS developer's [guide](https://github.com/CFDEMproject/LIGGGHTS-PUBLIC/blob/master/doc/Developer.pdf) to help them. This is a great bird's eye view of the code, but the user will probably still have difficulty understanding the guts and
bowels of each LAMMPS/LIGGGHTS class. 
This page aims to explain the key C/C++ classes used by LIGGGHTS. 

Good additional sources to complete the developers' understanding of LIGGGHTS: 
- docs/Section_modify.html (open it in a web browser), 
- a pdf by [Steve Plimpton](https://docs.google.com/viewer?a=v&pid=sites&srcid=ZGVmYXVsdGRvbWFpbnxzY2llbmNldXByaXNpbmd8Z3g6NTlhYmM2MTEzYjA5ZDEzZQ)
- The blog article of [Lykov](http://kirilllykov.github.io/blog/2012/10/13/writing-fixes-for-lammps)

This guide is based on a LAMMPS version as of 27 October 2011 or 2 Feb 2013. Later versions of LAMMPS
contains some differences, but this guide still stands. 
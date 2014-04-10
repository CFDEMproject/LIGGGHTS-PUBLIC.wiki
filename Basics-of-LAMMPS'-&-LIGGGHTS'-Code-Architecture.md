Often, new hackers of LAMMPS have only the LAMMPS developer's guide to help them (can be found here). This
a great bird's eye view of the code, but the user will probably still have difficulty understanding the guts and
bowels of each LAMMPS class, most probably due to a lack of familiarity with the development of large C++
codes. The page aims to address this problem. I hope that by the end of this page, the persevering reader can
read LAMMPS code confidently and know how to add their own derived classes.
Good additional sources: docs/Section_modify.html (open it in a web browser), a pdf by Steve Plimpton
(attached) at bottom of page. The blog article of Lykov .
This guide is based on a LAMMPS version as of 27 October 2011 or 2 Feb 2013. Later versions of LAMMPS
contains some differences, but this guide still stands. I will highlight the differences within the body of the guide.
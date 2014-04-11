## Prerequisites:

### GCC and git
1. Open a terminal (Unity shortcut: Ctrl+Alt+T)
2. Install the following packages through apt-get
        
        $ sudo apt-get install build-essential git

### OpenMPI (Optional)
Running LIGGGHTS with MPI parallelization requires an installed MPI implementation. Install the following packages through apt-get:

        $ sudo apt-get install openmpi-common openmpi-bin libopenmpi-dev

## Installing LIGGGHTS by compiling the source code
1. Open up a Terminal
2. Change to directory of your choice to download the source. Here we will assume you want to download the source code to your Documents folder.

        $ cd  ~/Documents

3. Download the LIGGGHTS source code by cloning the GIT repository:

        $ git clone git://github.com/CFDEMproject/LIGGGHTS-PUBLIC.git liggghts
or

        $ git clone https://github.com/CFDEMproject/LIGGGHTS-PUBLIC.git liggghts

4. Move to the newly created liggghts folder

        $ cd liggghts/
Inside this folder you should find several subdirectories:

        $ ls
        LICENSE		cMake		examples	python
        README		couple		lib		src
        bench		doc		potentials	tools
     

### Building a serial version (no MPI)
1. Go to the src directory

        $ cd src

2. Build the MPI placeholder library

        $ cd stubs
        $ make
        $ cd ..

3. Build the serial LIGGGHTS executable

        $ make serial

4. After compilation finishes run the generated lmp_serial exectuable to run LIGGGHTS:

        $ ./lmp_serial

5. To execute liggghts from any location you need to tell your shell where to find it. For bash this is done by adding a alias.

        $ echo 'alias liggghts=/destination/to/liggghts/src/folder/lmp_serial' >> ~/.bash_aliases
These changes will take effect after opening a new terminal.

### Building a MPI version
1. Go to the src directory

        $ cd src

2. Build the MPI-enabled LIGGGHTS executable

        $ make fedora

3. After compilation finishes run the generated lmp_fedora exectuable to run LIGGGHTS:

        $ ./lmp_fedora

4. To execute liggghts from any location you need to tell your shell where to find it. For bash this is done by adding a alias.

        $ echo 'alias liggghts=/destination/to/liggghts/src/folder/lmp_fedora' >> ~/.bash_aliases
These changes will take effect after opening a new terminal.
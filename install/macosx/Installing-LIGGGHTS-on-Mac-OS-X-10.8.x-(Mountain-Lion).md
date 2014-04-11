## Prerequisites:

### XCode
1. Install Xcode from the Mac App Store
![AppStore](install/macosx/images/AppStore.png)
2. Open Xcode. Once you see the Welcome to Xcode Screen open the Xcode Preferences (Menu: Xcode-> Preferences)
![Preferences](install/macosx/images/Preferences.png)
3. Go to the Downloads Tab and install the Command Line Tools
![CLITools](install/macosx/images/PreferencesDialog.png)

### OpenMPI (Optional)
Running LIGGGHTS with MPI parallelization requires an installed MPI implementation. This guide describes how to install OpenMPI by source.

1. Download the lastest source code package from http://www.open-mpi.org/ (as of writing this, the current stable release is 1.6.4)
2. Open a terminal and go to the directory where you downloaded the source package
3. Extract the package with the following command:

        $ tar zxvf openmpi-1.6.4.tar.gz
or

        $ tar xvf openmpi-1.6.4.tar
if your Browser already unzipped the file for you.

4. Move inside the extracted folder

        $ cd openmpi-1.6.4

5. Configure OpenMPI

        $ ./configure --prefix=/usr/local

6. Build OpenMPI

        $ make all

7. Install the compiled package to /usr/local

        $ sudo make install

8. Add OpenMPI exectuables to your path by executing the following command:

        $ echo 'export PATH=/usr/local/bin:$PATH' >> ~/.bashrc
It will append the text line to the .bashrc file in your home directory. The changes will take effect after opening a new terminal.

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

        $ echo 'alias liggghts=/destination/to/liggghts/src/folder/lmp_serial' >> ~/.bashrc
These changes will take effect after opening a new terminal.

### Building a MPI version
1. Go to the src directory

        $ cd src

2. Build the MPI-enabled LIGGGHTS executable

        $ make fedora

3. After compilation finishes run the generated lmp_fedora exectuable to run LIGGGHTS:

        $ ./lmp_fedora

4. To execute liggghts from any location you need to tell your shell where to find it. For bash this is done by adding a alias.

        $ echo 'alias liggghts=/destination/to/liggghts/src/folder/lmp_fedora' >> ~/.bashrc
These changes will take effect after opening a new terminal.

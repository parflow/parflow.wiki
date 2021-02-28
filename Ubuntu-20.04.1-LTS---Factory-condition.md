# A ParFlow Installation Guide
# Ubuntu 20.04.1 LTS   Factory condition

February 28, 2021

By Nick Engdahl


*This is a step-by-step guide for installing ParFlow and its supporting libraries on Ubuntu 20.04.1 LTS. The installation is for a completely new computer or OS installation without any of the required programs, compilers, or libraries already installed.*


## Overview
After much neglect of linux, this installation guide covers the installation of Parflow and it's required supporting software on Ubuntu 20.04.1 LTS. It's been tested in Parallels Desktop and on native hardware with identical results and syntax on both. As always, we have to assume a basic level of computational knowledge (i.e. command line). The steps we'll be following are:
1. [Setup the environment and compilers](#10---Setting-up-the-environment)
2. [Install the CMake package](#20---CMake-setup)
3. [Install OpenMPI](#30---OpenMPI-installation)
4. [Install Hypre library](#40---Installing-the-Hypre-library)
5. [Install Silo library](#50---Installing-the-Silo-library)
6. [Install ParFlow](#60---Installing-and-testing-ParFlow)

Commands entered at the command line are prefaced with a '> ' and everything after can be copied and pasted. Sometimes double hyphens and quotes don't copy/paste well so you may need to go back a correct those. *Note that you must have admin privileges on your system to do this because we need to use "sudo" to install some packages.* 

## 1.0 - Setting up the environment 
By default Ubuntu doesn't have all the required programs/libraries we need so we need to make sure those get setup first. Also, we use some environment variables in the ParFlow install so we'll go ahead and set those now too. 

### Installing many necessary things
The first thing we need to do is install a fortran compiler; a C/C++ compiler is already bundled with Ubuntu so we don't need to mess with it. The simplest way to do this is
```
>  sudo apt install gfortran
```
verify that the compiler is working with
```
> gfortran -v
Using built-in specs.
COLLECT_GCC=gfortran
...
```
with several more lines following that with the specifics. If you don't see that something went wrong.

The remainder of what we need are a text editor (we're going to use vim), the git command interface, and the TCL scripting language with developer extensions. The commands for those are:
```
> sudo apt install vim
> sudo apt install gfortran
> sudo apt install git 
> sudo apt install tcl
> sudo apt install tcl8.6-dev
```
If anything goes wrong you'll need to troubleshoot and get that resolved before moving on but Ubuntu is usually pretty good about installing those for us.

### Defining the environment variables
We'll use a handful of shortcuts in this installation so we need to add a few lines to the shell so these are defined automatically. Depending on how you login these might go in your `.bash_profile` but I'm adding them to the *bottom* of my `.bashrc` using vim. 
Add the following lines:
```
export HYPRE_DIR=~/PFTree/hypre
export SILO_DIR=~/PFTree/silo
export PARFLOW_DIR=~/PFTree/parflow
export MPI_DIR=~/PFTree/OMPI-4.1.0
export MPI_RUN_DIR=~/PFTree/OMPI-4.1.0/bin

export PATH=$MPI_RUN_DIR:$PATH
```
The be sure to source the file before continuing with (for example) `source .bashrc`
We'll use these later on but note that if you decide to call your specific directories by another name these definitions will need to be updated.

## 2.0 - CMake setup
CMake is used to build the ParFlow package and can be used to build some of the supporting packages. We're going to use the "bootstrap" installation script provided with CMake and you can find the latest build on the CMake downloads page here: [CMake downloads](https://cmake.org/download/)


### Build a "home" for ParFlow
Since we're installing a bunch of stuff that is associated with ParFlow it's usually nice to keep it all together, so we'll create a directiry to hold all our ParFlow things. In a terminal we'll do the following
```
> cd ~
> mkdir PFTree
> cd PFTree
```


From there we can get CMake setup with the following (update version numbers as needed)
```
> cd ~/PFTree
> wget https://github.com/Kitware/CMake/releases/download/v3.19.4/cmake-3.19.4.tar.gz
> gunzip cmake-3.19.4.tar.gz
> tar -xvf cmake-3.19.4.tar
> cd cmake-3.19.4.tar
> ./bootstrap -- -DCMAKE_USE_OPENSSL=OFF
> make
> sudo make install
````
Be particularly careful with the `./bootstrap -- -DCMAKE_USE_OPENSSL=OFF` command if you copy/paste, but that should take care of the setup

## 3.0 - OpenMPI installation
The way we're going to install OpenMPI will put it in a non-standard location. The reason for this is that we'll be able to more easily update/switch versions if necessary and this is the reason we defined `$MPI_DIR` and `$MPI_DIR_RUN` which are the locations we'll install the package and binaries to, respectively. 

### Download and install OpenMPI
You'll need to obtain the latest `Release` and you can find the list of those at [OpenMPI downloads](https://www.open-mpi.org/software/ompi/). Right now that is `openmpi-4.1.0.tar.gz` but you can update the next few lines accordingly if not. Next we'll navigate to PFTree and do the following
```
> cd ~/PFTree
> wget https://download.open-mpi.org/release/open-mpi/v4.1/openmpi-4.1.0.tar.gz
> gunzip openmpi-4.1.0.tar.gz
> tar -xvf openmpi-4.1.0.tar
> cd openmpi-4.1.0
> ./configure --prefix=$MPI_DIR
> make
> make install
```
That installation can take a long time but afterwards it can be verified with 
```
> ompi_info
                 Package: Open MPI stan.marsh@ubuntu Distribution
                Open MPI: 4.1.0
  Open MPI repo revision: v4.1.0
   Open MPI release date: Dec 18, 2020
...
```
There's likely a TON of output from that command but I'm just showing the first few (top) lines. Your output should be similar but not necessarily exactly the same.

One quick note: We are NOT installing OpenMPI in `/usr/local` on purpose so that multiple versions can co-exist. We've had some issues with incompatible versions. If you omit the `--prefix=$MPI_DIR` from the `./configure` command then the default installation path will be used instead and you also don't need the `MPI_DIR` and `MPI_RUN_DIR` environment variables.

## 4.0 - Installing the Hypre library
Hypre is a library of solvers that ParFlow uses and it lives on GitHub. The simplest way to get it is to clone the repository and install from there. The following commands show you how to do that
```
> cd ~/PFTree
> git clone https://github.com/hypre-space/hypre.git --branch master --single-branch
> cd hypre/src
> ./configure --prefix=$HYPRE_DIR 
> make
> make install
```
If for some reason the MPI version of the compiler isn't found you can change the configure line to `> ./configure --prefix=$HYPRE_DIR CC=$MPI_RUN_DIR/mpicc' but I didn't need to on wither system I tested this installation on.

## 5.0 - Installing the Silo library
SILO is sort of like a library that defines a kind of database that ParFlow has used for a long time. To check the latest version go here [SILO download](https://wci.llnl.gov/simulation/computer-codes/silo/) and click on the Downloads tab. I'm working with version 4.10.2 but if the version changed update below accordingly.
```
> cd ~/PFTree
> wget https://wci.llnl.gov/sites/wci/files/2021-01/silo-4.10.2.tgz
> gunzip silo-4.10.2.tgz
> tar -xvf silo-4.10.2.tar
> mv silo-4.10.2 silo
> cd silo
> ./configure --disable-silex
> make
> make install
```
The `mv silo-4.10.2 silo` line is strictly optional but the key is that whatever this directory ends up being called needs to match your $SILO_DIR environment variable. That means you need to either 1) change the extracted directory name as shown here, or 2) update $SILO_DIR to match your particular version.

#### A potential alternative
It may be possible that Silo doesn't feel like building with your default compiler, it didn't for me, but there's a fairly simple work around. If that happens to you, replace the last three sets of commands with the following
```
> ./configure --disable-silex CC=gfortran CXX=gfortran
> make
> make install
```

Now, the astute observer will have noticed something a bit odd about the inline "CC" and "CXX" definitions, which set the C and C++ compilers to be used. Yes, that IS `gfortran` you see there, *not gcc*. I'm cheating a bit here but it's OK. As I said, the Silo build wasn't playing nice with the default `clang` compiler and if we were to use CC=gcc that can cause some issues because `gcc` actually points to `clang` by default in MacOS; this is the reason we *installed only gfortran* earlier. However, the `gfortran` we copied is actually built with support for C and C++ programs so we can just call it and it'll switch modes when it detects that this is not fortran source code. This way we don't have to mess with updating or changing symbolic links, which is overwriting Apple's links and making it easier for strange things to happen.


## 6.0 - Installing and testing ParFlow
### Installing with CMake
CMake uses a separate build folder to "configure" everything, which is then copied to the "install" path after it all checks out. The complete set of instructions to build, install, and test are in the block below

*Note: The cmake command below is really long so be sure to scroll over and copy the whole thing if you're wisely adopting the copy/paste route*
```
> cd ~/PFTree
> git clone https://github.com/parflow/parflow.git --branch master --single-branch
> mkdir build
> cd build
> cmake ../parflow -DCMAKE_INSTALL_PREFIX=$PARFLOW_DIR -DHYPRE_ROOT=$HYPRE_DIR -DPARFLOW_AMPS_LAYER=mpi1 -DPARFLOW_AMPS_SEQUENTIAL_IO=true -DPARFLOW_ENABLE_TIMING=true -DSILO_ROOT=$SILO_DIR -DPARFLOW_HAVE_CLM=ON
> make 
> make install
```
Now, we're going to test ParFlow as the final step in the installation process. To do so, we'll use the built in test script
```
> make test
```
If MOST of those pass, you should be all set. They probably won't all pass because some might use processor topologies you don't have. For example, if one of the tests requires 8 cores and you only have 6, that one is going to fail.  


To give you a better idea, at the end of make test you'll see something like this (at the bottom):
```
97% tests passed, 7 tests failed out of 212

Total Test time (real) = 326.45 sec

The following tests FAILED:
	100 - default_single.tcl_3_3_3 (Failed)
	108 - default_richards.tcl_3_3_3 (Failed)
	151 - clm.tcl_3_3_1 (Failed)
	157 - clm.jac.tcl_3_3_1 (Failed)
	163 - clm_forc_veg.tcl_3_3_1 (Failed)
	169 - clm_varDZ.tcl_3_3_1 (Failed)
	175 - clm_slope.tcl_3_3_1 (Failed)
Errors while running CTest
```
Since this was run on an M1 chip (8 cores total; 4-high, 4-low), all the tests that require more 8 cores failed; this is completely normal behavior. If you're on a Mac with an Apple chip you can also verify that it is running natively by opening `Activity Monitor` while the `make test` is running since that takes, in this case, 326 seconds. In `Activity Monitor` find `parflow` and look in the "Architecture" column. If it says "Apple" you're running natively on the ARM chip; if it says "Intel" in that column then you're running through the "Rosetta 2" binary translator/emulator. You might see the latter if you inadvertently installed an Intel version of GCC. As of December 2020, if you open `Activity Monitor` and there is no "Architecture" column, news flash: you're on an Intel Mac. 

### Optional cleanup
Since ParFlow is now configured in the location identified by your $PARFLOW_DIR the temporary build folder we made is no longer necessary and can be removed if you'd like. To do so, assuming you are in `~/PFTree/build` 
```
> cd ..
> rm -rf build
````
and it is no more, though it's not really necessary to do this. There are also some tarball archives in `~/PFTree` and also in `Downloads` but since most of those are small I generally like to keep them so I know I have a complete set of working components. 

***
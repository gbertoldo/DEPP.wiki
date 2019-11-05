## Pre-requisites
In order to install and test DEPP, you will need: 

* gfortran (GNU Fortran >=7.4.0);  
* Open MPI (>=2.1.1) and 
* g++ (GNU C++ compiler g++ >=7.4.0). 

The installation of these packages is system dependent. Here are the instructions to install them on some tested Linux distros: 

**Debian 10 / Ubuntu 18.04 / Linux Mint 19.1 / LMDE 3**

`sudo apt-get install gfortran libopenmpi-dev openmpi-bin openmpi-doc g++`

**Fedora 31**

`sudo yum install gfortran g++ openmpi-devel openmpi`

**OpenSUSE Leap 15.1**

`sudo zypper install gcc-fortran gcc-c++ openmpi3-devel; . /usr/lib64/mpi/gcc/openmpi3/bin/mpivars.sh`

## DEPP installation

1. [Download](https://github.com/gbertoldo/DEPP) DEPP

2. Move the downloaded file to a folder of your preference. Here, we copied it from ~/Downloads to ~/Documents.

`mv ~/Downloads/DEPP-master.zip ~/Documents/DEPP-master.zip`

3. Extract DEPP

`cd ~/Documents`

`unzip DEPP-master.zip`

4. Rename DEPP-master to DEPP:

`mv DEPP-master DEPP`

5. Enter DEPP source code folder:

`cd ./DEPP/src`

6. Compile the source code:

`bash ./compile.sh`

_compile.sh_ is a shell script that compiles the source code and moves the executable _depp.x_ to _../bin_ folder.

7. Add the path to _depp.x_ to the system PATH variable:

`cd ../bin`

`PATHTODEPP=$(echo 'export PATH=$PATH:"'$PWD'"')`

`echo $PATHTODEPP >> $HOME/.bashrc`

`source ~/.bashrc`

Steps 5 to 7 are automated through the shell script _install.sh_. To use this script, just enter the following command in the root of DEPP folder:

`bash ./install.sh` 

## Installation check

You may check if _depp.x_ was correctly installed by running the _install_test.sh_ script available in _./test_ folder. Change directory to _test_ and run the script: 

`cd ../test`

`bash install_test.sh`

This script checks if _depp.x_ is accessible and runs three examples that come with DEPP. If no problem occurs, the shell script returns a successful installation message.

## Code verification

You may also check if code is correctly implemented by running _verification_test.sh_ shell script available in _./test_ folder. This script runs DEPP to solve four optimization problems whose analytical solution are known. The program compares the numerical to the analytical solution. If the absolute difference is less than a prescribed tolerance, a success message is printed. 

`bash verification_test.sh`

![test fig](function09.png "UGS Splash Image")

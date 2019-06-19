# Software purpose

DEPP is a software for non-linear optimization of an objective function constrained to a boxed domain. It is based on the Differential Evolution heuristic coupled with a Response Surface Methodology. The source code is written in the standard Fortran 2008 with MPI, which allows parallelization. This code takes advantage of the Object Oriented Paradigm and was designed to simplify the implementation of new optimization methods.


***


# Pre-requisites

DEPP is currently prepared for Linux OS. In order to use DEPP, the source code must be compiled with a compiler that supports Fortran 2008 and MPI. Bash, for running scripts, is useful, but not mandatory. 
On Debian 9, installing gfortran and libopenmpi-dev packages are enough (apt-get install gfortran libopenmpi-dev).

***

# Compilation

Before compilation, on the root of the DEPP directory, make the scripts executable, i.e.

chmod u+x ./depp_src/compile.sh;

chmod u+x ./compile.sh;

chmod u+x ./run.sh;

chmod u+x ./interface/C++/compile.sh;

chmod u+x ./interface/Fortran2008/compile.sh;

chmod u+x ./interface/Functions/compile.sh;

Then, compile:

./compile.sh;

./interface/C++/compile.sh;

./interface/Fortran2008/compile.sh;

./interface/Functions/compile.sh;

***

# Examples
https://github.com/gbertoldo/DEPP/wiki/Worked-examples
The objective function is calculated externally to DEPP. The calculator is interfaced with DEPP in the _./interface/_ folder. This folder contains three examples: a calculator written in C++, another one written in Fortran 2008 and the last one (also in Fortran) with a test suit with 15 objective functions.

All input files are within _./input/_ folder. The purpouse of these files are as follows:

* input_file.txt: contains the file name of the main input file;
* parameters_main.txt: contains general parameters of DEPP;
* parameters_de.txt: contains parameters of Differential Evolution (DE);    
* parameters_rsm.txt: contains parameters of Response Surface Methodology (RSM);
* parameters_de_rsm.txt: contains parameters of DE-RSM hybridization.

All files contain comments about the meaning of the parameters and about the avaliable options.

After setting all parameters, users must run the _./run.sh_ script in the root of the folder structure. By default, four threads are used. This number may be may be changed by editting _./run.sh_ script.
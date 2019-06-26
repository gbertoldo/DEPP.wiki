# What is DEPP?

DEPP is a software for non-linear optimization of objective functions constrained to a boxed domain. It is based on the [Differential Evolution](https://en.wikipedia.org/wiki/Differential_evolution) heuristic coupled with a [Response Surface Methodology](https://en.wikipedia.org/wiki/Response_surface_methodology). The source code is written in the standard Fortran 2008 with MPI, which allows parallelization. This code takes advantage of the Object-Oriented Paradigm and was designed to simplify the implementation of new optimization methods.


***


# When is DEPP useful?

Here are some circumstances where application of DEPP is useful:
* Objective function exhibits several local optimum and one is interested in the global optimum. Although one can not ensure global optimum will be find, in general, heuristc approaches are less susceptible to be retained in local optimum;
* Objective function is poor precision calculated or is noisy;
* Calculation of the objective function is susceptible to failures;
* No gradient information about the objective function is available and numerical calculations of derivatives may lead to unacceptable errors;
* Calculation of the objective function is computationally expensive, so parallelization can reduce significantly the optimization time;
* Objective function is calculated through a “black box” code, so that the objective function calculator can not be merged into optimizer.


***


# When is DEPP not useful?

DEPP is not as efficient as [quasi-Newton methods](https://en.wikipedia.org/wiki/Quasi-Newton_method) when the objective function is smooth and has few local optimum.

***


# How to install DEPP?

In order to install DEPP, all you have to do is to compile the source code. DEPP is currently prepared for Linux OS. But this is not really an issue, since Linux can be easily installed into another operating system through virtual machines. See, for instance, [how to install Debian on Windows](https://www.youtube.com/watch?v=6M1DivpQSdo), [how to install Ubuntu on Windows](https://www.youtube.com/watch?v=QbmRXJJKsvs), [how to install Linux Mint on Windows](https://www.youtube.com/watch?v=cPDNnpsdteU). We present here how to install DEPP in Linux Mint 19.1. We choose this linux distro because, at time this wiki was written, it was the leading one.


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
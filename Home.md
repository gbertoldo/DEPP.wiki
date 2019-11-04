# What is DEPP?


DEPP software performs non-linear optimization of fitness functions constrained to boxed domains. It is based on the [Differential Evolution](https://en.wikipedia.org/wiki/Differential_evolution) heuristic coupled with a [Response Surface Methodology](https://en.wikipedia.org/wiki/Response_surface_methodology). The source code is written using standard Fortran 2008 with MPI, which allows parallelization. This code takes advantage of the Object-Oriented Paradigm and was designed to simplify the implementation of new optimization methods.


***


# When is DEPP useful?

Here are some circumstances where the application of DEPP is useful:
* Fitness function exhibits several local optimum and one is interested in the global optimum. Although one cannot ensure global optimum will be found, in general, heuristic approaches are less susceptible to be retained in local optimum;
* Fitness function is poor precision calculated or is noisy;
* Calculation of the fitness function is susceptible to failures;
* No gradient information about the fitness function is available and numerical calculations of derivatives may lead to unacceptable errors;
* Calculation of the fitness function is computationally expensive, so parallelization can reduce significantly the optimization time;
* Fitness function is calculated through a “black-box” code, so that the fitness function calculator cannot be merged into optimizer.


***


# When is DEPP not useful?

DEPP is not as efficient as [quasi-Newton methods](https://en.wikipedia.org/wiki/Quasi-Newton_method) when the fitness function is smooth and has few local optima.

***


# How DEPP works?

DEPP was originally developed based on the paper ["Coupling Response Surface and Differential Evolution for Parameter Identification Problems"](https://doi.org/10.1111/mice.12124) of Loris Vincenzi and Marco Savoia. 
The current version of DEPP, however,  implements a modified algorithm. [This documentation](https://github.com/gbertoldo/DEPP/files/3335317/depp.pdf) gives a theoretical support about how DEPP works, how the source code is organized and presents some examples. Additionally, users can access the [code documentation](https://gbertoldo.github.io/DEPP/) to explore implementation details.


***

# How to install DEPP?

In order to install DEPP, all you have to do is to compile the source code. DEPP is currently prepared for Linux OS. But this is not really an issue, since Linux can be easily installed into another operating system through virtual machines. See, for instance, [how to install Debian on Windows](https://www.youtube.com/watch?v=6M1DivpQSdo), [how to install Ubuntu on Windows](https://www.youtube.com/watch?v=QbmRXJJKsvs), [how to install Linux Mint on Windows](https://www.youtube.com/watch?v=cPDNnpsdteU). See [how to install DEPP on Linux](https://github.com/gbertoldo/DEPP/wiki/How-to-install-DEPP-on-Linux). 


***

# How to use DEPP?

[Learn](https://github.com/gbertoldo/DEPP/wiki/How-to-use-DEPP) how to setup the optimization algorithm, constraints, stopping condition, the interface for the fitness calculator program and how to run DEPP.

***

# Worked examples

Learn how to use DEPP by [worked examples.](https://github.com/gbertoldo/DEPP/wiki/Worked-examples)


***

# Community Guidelines

* [Fork](https://help.github.com/en/articles/fork-a-repo) this repository and start contributing to DEPP development.
* If you find issues or problems with the software, please, [report them to us](https://help.github.com/en/articles/creating-an-issue).
* If you need support, please, try our [dicussion forum](https://groups.google.com/forum/#!forum/ask_depp).
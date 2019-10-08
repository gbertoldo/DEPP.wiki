# How DEPP is organized

Before running examples, let's take an overview of the folder structure of DEPP:
* **depp_input:** directory that contains the configuration files of DEPP;
* **depp_output**: directory to output solution when DEPP runs;
* **depp_src:** directory that contains the source code;
* **interface:** directory for interfacing DEPP with the external program that calculates the objective function;
* **.:** the root directory contains three bash scripts, _autoCheck.sh_,  _compile.sh_ and _run.sh_, to check the installation, compile the source code and run DEPP, respectively.

# Example 1

In this first example, we will maximize the sphere function

<img src="https://user-images.githubusercontent.com/18385168/60202174-6907b900-9820-11e9-9023-3f4076d25009.png" width="240" align="middle">.

Both variables <img src="https://user-images.githubusercontent.com/18385168/60202172-6907b900-9820-11e9-87ca-56c3a98827b4.png" width="70"> are constrained to the interval [-5.12, 5.12]. The expected solution is <img src="https://user-images.githubusercontent.com/18385168/60202173-6907b900-9820-11e9-919e-1e8d5c79d1f7.png" width="140">.

We will configure DEPP to use a pure DE algorithm. DEPP configuration files are within _depp_input_ folder. For now, the configuration files of interest are
* **input_file.txt:** contains the file name of the main input file (parameters_main.txt);
* **parameters_main.txt:** contains general configuration parameters of DEPP;
* **parameters_de.txt:** contains parameters of Differential Evolution (DE) algorithm.

By analyzing the configuration files, you will note that data must follow the input pattern: 
```value & variable & description```, 
where '&' is the separation field delimiter. Lines that do not follow this pattern are treated as comments.

In general, inputs are self-explanatory. So we will focus on specific points. Let's examine some inputs of _parameters_main.txt_:
```
                  $PWD/interface/Fortran2008 &                   fdir  &  Name of working directory for fitness calculation
                                   fitness.x &                   ffit  &  Name of executable for fitness calculation
                                           2 &                     nu  &  Number of unknowns
                           parameters_de.txt &   search_strategy_conf  &  Search strategy configuration file
```
Variable _fdir_ contains the folder name where the executable that calculates the objective function is. The name of the executable that calculates the objective function is stored in _ffit_ variable. In the current example, the objective function depends on two variables, so _nu=2_. In order to define the pure DE search strategy, we set variable _search_strategy_conf_ to the file which contains the pure DE parameters, _i.e._, _parameters_de.txt_.

Now, let's take a look at the code for calculation of the objective function. As defined in _parameters_main.txt_, this code is within _interface/Fortran2008_ folder. This folder contains three files:
1. **depp_interface.f90**: a Fortran module to interface DEPP with the code that calculates the objective function;
1. **Fortran2008.f90**: the code that calculates the objective function;
1. **compile.sh**: a bash script to compile _depp_interface_.f90 and _Fortran2008.f90_ and that generates the executable _fitness.x_.

Finally, let's run this example:
1. Download the DEPP configuration files [here](https://github.com/gbertoldo/DEPP/files/3331402/depp_input_example_1.zip) and copy them to _depp_input_ folder.
2. Open a terminal and change the directory to DEPP's root. Assuming it was installed at _~/Documents/DEPP_, one has

`cd ~/Documents/DEPP`

3. Compile the code that calculates the objective function:

`cd ./interface/Fortran2008 && ./compile.sh && cd ../../`

4. Run DEPP using _run.sh_ script (note: by editing run.sh you can change the number of threads applied. By default, four threads are used.):

`./run.sh`

Results are saved into _depp_output_ folder. Here is the output printed on screen:
```
 ====================  SOLUTION  =====================

 -5.646005435861136E-04 = x( 1):    The best value for the  1 unknown
 -9.710824270942010E-05 = x( 2):    The best value for the  2 unknown


  7.899999967179622E+01 = fittest: The best fitness found

                     43 = g:       Final number of generations

 ================  CONVERGENCE INFO  ================= 

                     43 : last generation
                    200 : maximum number of generations
                      2 : number of generations without improving best fitness
                     40 : maximum number of generations without improving best fitness
 4.0623633810362694E-04 : population convergence measure
 5.0000000000000001E-04 : tolerance for population convergence measure
```
Your data will probably be different, since DE is a stochastic method.

# Example 2

This example solves the same optimization problem as Example 1, except now we will apply a different optimization strategy: Differential Evolution coupled to a Response Surface Methodology. Moreover, the source code that calculates the objective function is written in C++ language, in order to show how other programming languages may be applied.

DEPP configuration file _parameters_main.txt_ will have the following changes:
```
                          $PWD/interface/C++ &                   fdir  &  Name of working directory for fitness calculation
                       parameters_de_rsm.txt &   search_strategy_conf  &  Search strategy configuration file
```
Note that the search strategy DE-RSM is defined in a new file named _parameters_de_rsm.txt_. This file contains the parameter of DE-RSM coupling and depends on _parameters_de.txt_ and _parameters_rsm.txt_, which contain the configuration parameters of DE and RSM, respectively.

Folder _interface/C++_ contains two files: _main.cpp_ and _compile.sh_. The first one calculates the objective function. The interface with DEPP is provided by an interface class, which must be instantiated in the main program. The second file is a bash script to compile _main.cpp_ and to generate the executable _fitness.x_.

In order to run this example, execute the following steps:
1. Download the configuration files [here](https://github.com/gbertoldo/DEPP/files/3331670/depp_input_example_2.zip) and copy them to _depp_input_;
2. Open a terminal and change the directory to DEPP's root. Assuming it was installed at _~/Documents/DEPP_, one has

`cd ~/Documents/DEPP`

3. Compile the code that calculates the objective function:

`cd ./interface/C++ && ./compile.sh && cd ../../`

4. Run DEPP using _run.sh_ script (note: by editing run.sh you can change the number of threads applied. By default, four threads are used.):

`./run.sh`

Results are saved into _depp_output_ folder. Here is the output printed on screen:
```
 ====================  SOLUTION  =====================

  4.582682042276654E-15 = x( 1):    The best value for the  1 unknown
 -2.191740982456504E-14 = x( 2):    The best value for the  2 unknown


  7.900000000000000E+01 = fittest: The best fitness found

                      6 = g:       Final number of generations

 ================  CONVERGENCE INFO  ================= 

                      6 : last generation
                    200 : maximum number of generations
                      4 : number of generations without improving best fitness
                     40 : maximum number of generations without improving best fitness
 3.9931505907250897E-14 : population convergence measure
 5.0000000000000001E-04 : tolerance for population convergence measure
```
Observe how the DE-RSM strategy reduced the number of iteration necessary to reach the converge criteria and improved the precision of the solution compared with pure DE strategy.
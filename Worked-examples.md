

# Example 1

In this first example we will maximize the sphere function:

![](http://chart.apis.google.com/chart?cht=tx&chl=f(x_1,x_2)=79-x_1^2-x_2^2).

Both variables (x_1,x_2) are constrained to the interval [-5.12, 5.12]. The expected solution is (x_1,x_2)=(0,0).

We will configure DEPP to use pure DE algorithm. DEPP configuration files are within depp_input folder. For now, the files of interest are
* **input_file.txt:** contains the file name of the main input file (parameters_main.txt);
* **parameters_main.txt:** contains general configuration parameters of DEPP;
* **parameters_de.txt:** contains parameters of Differential Evolution (DE) algorithm; 

Let's examine parameters_main.txt:

> 
===========================================================================================================================================

                                              DEPP MAIN CONFIGURATION FILE
                                              
All data must follow the input pattern: "value & variable & description", where '&' is the separation field delimiter.

-------------------------------------------------------------------------------------------------------------------------------------------

                                  function01 &                  sname  &  Simulation name
                                           0 &              verbosity  &  Defines log verbosity level (0=min, 1=med, 2=max)
                                           0 &            save_backup  &  Saves backup (0=no, 1=yes: increases CPU time)
                                           0 &                 reload  &  Upload backup data and continue computation (0=no; 1=yes)
                  $PWD/interface/Fortran2008 &                   fdir  &  Name of working directory for fitness calculation
                                   fitness.x &                   ffit  &  Name of executable for fitness calculation
                                           2 &                     nu  &  Number of unknowns
                                          20 &                     np  &  Size of population (recommended 10*nu)
                       parameters_de_rsm.txt &   search_strategy_conf  &  Search strategy configuration file
                              uniform_random &  pop_initializer_model  &  Population initializer model

===========================================================================================================================================

                                               STOP CONDITION PARAMETERS

-------------------------------------------------------------------------------------------------------------------------------------------

Stop condition is a composite of the following models. Choose a composition of models and set the corresponding parameters. 

  max_generations, no_improvement, p_measure & composite_stop_condition &  List of stop condition models
                                         200 &                      ng  &  Maximum number of generations (Model: max_generations)
                                          40 &                  GNoAcc  &  Max. num. of gen. before stopping if no improvement was found (Model: no_improvement)
                                           2 &                     kpm  &  Kind of population convergence measure (See options bellow) (Model: p_measure)
                                    0.0005d0 &                    ptol  &  Tolerance for the population convergence measure (Model: p_measure)

Kind of population convergence measure (kpm):

1 - Population convergence measure of Feoktistov using dimensional variables
2 - Population convergence measure of Feoktistov using dimensionless variables

===========================================================================================================================================

                                                    CONSTRAINTS

-------------------------------------------------------------------------------------------------------------------------------------------

Tip: if all components have the same value, just type one value, i.e., it is not necessary to repeat all components. Otherwise, type
each component separated by comma, space or tab.

                                     -5.12d0 &             lower_bound  &  Components of the lower bound vector.
                                      5.12d0 &             upper_bound  &  Components of the upper bound vector.

===========================================================================================================================================

# How DEPP is organized

The main folder structure of DEPP is as follows
* **depp_input:** directory that contains the configuration files of DEPP
* **depp_output**: directory to output solution when DEPP runs
* **depp_src:** directory that contains the source code
* **interface:** directory for interfacing DEPP with the external program that calculates the objective function
* **compile.sh:** bash script to compile the source code
* **run.sh:** bash script to run the executable using MPI



* parameters_rsm.txt: contains parameters of Response Surface Methodology (RSM);
* parameters_de_rsm.txt: contains parameters of DE-RSM hybridization.

All files contain comments about the meaning of the parameters and about the avaliable options.

After setting all parameters, users must run the _./run.sh_ script in the root of the folder structure. By default, four threads are used. This number may be may be changed by editting _./run.sh_ script.

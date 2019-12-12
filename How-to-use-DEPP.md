# Summary

* [How to run DEPP](https://github.com/gbertoldo/DEPP/wiki/How-to-use-DEPP#how-to-run-depp)
* [DEPP interfacing](https://github.com/gbertoldo/DEPP/wiki/How-to-use-DEPP#depp-interfacing)
* [DEPP configuration file](https://github.com/gbertoldo/DEPP/wiki/How-to-use-DEPP#depp-configuration-file)
* [Examples](https://github.com/gbertoldo/DEPP/wiki/How-to-use-DEPP#examples)


***


How to run DEPP
===============
To run DEPP, enter the following command on a command-line terminal

    mpirun -np <number-of-threads> depp.x <depp-config-file>

where *depp-config-file* is a DEPP configuration file (see *DEPP configuration file* section below). The configuration file must provide information such as the parameters of the optimization method, constraints, stopping condition criteria and the path to the external program that calculates fitness function.

DEPP interfacing
================
DEPP communicates with the external fitness calculator (or simply fitness calculator) through files. For each thread, DEPP calls an instance of the fitness calculator by command line and passes to it the full path and the name of the parameters file, _e.g._ 

`<fitness calculator> <path and name of the parameters file>`

Each thread recieves a different file corresponding to a trial solution **X**. 

This parameters file is structured as follows:

<u>Parameters file (written by DEPP and read by fitness calculator)</u>
```
        <path/filename> = arqfit: name of the file for fitness
                <value> = nu:    number of unknowns
          <value of X1>
                .
                .                
                .
         <value of Xnu>
```

The first parameter is the name and the path to the file where the fitness function must be saved by the fitness calculator. The second parameter is the dimension of the trial solution vector (i.e., the number of elements of the vector). The remaining parameters are the components X1, ..., Xnu of the trial vector.

Fitness calculator must write results according to the following structure

<u>Fitness file (written by fitness calculator and read by DEPP)</u>
```
      <value> = Fitness
      <value> = Exit status 
```
The first entry is the value of the fitness function. The second one is an exit status code, where '0' means success, '1' means failure and '2' asks DEPP to generate another trial vector. Code '2' is useful when the fitness calculator evaluates that more complex constraints are not satisfied.

DEPP configuration file
=======================
                                      
DEPP uses a configuration file to setup the optimization algorithm, constraints, stopping condition and the fitness calculator (external program). Data stored in the configuration file must agree with the following pattern: 

    <variable value> & <variable name> & <variable description>

where '&' is the field delimiter. Any line that does not follow this pattern is a comment. 

Although the order of the lines is not important, the configuration file is organized in sections for better readability. The meaning of variables and available options are presented below.

Meaning of variables
--------------------

<u>DEPP MAIN PARAMETERS</u>

* **sname**: *string*  - Contains the simulation name.
* **verbosity**: *integer* - Defines log verbosity level. Options are '0' for minimum, '1' for medium and '2' for maximum.
* **save_backup**: *integer* - Defines the backup option. Choose '1' to save backup during optimization and '0' to avoid it.
* **reload**: *integer* - Defines the backup load option. Choose '1' to load backup data and continue optimization or '0' to start a new optimization.
* **fdir**: *string*  - Contains the path to the external fitness calculator.
* **ffit**: *string*  - Contains the name of the external fitness calculator.
* **nu**: *integer* - Defines the number of unknowns.
* **np**: *integer* - Defines the size of the population (recommended 10*nu up to 40).
* **search_strategy**: *string*  - Defines the search strategy model. Options are *DE/RAND/1* for pure DE search strategy and *DE-RSM* for DE-RSM hybridized search strategy model.
* **pop_initializer_model**: *string*  - Defines the population initializer model. Currently, there is only one option: *uniform_random* for uniform randomly generated individuals.


<u>STOP CONDITION PARAMETERS</u>

* **composite_stop_condition**: *vector of strings* - List of stop condition models. Options are *max_generations* (stops if the number of generations exceeds ng), *no_improvement* (stops if the best fitness is not improved within GNoAcc generations) and *p_measure* (stops if p-measure of Feoktistov is satisfied within tolerance ptol.
* **ng**: *integer* - Defines the maximum number of generations of model *max_generations*.
* **GNoAcc**: *integer* - Defines the maximum number of generations before stopping of model *no_improvement*.
* **kpm**: *string*  - Defines the kind of p-measure. Options are _dimensionless_ and _dimensional_.
* **ptol**: *float*   - Defines the tolerance for the population convergence measure of model *p_measure*.


<u>CONSTRAINTS</u>

The current version of DEPP implements boxed domain constraints, i.e., trial vectors **X** are constrained to  **L** <= **X** <= **U**, where **L** and **U** are, respectively, the lower and upper bound vectors.

* **lower_bound**: *vector of floats (separated by comma, space or tab)* - Components of the lower bound vector **L**.
* **upper_bound**: *vector of floats (separated by comma, space or tab)* - Components of the upper bound vector **U**.

Tip: if all components have the same value, just type one component, i.e., it is not necessary to repeat all components. 



<u>DE-RSM SEARCH STRATEGY PARAMETERS</u>

* **DE-RSM-de_search_strategy**: *string*  - Defines DE search strategy. Currently, there is only one option: *DE/RAND/1*.
* **DE-RSM-fh**:                 *float*   - Defines the initial fraction of hybridization. Interval: (0,1]. Recommended: 0.2.
* **DE-RSM-fhmin**:              *float*   - Defines the minimum fraction of hybridization. Interval: (0,1]. Recommended: 0.1.
* **DE-RSM-fhmax**:              *float* 	 - Defines the maximum fraction of hybridization. Interval: (0,1]. Recommended: 0.9.
* **DE-RSM-fhm**:                *float* 	 - Defines the model for calculation of the factor of hybridization. Options are *constant* or *dynamic*. The second option calculates hybridization fraction during optimization based on the success of the application of response surface hybridization.
* **RSM-RS_model**:           *string*  - Defines the response surface. Options are *quadratic* and *incomplete_quadratic*.
* **RSM-crsh**:               *float* 	 - Defines the crossover probability of the hybridized model. Interval: (0,1). Disabled if crsh < 0.
* **RSM-kw**:                 *integer* - Defines the weighting function for RSM fitting. Options are 1 for uniform and 2 for exponential.
* **RSM-fnb**:                *float*   -	Defines the multiple of the minimum number of points for RSM fitting. Interval: (1,inf].
* **RSM-netol**:              *float* 	 - Defines the tolerance for distance when selecting neighbors points for RSM adjusting.



<u>PARAMETERS OF DE/RAND/1 SEARCH STRATEGY</u> 

* **DE/RAND/1-dif**: *float*  -  Defines the differentiation constant of *DE/RAND/1* search strategy. Interval: (0,2). Recommended: 0.85.
* **DE/RAND/1-crs**: *float*  -  Defines the crossover probability of *DE/RAND/1* search strategy. Interval: (0,1). Recommended: 0.5.



Examples
========

Examples provided here come with the DEPP source code. They are available in _./examples/_ directory at the root of the DEPP folder structure.

## Example 1

In this first example, we will maximize the sphere function

<img src="https://user-images.githubusercontent.com/18385168/60202174-6907b900-9820-11e9-9023-3f4076d25009.png" width="240" align="middle">.

Both variables <img src="https://user-images.githubusercontent.com/18385168/60202172-6907b900-9820-11e9-87ca-56c3a98827b4.png" width="70"> are constrained to the interval [-5.12, 5.12]. The expected solution is <img src="https://user-images.githubusercontent.com/18385168/60202173-6907b900-9820-11e9-919e-1e8d5c79d1f7.png" width="140">.

All files we need are in _./examples/Fortran2008/_ folder:

* **Fortran2008.f90**: this is the code that calculates the fitness function. It contains a Fortran module to manage DEPP interfacing. This file may be used as a template to implement other fitness functions;
* **compile.sh**: this shell script generates the executable _fitness.x_ that will be used by DEPP to perform fitness function calculation;
* **depp_parameters.txt**: this is the DEPP's configuration file;
* **clear.sh**: this shell script restores the directory to its original state.

The first step is to generate the executable _fitness.x_. In a command-line terminal, change directory to _./examples/Fortran2008/_, and run the following command

`bash compile.sh` 

Now we must tell DEPP where to find the fitness calculator. Open the configuration file _depp_parameters.txt_, and find out the variables _fdir_ and _ffit_. They must be set as
```
     $PWD &                   fdir  &  Name of the working directory for fitness calculation
fitness.x &                   ffit  &  Name of the executable for fitness calculation
```
The value _$PWD_ instructs DEPP to search the fitness calculator in the current directory and _ffit_ gives the name of the executable.

This example applies a pure Differential Evolution optimization. This is translated as 
```
DE/RAND/1 &        search_strategy  &  Search strategy model
```
in the configuration file. There are two parameters to configure DE search strategy: _DE/RAND/1-dif_ and _DE/RAND/1-crs_. They are set in the section _PARAMETERS OF DE/RAND/1 SEARCH STRATEGY_ of the configuration file.

Use _lower_bound_ and _upper_bound_ variables to setup constraints for <img src="https://user-images.githubusercontent.com/18385168/60202172-6907b900-9820-11e9-87ca-56c3a98827b4.png" width="70">. In this case, we have
```
-5.12d0 -5.12d0 &             lower_bound  &  Components of the lower bound vector.                                       
 5.12d0  5.12d0 &             upper_bound  &  Components of the upper bound vector.
```
When all components of the constraint vectors are equal, the last two previous lines may be simplified to
```
-5.12d0 &             lower_bound  &  Components of the lower bound vector.                                       
 5.12d0 &             upper_bound  &  Components of the upper bound vector.
```

The stopping condition is a composition of three models, which means that DEPP will stop if any of the models is satisfied: 

- _max_generations_: stops if the number of generations exceeds ng 
- _no_improvement_: stops if the best fitness is not improved within GNoAcc generations
- _p_measure_: stops if p-measure of Feoktistov is satisfied within tolerance ptol

Parameters are defined to
```
          200 &       ng  &  Maximum number of generations (Model: max_generations)
           40 &   GNoAcc  &  Max. num. of gen. before stopping if no improvement was found (Model: no_improvement)
dimensionless &      kpm  &  Kind of population convergence measure (Model: p_measure)
     0.0005d0 &     ptol  &  Tolerance for the population convergence measure (Model: p_measure)
```

Now, it is time to run DEPP. Enter the following command to run DEPP in parallel using four threads:

`mpirun -np 4 depp.x depp_parameters.txt`

During optimization, results are saved in _depp_output_ folder. Here is the output printed on the screen:
```
 ====================  SOLUTION  =====================

 -5.646005435861136E-04 = x( 1):    The best value for the  1 unknown
 -9.710824270942010E-05 = x( 2):    The best value for the  2 unknown


  7.899999967179622E+01 = fittest: The best fitness found

                     43 = g:       Final number of generations

 ================  CONVERGENCE INFO  ================= 

                     43 : last generation
                    200 : maximum number of generations
                      2 : number of generations without improving the best fitness
                     40 : maximum number of generations without improving the best fitness
 4.0623633810362694E-04 : population convergence measure
 5.0000000000000001E-04 : tolerance for population convergence measure
```
Your data will probably be different since DE is a stochastic method.

After running this example, we suggest you to clean the directory:

`bash clear.sh`

## Example 2

This example solves the same optimization problem as Example 1, except now we will apply a different optimization strategy: Differential Evolution coupled to a Response Surface Methodology. Moreover, the source code that calculates the objective function is written in C++ language, in order to show how other programming languages may be applied.

All files we need are in _./examples/C++/_ folder:

* **main.cpp**: this is the code that calculates the fitness function. It contains a class to manage DEPP interfacing. This file may also be used as a template to implement other fitness functions;
* **compile.sh**: this shell script generates the executable _fitness.x_ that will be used by DEPP to perform fitness function calculation;
* **depp_parameters.txt**: this is the DEPP's configuration file;
* **clear.sh**: this shell script restores the directory to its original state.

DE-RSM search strategy is set through the following line in the configuration file:
```
DE-RSM &        search_strategy  &  Search strategy model
```
The remaining parameters to configure the DE-RSM search strategy are given in the section _PARAMETERS OF DE-RSM SEARCH STRATEGY_ of the configuration file.

Now, lets compile the fitness fuction calculator, and run DEPP in parallell using four threads:

`bash compile.sh`

`mpirun -np 4 depp.x depp_parameters.txt`

Results are saved in _depp_output_ folder. Here is the output printed on screen:
```
 ====================  SOLUTION  =====================

  4.582682042276654E-15 = x( 1):    The best value for the  1 unknown
 -2.191740982456504E-14 = x( 2):    The best value for the  2 unknown


  7.900000000000000E+01 = fittest: The best fitness found

                      6 = g:       Final number of generations

 ================  CONVERGENCE INFO  ================= 

                      6 : last generation
                    200 : maximum number of generations
                      4 : number of generations without improving the best fitness
                     40 : maximum number of generations without improving the best fitness
 3.9931505907250897E-14 : population convergence measure
 5.0000000000000001E-04 : tolerance for population convergence measure
```
Observe how the DE-RSM strategy reduced the number of iteration necessary to reach the converge criteria and improved the precision of the solution compared with pure DE strategy.

After running this example, we suggest you to clean the directory:

`bash clear.sh`
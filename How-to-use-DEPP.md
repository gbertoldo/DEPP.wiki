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

asdf
Examples provided here come with the DEPP source code. They are available in _./examples/_ directory at the root of the DEPP folder structure.

# Example 1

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

# Example 2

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

`mpirun -np depp.x depp_parameters.txt`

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
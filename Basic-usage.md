## A one-dimensional example

Here we will use Robust to solve a one-dimensional optimisation problem. The function we wish to minimise is function **TP 1** within the problem range [0, 10] from [Efficient Sampling When Searching for Robust Solutions, Branke and Fei 2016](http://wrap.warwick.ac.uk/112798/):

[[images/TP1Eq_BrankeFei2016.png]]

Plotting this function within the problem range gives:

[[images/1d_TP1_BrankeFei2016.png]]

TP1 has one global minimum, which we will find with pyrobust using the various robust optimisation options. 

For Robust problems, in addition to the problem range we also need to define the range of the disturbance neighbourhood. The disturbance neighbourhood defines the region around a solution in which the solution should remain be robust to perturbations. For this example, the disturbance interval will be [-1, 1]. The disturbance interval can be set manually (as we do here), or it can be generated from various options (described later).  

Generally, when solving a problem we will need to write Python code that captures the Robust problem we wish to solve. Problems must be written as a Python class that implement a set of key functions that specify, for example, the objective function (or 'fitness'), and the various bounds (problem, disturbance neighbourhood).

However, before we get stuck into writing our own Robust problem class, we will first use a ready-defined problem class, the GECCO2017 problem for a 1d problem. This problem was used to generate the results in [Efficient Sampling When Searching for Robust Solutions](http://wrap.warwick.ac.uk/112798/) and the complete example code can be found [here](https://github.com/EPCCed/pyrobust-examples/blob/master/pyrobust_1d_example.py). 

GECCO2017 defines all the problem methods we need, such as evolutionary methods needed to create new individuals and 'getter' methods for the various bounds of the problem. All we need to do is pass our objective function (or 'fitness' function) and specify a problem parameters to the GECCO2017 class. 

```
MyProblem = GECCO2017.GECCO2017(bounds, disturbance_bounds, 
                                objective_func, crossover_rate,
                                mutation_rate, mutation_width)
```

We then create an instance of the Robust optimiser and pass it out problem, the maximum population size and the whichever robust method options we choose, e.g.:

```
optimiser = robust.robust(max_pop_size, MyProblem, use_history=None, resample='wasserstein')
```

In this example we have chosen not to use the search history of individuals to improve their robust fitness estimate. We have however chosen to improve the robust fitness of the elite population by resampling it using the Wasserstein resampling methods REF?. DEFINE ELITE POPULATION.

We then create the initial population (default is to uniformly sample individuals):

```
optimiser.create_initial_population(initial_pop_size)
```

and run the optimiser for a maximum number of objective function evaluations and obtain the 3 best solutions

```
optimiser.run(max_evaluations)
top_results =  optimiser.get_best(3) 
```

RESULTS
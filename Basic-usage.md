## A one-dimensional example

Here we will use pyrobust to solve a one-dimensional optimisation problem. The complete example code can be found [here](https://github.com/EPCCed/pyrobust-examples/blob/master/pyrobust_1d_example.py). 

The function we will minimise is the TP1 function (see [Efficient Sampling When Searching for Robust Solutions, Branke and Fei 2016](http://wrap.warwick.ac.uk/112798/)) within the 1d bounds [0, 10]:

[[images/TP1Eq_BrankeFei2016.png]]

Plotting this function within the problem bounds gives:

[[images/1d_TP1_BrankeFei2016.png]]

TP1 has one global minimum, which we will find with pyrobust using the various robust optimisation options. 

For Robust problems, in addition to the problem bounds we also need to define the bounds of the disturbance neighbourhood. The disturbance neighbourhood defines the region around a solution within which the solution should remain optimal, or robust, if perturbed. For this example, the 1d disturbance bounds will be [-1, 1]. The disturbance interval can be set manually (as we do here), or it can be generated from various options (described later).  

Generally, when solving a problem we will need to write Python code that captures the Robust problem we wish to solve. Problems must be written as a Python class that implement a set of key functions that specify, for example, the objective function (or 'fitness'), and the various bounds (problem, disturbance neighbourhood).

However, before we get stuck into writing our own Robust problem class, we will first use the ready-defined default problem class read-defined problem class RobustDefaultProblem. A Robust problem must define a set of methods, such as the objective of fitness function to optimise, methods for creating a new individual and methods that return the bounds and disturbance bounds. RobustDefaultProblem has ready-defined methods for creating individuals based on the work in [Efficient Sampling When Searching for Robust Solutions](http://wrap.warwick.ac.uk/112798/). 

```
import robust_default_problem as rdp 

MyProblem = rdp.RobustDefaultProblem(bounds, disturbance_bounds, objective_func)
```

We then create an instance of the Robust optimiser and pass it our problem, the maximum population size and whichever robust optimisations options we choose, e.g.:

```
optimiser = robust.robust(max_pop_size, MyProblem, use_history=None, resample='wasserstein')
```

There are two main ways to improve the robust fitness estimate: (1) resample the best (or fittest) individuals in the population to generate new individuals, (2) use the search history of the population to (a) improve an individual's robust fitness, and/or (b) improve a given individual's neighbours' robust fitness. In the above code snippet, we have chosen not to use the search history of individuals to improve their robust fitness estimate. We have however chosen to improve the robust fitness of the elite population by resampling it using the Wasserstein resampling methods REF?. DEFINE ELITE POPULATION.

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
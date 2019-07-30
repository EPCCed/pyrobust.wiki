## A one-dimensional example

Here we will use pyrobust to solve a one-dimensional optimisation problem. The example code can be found [here](https://github.com/EPCCed/pyrobust-examples/blob/master/pyrobust_1d_example.py). 

The function we will minimise is the TP1 function (see [Efficient Sampling When Searching for Robust Solutions, Branke and Fei 2016](http://wrap.warwick.ac.uk/112798/)) within the 1d bounds [0, 10]:

[[images/TP1Eq_BrankeFei2016.png]]

Plotting this function within the problem bounds gives:

[[images/1d_TP1_BrankeFei2016.png]]

TP1 has one global minimum, which we will find with pyrobust using the various robust optimisation options. 

For Robust problems, in addition to the problem bounds we also need to define the bounds of the disturbance neighbourhood. The disturbance neighbourhood defines the region around a solution within which the solution should remain optimal, or robust, if perturbed. For this example, the 1d disturbance bounds will be [-1, 1]. The disturbance bounds can be set manually (as we do here), or it can be generated from various options (described later). Bounds are defined as a list of
lower bounds per dimenion (list) and upper bounds per dimension (list):

```
bounds = [[0], [10]] 
disturbance_bounds = [[-1], [1]]
```

Generally, when using pyrobust we will need to write Python code that captures the problem we wish to solve. Problems must be written as a Python class (the Robust problem class) that implements a set of key methods: the objective function or 'fitness' function, a method to create a new individual and methods to return the various bounds (problem, disturbance neighbourhood).

Here we will instead use the ready-defined default problem class, RobustDefaultProblem. This class defines methods for creating individuals based on the work in [Efficient Sampling When Searching for Robust Solutions](http://wrap.warwick.ac.uk/112798/):

```
class RobustDefaultProblem(object):

    def __init__(self, bounds, disturbance_bounds, fitness_func, ...):
        ...

    def get_bounds(self):
        ...

    def get_disturbance_bounds(self):
        ...

    def calc_fitness(self, x):
        ...

    # creates new individual 
    def create_new_individual(self, parents):
       ...

    # !!! DO NO EDIT !!!
    # wrapper for adding individual to population
    def add_individual(self, x_idx):
        ...
```


All we need to do is supply the various bounds of the problem and the fitness function we want to minimise i.e. TP1. We can create an instance of the RobustDefaultProblem class like so:

```
import robust_default_problem as rdp 

MyProblem = rdp.RobustDefaultProblem(bounds, disturbance_bounds, fitness_func)
```

We then create an instance of the Robust optimiser and pass it the Robust problem we have defined, together with the maximum population size and the robust optimisations options we choose to turn on, e.g. resampling (by default this is set to None):

```
optimiser = robust.robust(max_pop_size, MyProblem, resample='wasserstein')
```

As explained in the [Introduction](Home#introduction), there are 3 methods for improving the robust fitness estimate: (1) resampling elite individuals (option: `resampling`), (2) using the population's search history to improve an individual's robust fitness estimate (option: `use_history`) or (3) using an individual to update the robust fitness estimate of its neighbours (option: `update_history`). In the above code snippet, the `resampling` option has been set to use the `wasserstein` resampling method [REF]. 

We then create the initial population (the default is to sample individuals from a uniform distribution):

```
optimiser.create_initial_population(initial_pop_size)
```

and run the optimiser for a maximum number of objectives function evaluations and obtain the 3 best solutions

```
optimiser.run(max_evaluations)
num_best = 3
x, robust_fitness_estimate =  optimiser.get_best(num_best) 
```

Running this example code produces output similar to the following:

```
top 3 results (x, fitness estimate):
 [([7.527254615273577], 0.05588700275444458), ([7.610323579855468], 0.05817164685779885), ([7.643046807120281], 0.0600439419799339)]
```

### Exploring additional robust fitness options

We can turn on improvements to the robust fitness estimate by using the population's search history. A new individual's robust fitness estimate can be improved by using its neighbours' fitness with the `use_history` option (by default this is set to False):

```
optimiser = robust.robust(max_pop_size, MyProblem, use_history=True)
```
 
We can also improve an existing individual's robust fitness by using the fitness of new individuals if they are its neighbours with the `update_history` option (by default this is set to False):


```
optimiser = robust.robust(max_pop_size, MyProblem, update_history=True)
```

All these options can be set independently of each other. Note that when setting these options in this basic way, the default weighting method is the Wassserstein method, and the default sampling method is Latin Hypercube sampling. To choose different weighting and sampling methods, see Advanced Options.

## A two-dimensional example

To demonstrate a two dimensional example we will use the following function which is the same function as our 1D example but applied to both parameters and the result added together:

x<sup>4</sup> - x<sup>3</sup> - 3x<sup>2</sup> + y<sup>4</sup> - y<sup>3</sup> - 3y<sup>2</sup>

This functions looks like:

[[images/2D-function_minima.png]]

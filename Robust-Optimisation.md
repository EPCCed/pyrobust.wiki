## Contents

* [Home](.)
   - [Introduction](Home#introduction)
   - [Installation](Home#install-pyrobust)
   - [Example code](Home#example-code)
   - [Bugs](Home#bugs)
   - [Credits](Home#credits)
* [Basic Usage](Basic-usage)
   - [A 1D example](Basic-usage#a-one-dimensional-example)
* [General advice for using pynmmso](Advice-for-usage)
* [More advanced topics](More-advanced-topics)

## Introduction

pyrobust is a python implementation of various robust optimisation methods, as described in: _[On the Exploitation of Search History and Accumulative Sampling in Robust Optimisation](https://ore.exeter.ac.uk/repository/handle/10871/27155)_ by K. Alyahya, K. Doherty, O. E. Akman and J. E. Fieldsend, GECCO ’17 Companion, July 15-19, 2017.

Please reference this paper if you undertake work utilising this code.

The examples on this page can be obtained from: https://github.com/EPCCed/pyrobust-examples

Code to run benchmark problems using `pynmmso` can be found at: https://github.com/EPCCed/pyrobust-benchmarking

## Install pyrobust

The Python implementation of Robust requires Python 3, Numpy (https://www.numpy.org/), Scipy (https://www.scipy.org/), pyDOE, sobol [REF]

You can install pyrobust using pip:

```
pip TBC
```
## Example code

The code for the examples in this documentation can be found at https://github.com/EPCCed/pyrobust-examples.


## Bugs

Bugs can be reported [via Github](https://github.com/EPCCed/pynmmso/issues). We'd also be keen for feedback on this documentation and the examples provided.

## Credits

The following people have contributed to this project:

* Professor Jonathan Fieldsend, Computer Science, University of Exeter
* Dr Ozgur Akman, Mathematics, University of Exeter
* Dr Khulood Alyahya, Computer Science, University of Exeter
* Ally Hume, EPCC, University of Edinburgh
* Dr Chris Wood, EPCC, University of Edinburgh
* Dr Neelofer Banglawala, EPCC, University of Edinburgh
* Professor Andrew J Millar, Chair of Systems Biology, The University of Edinburgh
* Dr Kevin Doherty
* Benjamin J. Wareham

Thanks to the following tools used to produce the graphs on this documentation:

* pyDOE (https://URL)
* sobol (https://URL)
* libRoadRunner (http://libroadrunner.org/)

This work was supported by the Engineering and Physical Sciences Research Council (grant number [EP/N018125/1](https://gow.epsrc.ukri.org/NGBOViewGrant.aspx?GrantRef=EP/N018125/1))

## Using pyrobust

We will demonstrate using Robust to solve a one-dimensional optimisation problem. The function will we minimise is function **TP 1** with disturbance interval [-1, 1] from [Efficient Sampling When Searching for Robust Solutions, Branke and Fei 2016](http://wrap.warwick.ac.uk/112798/):

[[images/TP1Eq_BrankeFei2016.png]]

Plotting this function with x in the range [0, 10] gives:

[[images/1d_TP1_BrankeFei2016.png]]

This function has one global minimum, which we will find with pyrobust using the various available robust optimisation methods. 

Generally, we will need to write Python code that captures the problem we wish to solve. Problems must be written as a Python class that implement a set of key functions that specify the objective function (or 'fitness'), problem bounds,  

However, before we get stuck into writing our own problem class, we will first use a ready-defined problem class, the GECCO2017 problem for a 1d problem. This problem was used to generate the results in [Efficient Sampling When Searching for Robust Solutions](http://wrap.warwick.ac.uk/112798/) and the complete example code can be found [here](https://github.com/EPCCed/pyrobust-examples/blob/master/pyrobust_1d_example.py). 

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
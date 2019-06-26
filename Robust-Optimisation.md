Python implementation of various robust optimisation methods, as described in: _[On the Exploitation of Search History and Accumulative Sampling in Robust Optimisation](https://ore.exeter.ac.uk/repository/handle/10871/27155)_ by K. Alyahya, K. Doherty, O. E. Akman and J. E. Fieldsend, GECCO ’17 Companion, July 15-19, 2017.

Please reference this paper if you undertake work utilising this code.

The examples on this page can be obtained from: https://github.com/EPCCed/pyrobust-examples

Code to run benchmark problems using `pynmmso` can be found at: https://github.com/EPCCed/pyrobust-benchmarking

## Install pyrobust

The Python implementation of Robust requires Python 3, Numpy (https://www.numpy.org/), Scipy (https://www.scipy.org/), pyDOE, sobol [REF]

You can install pyrobust using pip:

```
pip TBC
```

## Using pyrobust

We will demonstrate using Robust to solve a one-dimensional optimisation problem. The function will we minimise is function **TP 1** with disturbance interval [-1, 1] from [Efficient Sampling When Searching for Robust Solutions, Branke and Fei 2016](http://wrap.warwick.ac.uk/112798/):

[[images/TP1Eq_BrankeFei2016.png]]

Plotting this function with x in the range [0, 10] gives:

[[images/1d_TP1_BrankeFei2016.png]]

This function has one global minimum, which we will find with pyrobust using the various available robust optimisation methods. 

Generally, we will need to write Python code that captures the problem we wish to solve. Problems must be written as a Python class that implement a set of key functions that specify the objective function (or 'fitness'), problem bounds,  

However, before we get stuck into writing our own problem class, we will first use a ready-defined problem class, the GECCO2017 problem. This problem was used to generate the results in [Efficient Sampling When Searching for Robust Solutions](http://wrap.warwick.ac.uk/112798/). It defines the evolutionary methods needed to create new individuals and 'getter' methods for the various bounds of the problem. All we need to do is pass our objective function (or 'fitness' function) and various problem-specific parameters to the GECCO2017 class. All the following example code can be found [here](https://github.com/EPCCed/pyrobust-examples/blob/master/pyrobust_1d_example.py)

```


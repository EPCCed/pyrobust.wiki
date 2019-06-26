Python implementation of various robust optimisation methods, as described in: _[On the Exploitation of Search History and Accumulative Sampline in Robust Optimisation](https://ore.exeter.ac.uk/repository/handle/10871/27155)_ by K. Alyahya, K. Doherty, O. E. Akman and J. E. Fieldsend, GECCO ’17 Companion, July 15-19, 2017.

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


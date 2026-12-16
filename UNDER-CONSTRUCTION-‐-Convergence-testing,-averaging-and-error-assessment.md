# Motivation
When running the SOLPS-code in its coupled version with EIRENE, residuals do not decrease monotonically as you would expect from the B2.5 finite volume solver. Instead the residuals obtained with `plot_residuals`get noisy due to the statistical errors in the sources that inherently come from the Monte Carlo approach in Eirene, as shown in the figure below. Also plasma parameters and other quantities of interest (QoIs) feature the same noisy characteristics, and might hide transient features. Some time dependent quantities can be obtained from the netcfd file b2time.nc by using `2dt tesepm`, `2dt nasepi`, or `2dt nasepa`, which will plot the time evolution of the electron temperature at the midplane and the separatrix, the ion densities at the inner strikepoint and the ion densities at the outer strikepoint. All available quantities are listed in Appendix E of the ITER manual. 

More importantly, simulation results read out from a single end iteration are less accurate than results that are averaged out over iterations. This was proven in the work by K. Ghoos _[include ref ]_ and in the report by M. Baelmans _[include ref ]_. **Not using the averaged results means that you throw away relevant data from your runs.** 

_To be done: Show a picture from residuals in initial phase +  a figure of some time dependent quantities._

In the following sections we will lead you through the convergence monitoring and averaging procedure 

# Convergence testing and averaging

## Monitoring the end of the initial phase of your run - running batch averages

Before starting the averaging procedure, it is best to check whether your run is already reaching the statistically steady-state. If you start averaging too early, the average will take the solutions from the initial (transient) phase into account which renders the averaged solution less accurate than when starting after this initial phase is over. 

### Input for B2.5

To check whether the initial state is over, you can run with batch averaging switched on. This means that while iterating results are averaged during a fixed number of iterations in a so-called batch. This is performed on the run without altering your iterations. 

The batch averages can be switched on in **b2mn.dat** with:
> 'b2mndt_av'                         '0'    # Not computing running averages yet

>'b2mndt_av_ntim_batch'               '500'              # Computing batch averages over x iterations (default is x=500)

>'b2mndt_av_batch_all'                '0'               # Use standard output (default); 1 is expert output (see report _ref_)

### Input for EIRENE

Also the EIRENE input-file needs to be checked, as it is important to have switched off correlated sampling and have randomized seeds. To this end, the **input.dat** file needs to have NLCURR set to zero to switch correlated sampling off. This is done by putting in the 3rd line of block 1, the 5th logic to false (**F**):
>  *** 1. Data for operating mode

>     -1     1    90 30800     1     1     0     1     0

>     -1     1     0     1     1     9     1     0     1

> TFFT**F** FFFFF TFFTF F

Also all seeds for the particle trajectories need to be randomized. This means that a negative number for NINITL needs to be set in the 3rd row of each primary source. As an example this is done below for the second integer in the 3rd row of the volumetric recombination source for D:
>*** 7. Data for primary sources, nstrai strata

>     6

>     6     6     6     6     6    -1

> 5.00000E-01

> *  6 : Volumetric recombination D

>FFFFF

>  7000    **-1**     6     1     0
>  1.00000E+00 0.00000E+00     0     0     0     0     0     0     0     0

In case the time-dependent and nonlinear options in block 13 are used the ININTL_READ parameter needs to be set to a negative number too. Similarly to the ININTL parameter in block 7, it will provide random number seed for “time-strata”. For illustration this is done in the example below, even if this block is not in use:

>*** 13. Data for nonlinear and time dep. option

>     0    **-1**

### Check the time evolution of the batch-averaged quantities

After running the SOLPS-ITER code with the batch averaging and random-noise seeds on, the averaged quantities together with its standard deviation can be obtained from the netcfd file b2batch.nc by using `2dt_av tesepm_av` and `2dt_av tesepm_std`, `2dt_av nasepi_av` and `2dt_av nasepi_std`, or `2dt_av nasepa_av` and `2dt_av nasepa_std`, etc. It should be noted that the standard deviation of these variables are a serious underestimation of the statistic error of the variable, due to the fact that the plasma variables at subsequent iterations are not independent and identically distributed samples, as is required to determine the statistic error of such a plasma variable. How to determine the statistical error will be explained in the last section.

_to be done: tell what to check_
_to be done: give some more information on the batch averaging and on the std-values and how they depend on the batch numbers of iteration_


## Compute running averages for achieving more accurate results

Once the batch averaged quantities show a stagnant behaviour, the averaging of all plasma state variables and the sources can start. 

## Input

This is done by adding the following input parameters in the b2mn.dat file: 



# Error assessment

_To do: document how b2ye works_ 
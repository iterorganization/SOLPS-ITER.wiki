# Motivation
When running the SOLPS-code in its coupled version with EIRENE, residuals do not decrease monotonically as you would expect from the B2.5 finite volume solver. Instead the residuals obtained with `plot_residuals`get noisy due to the statistical errors in the sources that inherently come from the Monte Carlo approach in Eirene, as shown in the figure below. Also plasma parameters and other quantities of interest (QoIs) feature the same noisy characteristics, and might hide transient features. Some time dependent quantities can be obtained from the netcfd file b2time.nc by using `2dt tesepm`, `2dt nasepi`, or `2dt nasepi`.     

_To be done: Show a picture from residuals in initial phase +  a figure of some time time dependent quantities_

In the following sections we will lead you through the convergence monitoring and averaging procedure 

# Convergence testing and averaging

## Monitoring the end of the initial phase of your run - running batch averages

## Compute running averages for achieving more accurate results

# Error assessment

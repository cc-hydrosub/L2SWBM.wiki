## Open questions:

Why are the ranges for the outflow of Lake Erie and Ontario so large? With all the measurements that are done on the outflow of these lakes, I would think we should be pretty solid on these numbers. (FS)

Why on Lake Erie does the coordinated outflow always come in at the top of the 95% L2SWBM range? (FS)

How would the different methods of measuring Detroit River flow compare to the L2SWBM ranges of outflow from Lake St. Clair? (FS)

## Results:

--Working with the config file (JPS):--

**If we set Outflow Bias to TRUE**

Outflow estimate ~ Normal(True Value + Bias Term, Precision) # Precision derived from a vague prior

Bias Term ~ Normal(0, Bias Precision) # Bias Precision derived recommendations from Jacob

**If we set Outflow Bias to FALSE**

Outflow estimate ~ Normal(True Value, Precision) # Precision derived recommendations from Jacob

True Value has a prior based on historical data

--End working with the config file (JPS)--



Flow graph using Outflow bias = TRUE:

![](https://github.com/cc-hydrosub/L2SWBM/blob/master/results/Comparison%20of%20coordinated%20outflows%20and%20L2SWBM%20ranges/Flow_absolute-2018.png)

Flow graph using Outflow bias = FALSE (sorry the scales aren't exactly the same):

![https://github.com/cc-hydrosub/L2SWBM/blob/master/results/201903_NoOutflowBias/Flow_absolute_2018.png](https://github.com/cc-hydrosub/L2SWBM/blob/master/results/201903_NoOutflowBias/Flow_absolute_2018.png)
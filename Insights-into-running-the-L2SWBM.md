
## Open Questions:

Can we adjust the bias of certain components of the model (ie. lake outflow)? (FS)
- Not at the moment, but Joe will put this on his Todo list (FS)

How does changing the dH uncertainty impact results? (LMF)

Is it better to use all available inputs when running the model or eliminate values or complete data sets if we think they might be too problematic? See the May 2018 Lake Ontario Runoff example. (LMF)

How is using GLERL's HMD as the data to form the priors influence the model results? Should we be using something else? (LMF)

If we use L2SWBM to get a time series of coordinated values for NBS (and components), the advantage is that we have uncertainty, but how do we use the uncertainty? (DCA)

Is it really better than uncertainty provided by an ensemble of RNBS? (LMF)

If we run L2SWBM on an annual basis, for example, do we then go back in time to reproduce historical data for new coordinated values? Does this end up propagating into changes in how we use coordinated data (e.g. studies for the boards)? In theory, we should be adaptable to using new data as things advance, but are we really set up for this kind of flexibility? (LMF)

What does L2SWBM know about residual NBS? (LMF)

If we use L2SWBM median value, for example, for a coordinated supply sequence, then what kind of metadata goes into a file header? How do we practically explain how we computed NBS? (LMF)

L2SWBM gives us credible intervals for P, R, E, Qin, Qout, and dS, but we need NBS. Is it appropriate to add the 5% P, 5% R, 5% E to get 5% NBS? Maybe not if the 5% P, 5% R, and 5% E are not correlated. (LMF)

## Results:


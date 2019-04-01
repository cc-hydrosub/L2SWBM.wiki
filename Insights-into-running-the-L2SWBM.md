
## Open Questions:

Can we adjust the bias of certain components of the model (ie. lake outflow)? (FS)
- Not at the moment, but Joe will put this on his Todo list (FS)

How does changing the dH uncertainty impact results? (LMF)
- Changing the uncertainty changes the distribution used for sampling. It is still a normal distribution, so the tails still stretch to infinity, but the likelihood of sampling within that uncertainty is higher. (LMF)

Is it better to use all available inputs when running the model or eliminate values or complete data sets if we think they might be too problematic? See the May 2018 Lake Ontario Runoff example. (LMF)

How is using GLERL's HMD as the data to form the priors influence the model results? Should we be using something else? (LMF)
- The prior is used to determine the true value. We should be looking into either changing the priors or adding an uncertainty for all components like we do with outflow. (LMF)

If we use L2SWBM to get a time series of coordinated values for NBS (and components), the advantage is that we have uncertainty, but how do we use the uncertainty? (DCA)
- From 4/1/2019 phone call, it sounds like there could be some approach to propagating the uncertainty in NBS to uncertainty in the products that we derive from NBS (e.g. impacts of plans) (LMF)

Is it really better than uncertainty provided by an ensemble of RNBS? (LMF)

If we run L2SWBM on an annual basis, for example, do we then go back in time to reproduce historical data for new coordinated values? Does this end up propagating into changes in how we use coordinated data (e.g. studies for the boards)? In theory, we should be adaptable to using new data as things advance, but are we really set up for this kind of flexibility? (LMF)
- Similar to above, we should be able to adapt tools to incorporate uncertainty (LMF)

What does L2SWBM know about residual NBS? (LMF)
- Nothing, except for Lake St. Clair.

Would there be benefit to developing an alternative water balance model closure model that uses RNBS instead of the components? The water balance would be: NBS = Qout - Qin + dH + E. In this case, RNBS would form the prior for NBS. (LMF)

If we use L2SWBM median value, for example, for a coordinated supply sequence, then what kind of metadata goes into a file header? How do we practically explain how we computed NBS? (LMF)
- include a short description in the header with a link to the GitHub page (LMF)

L2SWBM gives us credible intervals for P, R, E, Qin, Qout, and dS, but we need NBS. Is it appropriate to add the 5% P, 5% R, 5% E to get 5% NBS? Maybe not if the 5% P, 5% R, and 5% E are not correlated. (LMF)
- From 4/1/2019 call, no we can't just add the components, but Joe has adapted the code so that it computes NBS from components that are sampled, and provides the NBS as output (LMF)

## Results:


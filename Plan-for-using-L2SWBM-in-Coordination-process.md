## 1. Identify alternative approaches to running L2SWBM.
Note that some of these would require significant coding to either adapt the current L2SWBM for alternative configurations or to create alternative models. 
1. Run L2SWBM as we have been doing
    * Use GLHMD as dataset for priors
    * Use all datasets for likelihood functions
    * Use dH uncertainty (LMF has been using 5 mm)
    * Don't include bias term in analyzing outflow estimate inputs
    * Results are P, R, E, dS, Qin, Qout, Div for all but St. Clair, which outputs NBS, dS, Qin, Qout
2. Run L2SWBM as in approach (1), but remove data that we don't like (similar to May 2018 Lake Ontario Runoff experiment)
3. Run L2SWBM as in approach (1), but use alternative priors.
4. Run L2SWBM using a two-step approach:
    * Run as in approach (1)
    * Run again, but this time use the output from the first run as priors (or likelihood functions?)
5. Run L2SWBM using NBS, rather than components. 
    * Run an alternative version of L2SWBM that has the water balance equation NBS = Qout - Qin + dH +-DIV.
    * Then another alternative version of L2SWBM that closes the water balance NBS = P + R - E to get components. In this run, use the NBS from the first run as the prior.
    ** Lauren talked with Drew about this concept. It sounds like it will be worth investigating running the model using NBS for the water balance equation, but he recommends not making it a 2-step process as described above. Instead, he suggests sampling from two equations at the same time (nested structure). The two equations would be dH = NBS + Qin - Qout +-Div  + error and NBS = P + R - E.
    *** (JPS) So we would have:
    **** y_dH ~ N(dH, prec)
    **** dH = NBS + Q_i - Q_out +/- D + error
    **** y_NBS_n ~ N(NBS + bias?, prec)
    **** NBS = P - E + R + error
    *** (JPS) Thoughts:
    **** Directed Acyclic Graph is maintained, so its doable
    **** What would inform NBS in terms of observations/independent estimates? If they're going to be the sum of P, E, and R from the available models, and we feed the same observations of P, E, and R into the independent components, do we believe there'd be an issue there?
    **** End of day:  I'll set half a day aside to make this model version 3.1, and any minor tweaks thereafter will be version 3.11

## 2. Run the L2SWBM using approaches/models identified in (1). Evaluate, for each experiment:
1. How well does the model close the water balance?
2. How does uncertainty change/shift among water budget components?
3. Are results reasonable, considering current understanding of water balance components (e.g. Lake Ontario May Runoff example)?

## 3. Based on the analysis of alternative approaches, develop procedure for coordinating data on an annual basis
1. Do we just choose the "best" approach based on the analysis and agree to run it that way for coordination purposes?
2. How do we handle data that change (version control?)
3. Do we change how results are communicated?
4. Does evaluating results from routine annual coordination runs of L2SWBM become a primary focus of our spring Hydrology Subcommittee meetings, so that the end result is a final coordinated NBS to present to the CC each spring meeting?
5. Do we need to write a "plain language" summary for the model results that we share with the public? (in addition to including a link to the papers that Drew/Joe wrote and potentially this GitHub site)
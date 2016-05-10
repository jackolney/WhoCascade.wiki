### Actions resulting from meeting on 05/04/16

1. Weighting the model to account for different sizes of datasets - **Done**
    - Where N is the number of data points in a specific dataset.

        > `(data - model)^2 / N`

2. Use estimates from KAIS2012 to specify the number of PLHIV who are diagnosed - **Done**
    - According to KAIS2012, 46.9% of PLHIV were aware of their serostatus in 2012.
    - Extrapolated this value to all other years (red weight), while KAIS2012 data point is green.
    - Unfortunately, this throws up an error that now our estimates of PLHIV in Care are _HIGHER_ than PLHIV Diagnosed in 2010 and all years prior to 2015.
        - Handling this by leaving it in, and allowing the model to find a best way through this, as the model is structurally constrained to prevent this from occurring.
        - **Hope this is a pragmatic way forward**

3. PLHIV estimates for all years are from Spectrum; however, our projection file (2010 - 2014), differs from that provided by Kenya - **Done**
    - The PLHIV estimate given by Kenyan team is _way_ higher than our Spectrum projection file.
    - Revert to using our 2015 estimate here.

4. Jeff raised the point of why we believe the 2010 data, but then are saying we don't necessarily believe the 2015 data? **Done**
    - Good point, and in reality, we should be suspicious of both, so we will estimate starting positions about the 2010 data.
    - For each random draw of parameter sets, we will seed the model with values within a range around the 2010 data.
        - Currently LHS between 0.5 and 1.5 of the 2010 estimates. **Done**
        - Could switch to drawing normally distributed deviates? (sd = ?)
    - Do we assume the relationship between cascade 'bars' are fixed? For instance, do we allow the estimate of PLHIV Diagnosed to be < PLHIV in care?
        - The consequence for the model is that a category may get a negative value. For instance:
            - `'PLHIV Diagnosed but not in care' = 'PLHIV Diagnosed' - 'PLHIV in Care'`
            - Although this does not impact cascade bar results?
            - I think we do _want_ this randomness, it allows the model to try and make sense of all the noise in the data.
                - Although, it does result in this negative trend in calibrated estimates of PLHIV.

5. Re-weight calibration - **Done**
    - 100% for green
    - 50% for amber
    - 10% for red

    Where `w` is the calibration weight in the below equation and we weight individual data points within data sets:

    > `((data - model)^2 * w) / N`

6. Switch to running a tonne of iterations, and only picking results that fall under _x_ - **Done**
    - Need to define _x_.
        - _x_ is defined as total error per simulation `<1e11`. 100 results fall under this, in about 2k simulations.
    - Otherwise we are just picking the best of a bad bunch.
        - Although, we could still have 'bad' results with the current approach.

7. Conversion of projection results to NUMBERS, not rates? (as requested by countries) - **Done**

8. Feed into progression model and demo to everyone by end of next week. - **Done**

9. Need to think a little bit about what 'users' are going to enter into the model vs. what the model is _providing_ them.

10. Pipe LTFU persons from calibration model into projection model. - **Done**
   - As before we were just assuming _zero_ persons LTFU in 2015, clearly unrealistic.

11. When we are simulating a range of interventions impacting care, I will be simulating several thousand permutations of interventions (n=4,096). Am I to also simulate each simulation parameter set with each of the hundred or so parameter sets produced during calibration?
   - 4096 * 100 = 409,600 simulations.
   - Hesitant about making the model too sluggish if I ran all these simulations.
   - Currently, 4,096 simulations takes about 40 seconds. So extrapolating that, about 66 minutes for ~400,000 simulations.
   - For now, I'll take the mean value of each parameter derived from the 100 calibration runs, use that as the baseline and compare all interventions runs against that.

---
### General Queries

1. Parameter ranges?
    - How do I pick sensible bounds for parameters?
        - Currently, I have a default value (taken from the AMPATH cascade model), and I set the max and min values by multiplying the default by 5 (max) and 0.1 (min).
    - How do I pick sensible bounds for initial values of the model?
        - Currently, I set a minimum of 90% and maximum of 110% of the 2010 estimates and randomly sample using LHS to pick values.
        - Could switch to normally distributed values?

2. Need to rethink optimisation output.
   - How can we best display it?
       - I'm thinking a variation on a heat map to illustrate the changes required to improve population health.
   - # of additional persons needing to be tested etc.? (this was a request from several countries in Marrakech)
       - Keen to have a solid value for how many additional diagnoses, how many additional persons must be initiated onto ART etc.

---
### Data Explanation

- 'PLHIV in Care' estimate for 2015 is way higher than in other years. This is because the Kenyan team gave us an absolute number of persons in care in 2015. We calculated that this equates to 57% of PLHIV being engaged in care in 2015. We then multiplied estimates for PLHIV by 0.57 to arrive at estimates for PLHIV in care for the years 2010 to 2014.
    - An issue arises because the Spectrum projection files used by the Kenyan team for providing estimates for PLHIV differ from our projection file. As a result the Kenyan estimate for PLHIV in 2015 is much higher than our estimate (as explained above). If we then compare the '# of PLHIV' to the '# PLHIV in care' using the Kenyan estimates we find that **57%** of PLHIV are in care in 2015. However, if we use the '# of PLHIV' from _our_ projection file, we find that **67%** of PLHIV are in care in 2015.

- 'PLHIV in Care' estimate for 2010 is higher than 'PLHIV Diagnosed'. This is discussed in point 2 above, but stems back to the 2012 KAIS data. In 2012, KAIS estimated that 47% of PLHIV were diagnosed. As we lacked estimates from all other years we assumed this held true for all other years. However, from the point above, we estimate that 67% of PLHIV were in Care across all years, so the initial estimates suggest that 20% more persons were in care than were diagnosed. This is simply not possible, and the model obviously accounts for the fact that these are a rough guess (assigning them 'red' weights, 10%). Calibrated output are always correct, due to the structural constrains imposed by the model, so I don't think this is anything to worry about, just something to note.

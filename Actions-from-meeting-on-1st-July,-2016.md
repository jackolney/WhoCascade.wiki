### Calibration

- Omega (ART dropout rate) should be no more than `0.05 py^-1` - **Done**

- Go through all model parameters and tighten up priors (they should be reasonable, as in most cases, like ART dropout, they are sans data) - **Done**

- 1000 parameter sets for good simulations. - **Done**
    - Maybe suggest 100 as good for sample simulations
    - Info box explaining this?
    - Have included an "optimise calibration for: speed or quality" button which do some pre-set calibration stuff

- We would expect parameter distributions to be uniform (as LHS is uniformally sampling) - **They are**

- Check weights: **[SEE HERE](https://github.com/jackolney/WhoCascade/issues/12)** **Done**
    - Try all data RED
        - With all red, then total errors will be smaller so more will be accepted.
    - Try all data GREEN
        - With all green, then fewer simulations will be accepted as total error will be larger.

- Ensure that we are getting a better fit to data in Kenya, Tanzania and Zimbabwe (all countries really). - **Done**

- Consider moving to to a calibration method where we learn from experience (perhaps leave until end of checklist and then revisit)
    - Homebrew bayesian inference.
    - Some sort of functions that put a Gaussian on the parameters that were good fits and then re-sample and iteratively get a better fit.
    - Could have a hand vs. automatic calibration methods (still just an idea)

---

### Setup - **Done**

- Allow the user to either click on a country, or 'create' one. - **Done**
    - This means that they do can any key population or sub-national estimate.

- From the 'Maps' page: - **Done**
    - User can enter country name.
    - Enter incidence info.
    - Enter CD4 distribution info
    - Enter Treatment Guidelines
    - Enter all the information that the model requires as a bare minimum to get off the ground.

- Possible extension, allow countries on map to be 'edited' - **Done**
    - i.e. enable mission control buttons and present `MasterData`, allow it to be modified / added to.
    - Thereby allowing any country to manipulate preset values
    - Might be useful to be viewing reference / source columns here? - **Done**

--- 

### Optimisation Changes

- Ideally want to be able to carry through all our 'accepted' parameter sets from calibration to optimisation.

- Speak to Rich to see if there are any major bottlenecks in the app that are causing lag.

- Rather than just taking the best fitting parameter set:
    - Take the 50 best fitting parameter sets.
    - Or the best fitting set, PLUS a random selection of others
    - Need to have some method of assessing the uncertainty in our parameters during optimisation.

- _Speed it up_ ... _it's fast enough_

- Reduce number of 'strengths' to TWO: - **Done**
   - LIGHT & HEAVY.
   - Then interpolate to find the solution, as we only taking random samples of a parameter space.

- Identify frontier algorithmically (health production function):
   - If we have a cost / impact plot, then we could 'search' i.e. for each impact level, identify the lowest cost.
   - For the lowest cost and impact point, assess the _gradient_ of lines to next point. Pick the point with the highest gradient.
   - Idea being is that we want to find the right set of interventions that get us _just_ over 90-90-90, not exceed it.
       - We find the parameters that get us just over it, and then just under it and then interpolate (take an average of results) between them.

- Optimisation valueBoxes need to just go up to 90% because they are illustrated an interpolated view of hitting each 90.

- When running optimisation with multiple 'best-fitting' parameter sets. Should we:
    - Calculate frontier and interpolate the changes required for EACH parameter set to achieve 90-90-90, well 0.9^3 as we need a singular target.
    - Throw it all in one messy plot and then identify frontier and look at changes, blur beautifully with alpha channels (hide in a collapsed box)
    - Illustrate average changes required to care and the cost of doing so to the user.

**DONE**

---

#### Optimisation Thoughts

- Optimisation yields thousands of results (due to implementing interventions), and this is repeated over our calibration parameter sets (10% of those, by default).

- For each set of parameters, we can identify the cost-frontier; but, not all parameter sets allow us to achieve 90-90-90. How do we handle this?
    - Do we just take a subset of parameter sets that allow us to achieve 90-90-90 through interventions?
    - Additionally, many scenarios over shoot 90%, while some only just hit 90%
    - If we aim to identify the parameters that allow us to achieve 'just above' 90% and just below.. thereby allowing us to interpolate the parameter set that will achieve 90-90-90. Do we do this independently for EACH 90? Or just for an aggregate? Perhaps focus on 0.9^3 = 0.729?
    - Do we interpolate parameters? And then run a simulation to ascertain the impact on health outcomes and what changes in care that requires? (additional #'s linked to care etc.?)
    - Or, do we interpolate the changes to care? and just estimate what they would be?
    - Finally, repeat this process for ALL parameter sets and take an average?

- _What I have done:_
    - _For each parameter set, test all interventions (two strengths), calculate the cost-frontier of cost vs. impact (makes for a pretty plot)._
    - _For each parameter set, plot changes required in diagnosis vs. impact in terms of % viral suppression by 2020. Calculate frontier and interpolate to identify the changes required to achieve 73% viral suppression._
    - _Repeat for parameter sets and present an average_
    - _Repeat for all indicators._

--- 

### Results in General

- Check 95% CI calculation, the intervals look _way_ too small. - **Done**

- Colours of valueBox's should adhere to a consistent scheme throughout (don't mix colours and meanings etc.) - **Done**

---

### Other To Do

- Update 'traffic light' weights with information provided by Brian Rice et al. - **Done**
    - Still have some questions around whether we apply a single weight for a source irregardless of the indicator? Or have a more detailed for each indicator & source suggest a weight?
    - Results slotted into data-entry section of model. Need to have further discussion around results and implications.

- Investigate linux server issues with generating LaTeX report - **Fixed**

- How should we handle CD4 distribution in 2015? - **Done**
    - Currently query my database of Spectrum projections.
    - The user is asked to either edit this distribution or enter a new one on the CD4-data entry page

--- 

### Catch up with Jeff on 16/08/16

1. Re: [calibration to KAIS 2012 PLHIV Diagnosed data in Kenya](https://github.com/jackolney/WhoCascade/issues/8).
    - Jeff suggested that for each simulated parameter set, I calculate 46.9% of the PLHIV estimate rather than using the exact estimate from Spectrum
    - Alternatively, if I can source the denominator from KAIS 2012, then that would likely be just as good

_My thoughts are that if we let the model calculate 49% of PLHIV for each draw of PLHIV from Spectrum, we will just end up with a big blur during calibration – I don't think it helps us much_

2. On the optimisation results page, instead of showing the 'additional cost of care per year', illustrate the 'business as usual' cost and then the 'cost with changes to care' so that a comparison can be made. - **Done**

3. Keen on reverting to using `optim()` throughout the model. Finding a single set of parameters that fits the data and is used for projections and optimisation.
    - Currently, the CI's are too large, even with large number of accepted parameter sets.
    - Need to have a solid response to countries when, for instance, we show large CI's around empirically quantified values (i.e. # on ART in Kenya).

4. Update Spectrum estimates to using 2016 Projection files. - **Done**

5. What about _two_ data points for a single year and indicator?
    - Currently, model does not incorporate this, but it could.
    - Place on list for future changes?

6. Should the colours of the optimisation result valueBoxes be reversed? - **Done**
    - In other words, the largest change being coloured red?
    - All the same colour now

7. Should we be using the 'top 10% of best fitting parameter sets' much earlier in the model for all projections? - **Done**
    - Now just randomly picking 10% of runs for optimisation

8. Difference between 'Case-based surveillance' and 'Programme data' in Brian's Traffic Light scheme - _Will be asking Brian next week_
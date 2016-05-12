_Some quick notes on the current progress of the model_

## Calibration
- _Data issues_
    1. _**How do we handle [conflicting / non-sensical data](https://github.com/jackolney/WhoCascade/wiki/Actions-from-meeting-on-05-04-16#data-explanation)? (do we continue extrapolating it over time and let the structural constraints of the model sort everything out?)**_

        1. 'PLHIV in Care' estimate for 2015 is way higher than in other years. This is because the Kenyan team gave us an absolute number of persons in care in 2015. We calculated that this    equates to 57% of PLHIV being engaged in care in 2015. We then multiplied estimates for PLHIV by 0.57 to arrive at estimates for PLHIV in care for the years 2010 to 2014.
            - An issue arises because the Spectrum projection files used by the Kenyan team for providing estimates for PLHIV differ from our projection file. As a result the Kenyan estimate for PLHIV in 2015 is much higher than our estimate (as explained above). If we then compare the '# of PLHIV' to the '# PLHIV in care' using the Kenyan estimates we find that **57%** of PLHIV are in care in 2015. However, if we use the '# of PLHIV' from _our_ projection file, we find that **67%** of PLHIV are in care in 2015 (this is what we have used).

        2. 'PLHIV in Care' estimate for 2010 is higher than 'PLHIV Diagnosed'. This is discussed in [point 2 here](https://github.com/jackolney/WhoCascade/wiki/Actions-from-meeting-on-05-04-16), but stems back to the 2012 KAIS data. In 2012, KAIS estimated that 47% of PLHIV were diagnosed. As we lacked estimates from all other years we assumed this held true for all other years. However, from the point above, we estimate that 67% of PLHIV were in Care across all years, so the initial estimates suggest that 20% more persons were in care than were diagnosed. This is simply not possible, and the model obviously accounts for the fact that these are a rough guess (assigning them 'red' weights, 10%). Calibrated output are always correct, due to the structural constrains imposed by the model, so I don't think this is anything to worry about, just something to note.

    2. _**How we handle country treatment guidelines (as we don't capture WHO Stages in this model)**_
        - Currently just going by the CD4 thresholds (although many countries specify that if WHO stage IV can initiate immediately, might mean that we are underestimate ART scale up)

    3. _**Data sources ([traffic light development](https://github.com/jackolney/WhoCascade/wiki/%22Traffic-Light%22-%E2%80%93%C2%A0Data-Classification))**_

    4. _**Calibration Parameter Ranges**_
        - How do I pick sensible bounds for parameters?
            - Currently, I have a default value (taken from the AMPATH cascade model), and I set the max and min values by multiplying the default by 5 (max) and 0.1 (min).
        - How do I pick sensible bounds for initial values of the model?
            - Currently, I use ±10% of the 2010 estimates and randomly sample using LHS to pick values.
        - Calibrated Parameters:

            | Parameter | Description                                                   |
            | ----------| --------------------------------------------------------------|
            _rho_       | Diagnosis rate                                                |
            _q_         | Proportion of individuals linking to care                     |
            _epsilon_   | Linkage rate (then multiplied by _q_)                           |
            _gamma_     | ART initiation rate for diagnosed individuals in care         |
            _theta_     | ART initiation rate for individuals not in care               |
            _kappa_     | Pre-ART dropout rate                                          |
            _omega_     | ART disengagement rate                                        |
            _p_         | Proportion of individuals adhering to treatment at initiation |
            _mu_        | Natural mortality rate                                        |

- Calibration involves running thousands of simulations and picking those with total error under `x`
    - `x` is defined as total error per simulation `<1e11` (adjustable in app)
    - We run simulations until we have 100 parameter sets that give a total error of `<1e11` (adjustable in app)
    - Currently takes a couple of minutes.

- Error bars illustrating maximum / minimum range of results

## Projection

- Error bars displaying max / min range of results
    - Is this too confusing?
    - Could show a 'cloud' of results somehow?

- Usefulness of violin plots on 90-90-90 figure
    - Removed.

- Tabulate results? (in some sort of overlay?)

## Interventions / Optimisation

- Selection of interventions
    - Slider where we adjust the rate?
    - Slider where we adjust the _additional_ number of persons that must be tested / treated etc?
    - Perhaps the intervention 'detail' should be behind a button (as it currently is), and gives you detail about the rates simulated etc. _but_ the user doesn't need to look at that, they can just click `Run` and look at the results.

- Best layout for optimisation wizard? (how should it look?)
    - Should it be dynamic? (query over whether I can get fast enough animations in the sliders to keep up with the number of iterations of the model)
    - Are the sliders on the RHS of the wizard page useful? (currently just dummies, but not sure what they should show?)
    - What do we want to focus on?
        - The 'baseline' projected cascade in 2020
        - The 90-90-90 targets and where we end up if we do nothing (baseline)
        - Incidence / Mortality trajectory?

- How do we display the output?
    - Plot of % achieving Viral Suppression vs. Additional Cost (relative to baseline)?
    - DALYs vs. Cost?
    - [What about this?](https://github.com/jackolney/WhoCascade/wiki/Optimisation-Output-Idea)

## Publishing App

- Currently live on a local shiny-server within DIDE.
    - Questions marks over whether we can point a URL at it (potential security concerns from Imperial, need to discuss with Wes, Chris & Rich)
    - Additionally, only runs one R process so if multiple users are trying to calibrate the model simultaneously, things might grind to a halt.

- Previous version still live on: https://jackolney.shinyapps.io/CascadeDashboard/
    - Only allows one instance (and one user) to be running at any time.
    - Free tier is secure and provides 24 compute-hours per month.

## Development Timeline

- Aiming to be fully finished by Zagreb meeting in September / October

- Demo latest version to WHO sooner?
    - Should keep Daniel and Txema in a loop with regards to progress
    - MeSH involvement on traffic light work?

- When should we start pulling together an accompanying paper?
    - Release of source code and R-packages for running the model (ready)
    - App release too?
    - Pass to country teams?
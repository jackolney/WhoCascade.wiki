_Some quick notes on the current progress of the model_

## Calibration
- _Data issues_
    1. How do we handle [conflicting / non-sensical data](https://github.com/jackolney/WhoCascade/wiki/Actions-from-meeting-on-05-04-16#data-explanation)? (do we continue extrapolating it over time and let the structural constraints of the model sort everything out?)
    2. How we handle country treatment guidelines (as we don't capture WHO Stages in this model)
        - Currently just going by the CD4 thresholds (although many countries specify that if WHO stage IV can initiate immediately, might mean that we are underestimate ART scale up)
    3. Data sources ([traffic light development](https://github.com/jackolney/WhoCascade/wiki/%22Traffic-Light%22-%E2%80%93%C2%A0Data-Classification))
    4. Calibration Parameter Ranges
        - How do I pick sensible bounds for parameters?
            - Currently, I have a default value (taken from the AMPATH cascade model), and I set the max and min values by multiplying the default by 5 (max) and 0.1 (min).
        - How do I pick sensible bounds for initial values of the model?
            - Currently, I use ±10% of the 2010 estimates and randomly sample using LHS to pick values.
        - Calibrated Parameters:

            | Parameter | Description                                               |
            | ----------| ----------------------------------------------------------|
            _rho_       | Diagnosis rate                                                |
            _q_         | Proportion of individuals linking to care                     |
            _epsilon_   | Linkage rate                                                  |
            _gamma_     | ART initiation rate for diagnosed individuals in care         |
            _theta_     | ART initiation rate for individuals not in care               |
            _kappa_     | Pre-ART dropout rate                                          |
            _omega_     | ART disengagement rate                                        |
            _p_         | Proportion of individuals adhering to treatment at initiation |
            _mu_        | Natural mortality rate                                        |

- Error bars illustrating maximum / minimum range of results

## Projection
- Error bars displaying max / min range of results
- Usefulness of violin plots (I think we should remove)
- Tabulate results?

## Interventions / Optimisation
- Selection of interventions
    - Slider where we adjust the rate?
    - Slider where we adjust the _additional_ number of persons that must be tested / treated etc?
    - Perhaps the intervention 'detail' should be behind a button (as it currently is), and does you detail about the rates simulated etc. but that the user doesn't need to look at that.
- Best layout for optimisation wizard? (how should it look?)
    - Should it be dynamic? (query over whether I can get fast enough animations in the sliders to keep up with the number of iterations of the model)
    - Are the sliders on the RHS of the wizard page useful? (currently just dummies, but not sure what they should show?)
- How do we display the output?
    - Plot of % achieving Viral Suppression vs. Additional Cost (relative to baseline)?
    - DALYs vs. Cost?
    - Some sort of heat-map?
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
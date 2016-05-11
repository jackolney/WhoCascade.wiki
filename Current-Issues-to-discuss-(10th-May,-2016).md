## Overarching
- Data issues
    - Calibration: how do we handle conflicting / non-sensical data? (do we continue extrapolating it over time and let the structural constraints of the model sort everything out?)
- App availability
    - Currently live on a local shiny-server within DIDE.
    - Questions marks over whether we can point a URL at it (potential security concerns from Imperial, need to discuss with Wes, Chris & Rich)

## Calibration
- [Traffic light development](https://github.com/jackolney/WhoCascade/wiki/%22Traffic-Light%22-%E2%80%93%C2%A0Data-Classification)
- Error bars illustrating maximum / minimum range of results

## Projection
- Error bars displaying max / min range of results
- Usefulness of violin plots (I think we should remove)
- Tabulate results?

## Interventions / Optimisation
- Selection of interventions
    - Slider where we adjust the rate?
    - Slider where we adjust the _additional_ number of persons that must be tested / treated etc?
- Best layout for optimisation wizard? (how should it look?)
    - Should it be dynamic? (query over whether I can get fast enough animations in the sliders to keep up with the number of iterations of the model)
- How do we display the output?
    - Plot of % achieving Viral Suppression vs. Additional Cost (relative to baseline)?
    - DALYs vs. Cost?
    - Some sort of heat-map?

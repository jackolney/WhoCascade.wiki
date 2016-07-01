_Actions arising from meeting on 12-05-16_

## The Big Goals

1. Model right now doesn't kick up a fuss when we enter non-sensical data. - **Done**
    - Reconfigure model so that it throws up errors when you enter wrong data. - **Done**
         - Action: prevent user from entering 'PLHIV in Care' value that exceeds 'PLHIV Diagnosed' value in 2015.
         - Action: remove assumptions over time for 'PLHIV Diagnosed'.

    - Only test parameter sets that make sense. - **Done**
         - Ignore anything that is going to throw negative values into the `initial()`.


2. Re-run model for Kenya - getting it right.

3. Re-work optimisation UI / display of results. See [here](https://github.com/jackolney/WhoCascade/wiki/Optimisation-Output-Idea) for details. - **Done**

4. Run model for Tanzania

## Under the hood changes

1. Error calculation should not be squared, use absolute difference instead - **Done**
    - **absolute error** `|O - E|` (ignoring signs base::abs())
    - **relative error** `(|O - E|) / O` (error, relative to the thing you are measuring)
    - **relative error normalised by number of measurements** `((|O - E|) / O) / N`

2. Produce a histogram of model fits - just for our internal review of the fitting process - **Done**
    - Attach this to a developer calibration page or something

3. Vary incidence, using range around incidence from Spectrum (can pull the range down from Spectrum) - **Done**
    - PLHIV estimate should be based around Spectrum incidence (can't use prevalence as no HIV-negative individuals)
        - _This is complicated, as we need to vary **incidence** (pulled from uncertainty analysis of Spectrum projections), but also the **initial number of PLHIV**, as that is indicative of prior incidence - so we need both._

4. During calibration, it would be nicer to see the error being less between model and data for 'green' values, than for 'red' values. - **Done**

4. For _**optimisation**_, we should be using our 'best fit' run from calibration (i.e. the run that produced the lowest total model error) - **Done**

5. Traffic light colours should be: **Done**
    - Green = Good
    - Amber = Caution
    - Red = Care / Danger

6. `mu` should not exceed 0.005 (and keep it fixed over time, do not allow calibration to alter it) - **Done**

7. UI simplification - How can we make the interface simple yet still able to convey a complex message? - **Done**
    - Not quite an Apple product, yet.

8. Country selection -> 'pre-loaded data' - **Done**
    - Page will show data that we already have, then a button to 'calibrate' directly, and another to 'enter new data'

9. Jeff keen for us to move away from displaying rates in interventions section. - **Done**
    - Should say testing `x` many more individuals per year.
    - Placing `y` many more individuals onto treatment per year etc.

## Paper Plan


1. **Paper One** - Methods
    - Detailing the model

2. **Paper Two** - Results
    - Here are model results for a whole bunch of countries

### Minor Fixes

- Unified / clear / coherent UI design across all pages - **Done**
    - i.e. don't switch between coloured backgrounds and white backgrounds for help panels on different pages. - **Done**
    - Calibration re-hash of calibration output plot. - **Done**
        - Cascade 2010 is not useful. Separate plots into individual collapsible box's.
    - Optimisation UI re-hash. - **Done**

- If an 'alert' exists, add it to a notification menu on the top right? (create example to test that this works) - **Done**

- Fixed rules for img's during data entry (they change ever-so slightly and it is deeply annoying) - **Done**

- LaTeX Rmarkdown report - **Done**
    - Finish adding detail to it.

- Model Document - **Done**
    - Update model document to reflect new changes and detail what I have done to date.

---

## Catch up with Jeff on 06/06/16

1. Look at why viral suppression is sometimes zero in model calibration? - **FIXED**

2. Calibration Detail, why does it look like there is a negative trend in results? - **FIXED**
    - Show density of results. The max and min really invite criticism. I should be showing the density of results. - **Done**
    - Y-axis limits the SAME across all five plots. - **Done**

3. Why do we overestimate `DX` in 2012 (KAIS, 2012) - [**SOLUTION**](https://github.com/jackolney/WhoCascade/issues/8)
    - I thought it was s_1 to s_7, but it isn't.
    - I thought it was the testing rate being too hight, it isn't.
    - The problem is that by 2015, there are ~1M people in care... but in 2012 KAIS says that only 500k are in care. The model has to reconcile this with a single testing rate.
    - Maybe ignoring preLTFU is the solution? (I'm really not sure though). This makes a _massive_ difference to results, but I am not sure it is correct.
    - Try, de-restricting ART initiation for patients entering through the side-door. i.e. remove treatment guidelines stuff in C/R source code.

4. `optim` to replace calibration? If we are just dumping everything and reverting to our best fit for optimisation?
    - I am not convinced this is the right route forward.
    - Due to the uncertainty around data and the simplicity of the model, I'm not convinced that we can commit to a single parameter set. Sure, one can fit to all the data, but in order to fit to the data the model may have to contort itself into something that is unrealistic. But by blasting thousands of parameter sets at the model, we can see the consensus between hundreds of potentially accurate parameter sets.

5. Can we back calculate to arrive at optimisation outputs and intervention results? - I'm not entirely sure that we can. If we ignored incidence and mortality then yes, but we don't.
    - Also can we speed up the optimisation algorithms? (thus avoiding the reliance on a single parameter set for optimisation)
        - Currently, simulating all permutations of six interventions or four strengths means we simulate `4^6 = 4,096` simulations. I could reduce this to three: `3^6 = 729 (20% reduction)`
    - But if we have to use a single parameter set, shouldn't we be using the _mean_ of all parameter sets that fit, as opposed to the 'best fit'??
        - No, see [this](https://github.com/jackolney/WhoCascade/issues/9) for confirmation. We are _much_ better off using the 'best fit' simulation, and I think it is fine for this type of analysis.

6. Reign in the interventions, sigma 1,000% is crazy. - **Done**
    - Show outputs in terms of what we can achieve per year. 
    - But also think about how many people an intervention can act upon and BE REASONABLE!
        - Set reasonable upper limits for interventions, as a rate, but running in real time to illustrate the # of extra persons tested / treated PER YEAR.

7. Treatment Guidelines - Allow "immediate ART" - **Done** _(also, all treatment guidelines can be changed by the user)_

8. Convert error bars to 95% CI's:
    - Calibration Model - **Done**
    - Projection Model - **Done**

9. Thoughts on whether the SIDE-DOOR should be imposing treatment guidelines on patients entering care? (currently, it does).
    - **Yes, it should be.**

---

## Discussion with Dan K on 30/06/16

1. Check calibration, am I normalising for each indicator? Or doing it by year? - **Correct. Normalising for each indicator**
    - Calibration appears to fit better to PLHIV and PLHIV on ART then other points. Is this because there are 6x more PLHIV and PLHIV on ART points than Diagnosed (in the case of Kenya)

2. Incidence figure. Why is incidence going up?
    - Plot shows `Cumulative # of new infections / time` – is this correct?
    - By 2020, ~50% of PLHIV have been in care but LTFU (usually after ART). This seems too high.
        - Can either allow faster HIV progression amongst persons dropped out (like Andrew does)
        - Or allow persons LTFU from ART to return to ART care.

3. `deSolve::ode()` - current call uses default method `lsoda`, which automatically selects best solver, maybe switching to `rk` or `rk4` might result in a speed increase.
    - Write a toy example to test.
    - Rich says no, `lsoda` allows variable time steps by approximating the Jacobian

4. During calibration, could easily take an initial sample of parameters, then apply a Gaussian to each and sample the parameter space more, to find multiple little bumps. Or alternatively, hunt in a more Markovian fashion.

5. Colours of 90-90-90 projection plot should reflect the poor indicators (i.e. lowest is red, next is amber and the best indicator is green) - **Done**

6. Does our incidence calculation need to include an increase in population size? Otherwise aren't we just assuming a constant background HIV-negative population, we need to allow the transmission probability to increase annually to reflect the increasing population size. In other words, we have `beta*I` but we need an `S/N`
### Model Data Entry

- Save 'MasterDataSet' locally as `.RDS` file - [see here](http://shiny.rstudio.com/gallery/file-download.html) - **Done**
- Open a previously saved `MasterDataSet.RDS` file - [see here](http://shiny.rstudio.com/gallery/file-upload.html) - **Done**

### Calibration

- Ensure that 'calib detail' shows only the selected runs and not ALL runs. - **Done**

- Test simulation with one value i.e. # on ART is GREEN and all others RED - [**SEE HERE**](https://github.com/jackolney/WhoCascade/issues/13)
    - Should see the model zero in on the green value

_reach here by end of day 25th August, 2016_

--- 

### Projection

- Expand x-axis labels in 90-90-90 figure - **Done**

### Optimisation

- Should be picking 10% of parameter sets RANDOMLY. - **Done**

- In 'intervention detail' ensure that parameters are labelled as MAX - **Done**

- If there is a NEGATIVE value, just say ZERO - **Done**

- We want to be showing the **mean and variance (95% CI)** - **Done**

### Interpolation

1. Use the cost vs. impact (VS) figure as our objective function, and identify the frontier along it. - **Done**

2. Then for the two simulations that our target 73% value lies between, infer the result at follows:

    - Take a weighted average of the distance between the two points for each _output_:

i.e. `i = (w_1 * x_1) + (w_2 * x_2) / 2`

`i` = weighted average of the two points
`w_1` = proportional weight of lower inferred point
`w_2` = proportional weight of upper inferred point 

`x_1` = output of lower point
`x_2` = output of upper point

`w_1 = (t_x - t_1) / t`
`w_2 = (t_2 - t_x) / t`

`t` = total distance between two points
`t_1` = point one
`t_2` = point two
`t_x` = inferred point


`t` = total distance between `t_1` and `t_2`

Show the mean `i` across all parameter sets and then calculate and show the variance too.

**DONE**

- Update all data to 2016 UNAIDS projection files. - **Done**

- Can we develop a figure for the thesis out of ALL results of ALL simulations in optimisation? Like a big grid type figure?

---

- Email DLB and Txema to ask that we would like an afternoon on the model. - **Done**
    - Suggest a call in which I can demo the latest version and get their thoughts.
    - Perhaps a training session for 'implementers' at the meeting

---

## Comments from Jeff 26/09/16

- Why do values for Zimbabwe simulation not sum to give 81% on ART by 2020? (0.9^2)
    - Interpolation aims to achieve 73% suppression by 2020. We only aim to hit one target. Identifying a strategy to achieve _all three_ targets is tricky!?

---

# Changes - 27/09/16

- Send documents on Model to Soraya (model and model doc) - **Done**

- Update final cascade figure - **Done**
    - Illustrate errors (95% CI?), rather than stacking bars with low alpha

- UI Update on optimisation - **Done**
    - Add `+` to changes and change colours

-  Fix Nigeria. - **[SEE HERE](https://github.com/jackolney/WhoCascade/issues/14)**
    - Figure out what is causing a bad fit.
    - How can we hack it to make it work?
    - Is it mortality? Is it constant diagnosis? What?
    - Perhaps add some 'under the cover' switches for hacking calibrations a bit more

- Add an `optim` calibration route that replaces the approximate Bayesian thing. - **Created a 'project' in GH to handle these requests**

- Allow 'gaps' in cascade data-review figure - **Done**

- Download Excel spreadsheet of figures - **Done**

---

# Changes from 5th October 2016

- Switch ART retention and Adhernece bars around

- Testing to # of people diagnosed

- Make some assumption regarding positive testing yield, because of the cost testing HIV-negative individuals
    - Come up with proposal for handingjng this, re: Nick Menzies Lancet Global Health paper with Jeff...

- optimisation figure over time

- Calibration to Nigeria.
    - Issue with calibration method, because of the random start points, and the disparity between PLHIV and PLHIV Diagnosed, we end up with many simulations that start with many more than 1M people diagnosed, and this causes issues.
    - Reverting to an `optim()` calibration method will fix this issue, for sure.
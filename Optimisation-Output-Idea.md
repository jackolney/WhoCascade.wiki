A quick brainstorm of a potential upgrade to the existing way that we illustrate the output from optimisation.

_What we are essentially trying to do, is to illustrate (simply), given the data entered into the model, the calibration achieved and the baseline projection (incidence, mortality, 90-90-90), what **changes** can countries make to care that will bring out improved patient outcomes?_

##### Given this:

![](https://github.com/jackolney/WhoCascade/blob/master/assets/images/output-idea-1.jpg)

##### What improvements can we make?

The model can only suggest broad changes to care (upticks in testing, adherence etc), but we can simulate many _thousands of permutations_ of interventions and illustrate _synergies between various combinations_.

##### Currently we just illustrate results in terms of cost and impact, relative to a 'baseline' whereby no changes are made to care:

![](https://github.com/jackolney/WhoCascade/blob/master/assets/images/output-idea-2.jpg)

But, this produces a messy large plot that is not particularly intuitive to the casual user. Besides the values that we are really interested in are those that lie at the **top right**. Those values that gives us _big gains_ (but may require significant upfront investment).

---

### Proposal

**Aim:** Simplify output, and take advantage of the many thousands of intervention combinations that we simulate to show the consensus of most runs.

- My idea is that we pick the simulations that provide either:
    - Big gains at a cost no more than `x`?
    - Gains for a cost per DALY averted of less than `y`?
    - A minimum 'proportion of PLHIV virally suppressed' by 2020 of `z`?

Then with all of the simulations that fall into one of these categories, produce a bar chart with each of the six interventions on the x-axis and on the y-axis indicate whether a particular intervention was used (showing its frequency across all simulations). Additionally, a larger increase in a particular intervention could equate to a bigger notch on the bar.

![](https://github.com/jackolney/WhoCascade/blob/master/assets/images/output-idea-3.jpg)

For example, if we found that 100 simulations of different combinations of interventions resulted in 90% of PLHIV virally suppressed by 2020, the total frequency across all bars would sum to 100, provided that we only simulate interventions individually. But, because we simulate combinations of interventions, the frequency will sum to >100. For every set of interventions tested, if 'HIV-testing' was implemented we add '1' to the 'HIV-testing' bar (perhaps in particular colour); then, if 'linkage' was implemented in that same combination of interventions, we add '1' to the linkage bar. This process is repeated for all 100 simulations. This, as stated above, could be expanded to include whether an intervention was only used a little (rate only slightly increased), or a lot (rate at maximum allowance). What this then gives us is a bar-chart illustrating the frequency of interventions used across the best performing sets of interventions. _**It shows the consensus in the group as to what interventions to recommend to a particular country**_.

Armed with this information we could then make statements like:

_**"Compared to the baseline scenario, if you testing `x` more individuals by 2020, and put `y` more individuals onto treatment then you could achieve 90% viral suppression in the HIV community at a total cost of between `$aSmallAmount` and `$aLargeAmount`"**_
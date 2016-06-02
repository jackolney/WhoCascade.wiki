In this model, we have six interventions, of which we test 10 strengths of each relative to a baseline scenario in which we make no changes to care.

I want to _simply_ and effectively convey the message of which interventions are having the largest impact. This is made difficult because we are not just simulating individual interventions, but also combinations of interventions.

To account for this, we have come up with the below equation to deduce the 'impact' of each intervention (I think it is dimensionless)

![](https://github.com/jackolney/WhoCascade/blob/master/CascadeDashboard/captures/optim-barchart-equation.png)

`r` = rate of a particular intervention

`b` = baseline rate

`v` = viral suppression achieved by model in 2020

`n` = total number of simulations

`i` = intervention

`j`= simulation number

(need to remove i subscript from n I think)
_**Aim: To develop a set of rules that ranks various types of data quantifying the cascade of care into three or more categories: 'red', 'amber' and 'green'**_

These colours represent those of a traffic light and will be used by the model to weight various types of data for the purposes of calibration.

---

## Current status

- The model has a basic framework for the 'traffic light' system built in. This consists of categorising any data entered into three colours (red / amber / green)
- During calibration, the model scores various parameter sets by the margin of error between the model and each data point. This individual error term is weighted according to the colour assigned to the relevant piece of data.

| Colour | Weight |
|--------|--------|
| Green  | 1      |
| Amber  | 0.5    |
| Red    | 0.1    |

- This weighting system allows the model to focus on any 'green' data, consider 'amber' data and only be slightly influenced by 'red' data.
- The intent of this system is to allow potentially conflicting data to be coerced into a coherent scale that can easily be interpreted by the model.


---

## Work Required
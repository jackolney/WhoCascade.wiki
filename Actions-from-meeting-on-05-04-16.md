### Actions resulting from meeting on 05/04/16

1. Weighting the model to account for different sizes of datasets - **Done**
    - (data - model)^2 / N
    - Where N is the number of data points in a specific dataset.

2. Use estimates from KAIS2012 to specify the number of PLHIV who are diagnosed - **Done**
    - According to KAIS2012, 46.9% of PLHIV were aware of their serostatus in 2012.
    - Extrapolated this value to all other years (red weight), while KAIS2012 data point is green.

3. PLHIV estimates for all years are from Spectrum; however, our projection file (2010 - 2014), differs from that provided by Kenya.
    - The PLHIV estimate given by Kenyan team is _way_ higher than our Spectrum projection file.
    - Revert to using our 2015 estimate here.

4. Jeff raised the point of why we believe the 2010 data, but then are saying we don't neccessarily believe the 2015 data?
    - Good point, and in reality, we believe neither, so we will estimate starting positions in ranges around the 2010 data.
    - For each random draw of parameter sets, we will seed the model with values within a range of the 2010 data.

5. Re-weight calibration - **Done**
    - 100% for green
    - 50% for amber
    - 10% for red

6. Switch to running a tonne of iterations, and only picking results that fall under _x_
    - Need to define _x_

7. Conversion of projection results to NUMBERS, not rates? (as requested by countries)

8. Feed into progression model and demo to everyone by end of next week.

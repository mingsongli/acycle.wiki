
This function generates an age model file from a filter output data file. 

**Steps:**

1. Assuming the filtering wavelength generates a filtered `35` m cycle series. The `35` m cycles are assumed to be `405` kyr long eccentricity cycles. This filtered data file should be selected.

2. Select **Timeseries** --> **Build Age Model** menu

3. In the pop-up window, enter `405` and `1`, and click `OK` button. This generates a new age model series via assigning every peak of `35` m cycles as **peaks** of the `405` kyr cycles.

New file name: `*-agemodel-405-max.txt`

means an age model file using filtered wavelength peaks as 405 kyr 

![](https://github.com/mingsongli/acycleFig/blob/master/chapter4/4.7.time-agemodel.png)
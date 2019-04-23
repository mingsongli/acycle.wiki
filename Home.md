![logo](https://github.com/mingsongli/acycleFig/blob/master/default_icon_1024-git.gif)

### Acycle v1.1: time-series analysis software for paleoclimate research and education

_Wiki updated on April 13, 2019_

> Highlights
> * Acycle is signal processing software for paleoclimate research and education
> * Many of the functions are specific to cyclostratigraphy and astrochronology
> * Acycle includes models for sedimentary noise and sedimentation rate
> * A fully implemented graphical user interface facilitates operator use

---
## What they say

![](https://www.eaps.purdue.edu/images/people/faculty/ogg1.jpg)
* **Dr. [James Ogg](https://www.eaps.purdue.edu/people/faculty-pages/ogg.html)** (Professor, DEPT. EARTH, ATMOS. & PLANET. SCI., Purdue University, USA):

    > "Mingsong Li's _**Acycle**_ software enables us to quickly analyze the potential of new outcrops and boreholes, and then to determine the sedimentation rates and elapsed time. His _**Acycle**_ software will become the standard tool for time-scale applications by all international workers."

* **Dr. [Paul E. Olsen](https://eesc.columbia.edu/faculty/paul-e-olsen)** (Professor of Earth and Environmental Sciences, Columbia University; Member, National Academy of Sciences of the USA):

    > Not only is this software powerful and effective, it is also simple to use and therefore benefits researchers and at all levels within the paleoclimatology community, from novices to experts.

* **Dr. Arsenio Muñoz de la Peña** (Professor, Department of Analytical Chemistry, University of Zaragoza, Spain):

    > "Thank you very much and congratulations for the _**acycle**_ software. I am using it and it is very very useful
and interesting."

* **Dr. Marco Franceschi** (Professor, Department of Geosciences, University of Padova, Italy):

    > Dr. Li’s software is being immensely valuable to my work. Some of the stratigraphic series I am studying display a prominent cyclicity, but were deposited in contexts characterized by relevant changes in sedimentation rates and often lack accurate geochronological constraints. _**Acycle**_ has been designed specifically for dealing with similar cases, by tackling them with a rigorous statistical approach, and therefore is providing an invaluable tool for their investigation.
    
* **Dr. Xu Yao** (School of Earth Sciences, Lanzhou University, China):

    > I am working on cyclostratigraphy and paleoclimate study of ancient strata and rocks (270 million years ago) with assistance from _**Acycle**_ software. I also introduced this software to my colleagues whose research areas are paleoclimate implications of Quaternary loess (several thousand years ago). My colleagues have given me really good feedbacks about _**Acycle**_ software. 
    
* **Dr. Christian Zeeden** (IMCCE, Observatoire de Paris, France):
    > Dr. Li’s software is novel and valuable in this context, especially because it facilitates the easy application of otherwise complex calculations.


* **Dr. Nicolas R. Thibault** (University of Copenhagen, Denmark):
    > "I’ve been playing a lot with the excellent _**Acycle**_ package for Matlab that Mingsong developed. Congratulations, this is a very nice interface that simplifies a lot our work and makes it truly faster to analyse a time-series."

---
### _Acycle_ has been used in
*   > Li, M., Hinnov, L.A., Huang, C., Ogg, J.G., 2018. Sedimentary noise and sea levels linked to land–ocean water exchange and obliquity forcing. Nature communications 9, 1004. https://doi.org/10.1038/s41467-018-03454-y
*   > Li, M., Kump, L.R., Hinnov, L.A., Mann, M.E., 2018. Tracking variable sedimentation rates and astronomical forcing in Phanerozoic paleoclimate proxy series with evolutionary correlation coefficients and hypothesis testing. Earth and Planetary Science Letters 501, 165-179. https://doi.org/10.1016/j.epsl.2018.08.041
*   > Chen, G., Gang, W., Liu, Y., Wang, N., Guo, Y., Zhu, C., Cao, Q., 2019. High-resolution sediment accumulation rate determined by cyclostratigraphy and its impact on the organic matter abundance of the hydrocarbon source rock in the Yanchang Formation, Ordos Basin, China. Marine and Petroleum Geology 103, 1-11. https://doi.org/10.1016/j.marpetgeo.2019.01.044
*   > Li, M., Huang, C., Ogg, J., Zhang, Y., Hinnov, L., Wu, H., Chen, Z.-Q., Zou, Z., 2019. Paleoclimate proxies for cyclostratigraphy: Comparative analysis using a Lower Triassic marine section in South China. Earth-Science Reviews. https://doi.org/10.1016/j.earscirev.2019.01.011
*   > Shi, J., Jin, Z., Liu, Q., Zhang, R., Huang, Z., 2019. Cyclostratigraphy and astronomical tuning of the middle eocene terrestrial successions in the Bohai Bay Basin, Eastern China. Global and Planetary Change 174, 115-126. https://doi.org/10.1016/j.gloplacha.2019.01.001
*    > Lu, Y., Huang, C., Jiang, S., Zhang, J., Lu, Y., Liu, Y., 2019. Cyclic late Katian through Hirnantian glacioeustasy and its control of the development of the organic-rich Wufeng and Longmaxi shales, South China. Palaeogeography, Palaeoclimatology, Palaeoecology. https://doi.org/10.1016/j.palaeo.2019.04.012
---

![gui](https://github.com/mingsongli/acycleFig/blob/master/Fig.1-GUI.jpg)

![structure](https://github.com/mingsongli/acycleFig/blob/master/Fig.2-design-201902.jpg)

## Typical procedures

The identification of potential astronomical signals in paleoclimate data series using _Acycle_ involves the following steps: 

1. Users must formulate the data in an [input format accepted by _Acycle_](https://github.com/mingsongli/acycle/wiki/3.-Getting-Started#36-data-requirement) ([examples](https://github.com/mingsongli/acycle/wiki/4.5-Basic-Series#examples)). 
2. Original data may need [sorting, removing empty values, or averaging multiple values](https://github.com/mingsongli/acycle/wiki/4.6-Math#sortuniquedelete-empty) assigned to the same depth (time). 
3. The data must be [interpolated](https://github.com/mingsongli/acycle/wiki/4.6-Math#interpolation) to a uniform sampling interval ([example](https://github.com/mingsongli/acycle/wiki/Examples#step-3-interpolation)).
4. [Detrending](https://github.com/mingsongli/acycle/wiki/4.7.1-Detrending) is usually useful ([example](https://github.com/mingsongli/acycle/wiki/Examples#step-4-detrending)).
5. [Power spectral analysis](https://github.com/mingsongli/acycle/wiki/4.7.3-Spectral-Analysis) is used to identify dominant frequencies. Fitting a [red noise model](https://github.com/mingsongli/acycle/wiki/4.7.3-Spectral-Analysis#6-red-noise-panel) to the background spectrum can help to determine which spectral peaks are significantly different from noise ([example](https://github.com/mingsongli/acycle/wiki/Examples#step-5-power-spectral-analysis)).
6. Users may need [evolutionary power spectral analysis](https://github.com/mingsongli/acycle/wiki/4.7.4-Evolutionary-Spectral-Analysis) ([example](https://github.com/mingsongli/acycle/wiki/Examples#step-5-evolutionary-spectral-analysis-1)) for inspecting changes in frequency patterns through the data series.
7. A method that applies a [correlation coefficient approach](https://github.com/mingsongli/acycle/wiki/4.7.12-Correlation-Coefficient-(COCO)) jointly determines optimal sedimentation rate and tests the null hypothesis that no Milankovitch frequency is present in the data ([example](https://github.com/mingsongli/acycle/wiki/Examples#step-7-correlation-coefficient)). 
8. Based on the wavelengths (stratigraphic thicknesses) of prominent cycles in a stratigraphic data series, and an assumed sedimentation rate, [filtering tools](https://github.com/mingsongli/acycle/wiki/4.7.6-Filtering) may be applied to isolate specific frequency bands ([example](https://github.com/mingsongli/acycle/wiki/Examples#step-8-filtering)). 
9. Stratigraphic data series may be correlated/tuned using the [“Age Scale”](https://github.com/mingsongli/acycle/wiki/4.7.8-Age-Scale) function in _Acycle_ based on the astronomical cycles inferred from filtering ([example](https://github.com/mingsongli/acycle/wiki/Examples#step-9-age-model-and-tuning)). 
10. Other approaches are provided to decipher hidden information in the data, for example, a [sedimentary noise model](https://github.com/mingsongli/acycle/wiki/4.7.11-Sedimentary-noise-model) for stratigraphic data from marginal marine successions that are linked to [sea level changes](https://www.nature.com/articles/s41467-018-03454-y).

![flowchart](https://github.com/mingsongli/acycleFig/blob/master/acycle-flowchart.svg)

_Flowchart of the cyclostratigraphic analysis in **Acycle** software_

**Steps 3-10** are commonly time-consuming, and **Steps 2-6** can be done automatically with a “mini-robot” imbedded in _Acycle_.

### Read more
Mingsong Li, Linda A. Hinnov, Lee R. Kump, 2019. Acycle: Time-series analysis software for paleoclimate research and education. Computers & Geosciences. 127: 12-22. https://doi.org/10.1016/j.cageo.2019.02.011.
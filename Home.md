
**nshmp-haz-ws** is a Java library developed by the U.S. Geological Survey (USGS) earthquake hazards program ([EHP](http://earthquake.usgs.gov)) to support web services built on top of the [nshmp-haz](https://github.com/usgs/nshmp-haz) PSHA library.

This documentation describes components of the new USGS NSHMP [Unified Hazard Tool (UHT)](https://earthquake.usgs.gov/hazards/interactive/), including descriptions or examples of:
* The different [editions](#editions-explained) of the hazard models the NSHMP produces.
* [Static vs. dynamic](#static-vs-dynamic) data.
* Common [use cases](#use-cases).

This documentation is being actively updated and improved based on user feedback for the UHT. It will supercede or supplant the limited documentation currently available via the [Documentation & Help](https://earthquake.usgs.gov/hazards/interactive/documentation.php) on the application page.

### Editions Explained

USGS hazard models are created and updated in response to user needs. In some cases a model is updated in response to cyclic updates to the U.S. Building Code. In other cases, enough time has passed that there have been significant advancements in the science, availability of relevant data, or modeling procedures that warrant a model update. Every model the USGS produces is generally associated with a USGS Open-File report and supporting datasets. However, layered on top of any given model release are numerous bug-fixes and model improvements.

With the update to a new codebase, [nshmp-haz](https://github.com/usgs/nshmp-haz), the NSHMP is adopting [semantic versioning](http://semver.org) to keep track of different hazard models. For any given model region, the first number (or major version) corresponds to a particular release or update year. For example, we consider the initial [1996 conterminous U.S. NSHM](https://earthquake.usgs.gov/hazards/hazmaps/conterminous/index.php#1996) to be v1.0.0. The second number (or minor version) reflects updates to a particular release that likely causes small changes to hazard values. The third number reflects non-hazard altering changes; for instance, a change to the model file format that has no consequence on computed hazard.

The USGS NSHMP is committed to supporting current and prior model releases in any given region via web services. The table below provides a summary of all NSHM releases and their corresponding version numbers.

Region | Year | Version | Static | Dynamic | Notes |
-------|:----:|:-------:|:------:|:-------:|-------|
Conterminous U.S. | [2014](https://earthquake.usgs.gov/hazards/hazmaps/conterminous/index.php#2014) | [v4.1.0](https://github.com/usgs/nshmp-model-cous-2014/releases/tag/v4.1.0) | |✅| |
Conterminous U.S. | [2014](https://earthquake.usgs.gov/hazards/hazmaps/conterminous/index.php#2014) | [v4.0.0](https://github.com/usgs/nshmp-haz-fortran/releases/tag/nshm2014r1) |✅| | ASCE7-16 |
Conterminous U.S. | [2008](https://earthquake.usgs.gov/hazards/hazmaps/conterminous/index.php#2008) | v3.3.0 | |✅| |
Conterminous U.S. | [2008](https://earthquake.usgs.gov/hazards/hazmaps/conterminous/index.php#2008) | [v3.2.0](https://github.com/usgs/nshmp-haz-fortran/releases/tag/nshm2008r3) |✅| | |
Conterminous U.S. | [2008](https://earthquake.usgs.gov/hazards/hazmaps/conterminous/index.php#2008) | v3.1.0 |✅| | ASCE7-10 |
Conterminous U.S. | [2008](https://earthquake.usgs.gov/hazards/hazmaps/conterminous/index.php#2008) | v3.0.0 | | | |
Conterminous U.S. | [2002](https://earthquake.usgs.gov/hazards/hazmaps/conterminous/index.php#2002) | v2.0.0 | | | |
Conterminous U.S. | [1996](https://earthquake.usgs.gov/hazards/hazmaps/conterminous/index.php#1996) | v1.0.0 | | | |
Alaska            | [2007](https://earthquake.usgs.gov/hazards/hazmaps/ak/index.php#2007) | v2.1.0 | |✅| |
Alaska            | [2007](https://earthquake.usgs.gov/hazards/hazmaps/ak/index.php#2007) | v2.0.0 |✅| | ASCE7-10 |
Alaska            | [1999](https://earthquake.usgs.gov/hazards/hazmaps/ak/index.php#1999) | v1.0.0 | | | |
American Samoa    | [2012](https://earthquake.usgs.gov/hazards/hazmaps/islands.php#samoapacific) | v1.0.0 | | | |
Guam              | [2012](https://pubs.usgs.gov/of/2012/1015/) | v1.0.0 | | | |
Hawaii            | [2018](https://earthquake.usgs.gov/hazards/hazmaps/islands.php#hi) | v2.0.0 | | TBD | |
Hawaii            | [1998](https://earthquake.usgs.gov/hazards/hazmaps/islands.php#hi) | v1.1.0 | | TBD | |
Hawaii            | [1998](https://earthquake.usgs.gov/hazards/hazmaps/islands.php#hi) | v1.0.0 |✅| | ASCE7-10 |
Puerto Rico & <br/> U.S. Virgin Islands | [2003](https://earthquake.usgs.gov/hazards/hazmaps/islands.php#prvi) | v1.0.0 | | | |

### Static vs. Dynamic

Historically, the USGS NSHMP has produced static datasets of hazard curves that accompany the 'official' release or update to a model. In the context of providing interactive web services, such static datasets can be quickly retreived and provide most users with the data they seek. More complex analyses, such as deaggregations, require that a complete hazard calculation be performed on demand. Historically, USGS deaggregation services were provided for particular model years and regions, each located at a unique web address and supported by a unique codebase. However, it has proven too difficult to maintain numerous isolated services, and we therefore developed a single codebase that supports all current and prior models.

Moreover, as time goes by, there may be more customization options we want to expose to users. However, with each additional level of customization, it quickly becomes too difficult to produce and version corresponding static datasets. We therefore identify model versions that support deaggregations and other calculations as 'dynamic'. Only the most current versions of a particular model region and year are supported via 'dynamic' calculations.

In practice, this leads to results produced by 'dynamic' caluculations being somewhat different than those stored in static datasets of prior model minor versions, although usually not by much. The release notes for each model version detail the changes that give rise to changes in hazard between between versions. There are also differences that arise from different modeling assumptions between past and current codebases that are detailed below.

It is important for users to know which edition they should be using. For instance if one is bound to use those values adopted by the U.S. building code, one of the editions marked `ASCE7` is probably most appropriate. However, if one is bound to use the most up to date source model, probably one of the dynamic editions is better.

### Use Cases

#### How do I get the PGA value for a specific return period (e.g. 2475 years)?

> This information was formerly available via the Hazard Curve Application and various Interactive Deaggregation applications.

1. __Input panel:__ select `Edition`, `Location`, and `Site Class`. You may also select `Spectral Period` and `Time Horizon` at this time but it is not necessary.
2. __Hazard Curve panel__: `Compute Hazard Curve`.

__What's happening above?__ When `Compute Hazard Curve` is selected, either static hazard curves are retreived from a database or curves are computed on demand depending on the `Edition` selected. In either case, the curves for _all_ supported spectral periods are retrieved. When the _Hazard Curve_ plot is drawn, whichever `Spectral Period` is selected in the __Input__ panel is now highlighted in black. You can change the selected `Spectral Period` by either changing the input control, or by selecting the curve or legend item in the plot. Note that when you change the spectral period, the black dot on the _Reponse Spectrum_ plot also moves.

__What is a response spectrum?__ The _Reponse Spectrum_ plot shows the ground motion values of each spectral period for the currently selected `Time Horizon`. These values are the intercepts, computed via log-log interpolation, of the red, horizontal line in the _Hazard Curve_ plot (__KNOWN ISSUE:__ RED TIME HORIZON LINE IS NOT BEING DRAWN ON PLOT). If you change the `Time Horizon` in the `Input` panel, you will see the shape of the response spectrum change.

3. __Hazard Curve panel__: _Response Spectrum_ plot; hover over the points to get the ground motion value for the `Spectral Period` and `Time Horizon` of interest. The first point (at x = 0.0) is always PGA. In the near future, we will be adding a label to the response spectrum plot that shows the selected spectral period and corresponding ground motion level, the information currently displayed in the pop-up.

#### How do I perform a deaggregation?

> This information was formerly available via various Interactive Deaggregation applications.

It is important to note that many users had been using the interactive deaggregations applications to get a single value off a hazard curve. While a deaggregation does compute and report this data point as part of a result, it can also be found following the steps in the first use case [above](#use-cases). In point of fact, a deaggregation uses that single value as a starting point to analyze the relative contributions to hazard from different sources. The value itself is not the primary result of performing the deaggregation.

1. __Input panel:__ select a 'dynamic' `Edition`.
2. __Input panel:__ select a `Location`, and `Site Class`, `Spectral Period` and `Time Horizon`.
3. __Deaggregation panel__: `Compute Deaggregation`.

KNOWN ISSUES:
* Deaggregation bars overrun plot boundaries
* `Download Deaggregation Report` link does not work. This is a known issue with recent versions of Internet Explorer; please use Chrome until this can be fixed.

### Web Services

TODO note difference between static and dynamic services (above)




The following table lists the National Seismic Hazard Mapping Project (NSHMP) online tools that were recently retired. Many of the tools were model edition sepcific. Most have been replaced by, or will soon be added to, the new [Unified Hazard Tool (UHT)](https://earthquake.usgs.gov/hazards/interactive/) or the [web services](home#web-services) that underlie it.

Application | Year | Status |
------------|:----:|:------:|
Custom Hazard Maps<sup>†</sup>                            | multiple | :large_orange_diamond:
Earthquake Probabiltiy Maps<sup>†</sup>                   | multiple | :large_orange_diamond:
Hazard Curve Tool<sup>††</sup>                            | multiple | :white_check_mark:
Deaggregation (a.k.a Interactive Deaggregation)           |          | 
&nbsp;&nbsp;&nbsp;– Conterminous U.S.                     | 2014     | :white_check_mark:
&nbsp;&nbsp;&nbsp;– Conterminous U.S.                     | 2008     | :white_check_mark:
&nbsp;&nbsp;&nbsp;– Conterminous U.S.                     | 2002     | :x:
&nbsp;&nbsp;&nbsp;– Conterminous U.S.                     | 1996     | :x:
&nbsp;&nbsp;&nbsp;– Alaska                                | 2007     | :white_check_mark:
&nbsp;&nbsp;&nbsp;– Alaska                                | 1999     | :x:
&nbsp;&nbsp;&nbsp;– American Samoa                        | 2012     | :large_orange_diamond:
&nbsp;&nbsp;&nbsp;– Guam &amp; Northern Mariana Islands   | 2012     | :large_orange_diamond:
&nbsp;&nbsp;&nbsp;– Hawaii                                | 1998     | :large_orange_diamond:
&nbsp;&nbsp;&nbsp;– Puerto Rico &amp; U.S. Virgin Islands | 2003     | :large_orange_diamond:
Banded Deaggregation<sup>†††</sup>                        |          | :x:
Conditional Spectrum (deaggregation add-on)<sup>†††</sup> |          | :large_orange_diamond:
Fault Source Map<sup>‡</sup>                              | multiple | :eight_spoked_asterisk:
Fault Source Database Search<sup>‡</sup>                  | multiple | :eight_spoked_asterisk:
Vs30 Global Map Server<sup>‡‡</sup>                       |          | :x:

:white_check_mark: = implemented in UHT  
:eight_spoked_asterisk: = updated tool with new URL  
:large_orange_diamond: = partial implementation or under development for inclusion in UHT  
:x: = retired  

<sup>†</sup> Custom hazard and earthquake probability maps are now included in the _Earthquake Hazard and Probability Maps_ module of the UHT. The current set of layers is limited but will be expanded in the future. Earthquake probabilities for a site of interest are available via a [web service](home#web-services).
  
<sup>††</sup> The legacy _Hazard Curve Tool_ reported precomputed, static hazard curves for multiple site classes and spectral periods, and for the 2008 Conterminous U.S. model exclusively. This functionality has been transferred to the UHT, along with support for numerous outher models. See also the explanation of [Editions](home#editions-explained).
  
<sup>†††</sup> Banded deaggregation will likely be replaced by the ability to deaggregate on the probability of _occurrence_, as opposed to _exceedance_. Conditional spectra data will initially be included in [deaggregation service](home#web-services) responses; in the future the UHT will render these data in plot form.
  
<sup>‡</sup> The fault source map and database search tools that accompanied many model releases are now available in updated locations. For example, for the 2014 Conterminous U.S. model see this [map](https://earthquake.usgs.gov/hazards/qfaults/map/#hazfaults2014) and [database](https://earthquake.usgs.gov/cfusion/hazfaults_2014_search) search. The fault source maps are slated for inclusion in the _Earthquake Hazard and Probability Maps_ module of the UHT.
  
<sup>‡‡</sup> A web service replacement for the the global Vs30 map server is planned.

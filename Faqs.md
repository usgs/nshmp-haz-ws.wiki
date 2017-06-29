
### Frequently Asked Questions
[#what-is-the-unified-hazard-tool-uht](What is the Unified Hazard Tool (UHT)?)  
How long will the UHT be supported?  
Will the URL of the tool change?  
What are strengths and limitations of UHT?  
Where are the earthquake rate, deaggregation, and other tools now?  
Why were the exiting tools retired?  
Are the web-services underlying the UHT documented and available for use?  
I have a question or suggestion; how can I provide feedback?  

##### What is the Unified Hazard Tool (UHT)?

### Legacy tools

Application | Year | Status |
------------|:----:|:------:|
Custom Hazard Maps<sup>†</sup>                            | multiple | ✴️ 
Earthquake Probabiltiy Maps<sup>†</sup>                   | multiple | ✴️ 
Hazard Curve Tool<sup>††</sup>                            | multiple | ✅
Deaggregation (a.k.a Interactive Deaggregation)           |          | 
&nbsp;&nbsp;&nbsp;– Conterminous U.S.                     | 2014     | ✅
&nbsp;&nbsp;&nbsp;– Conterminous U.S.                     | 2008     | ✅
&nbsp;&nbsp;&nbsp;– Conterminous U.S.                     | 2002     | ❌
&nbsp;&nbsp;&nbsp;– Conterminous U.S.                     | 1996     | ❌
&nbsp;&nbsp;&nbsp;– Alaska                                | 2007     | ✅
&nbsp;&nbsp;&nbsp;– Alaska                                | 1999     | ❌
&nbsp;&nbsp;&nbsp;– American Samoa                        | 2012     | ✴️ 
&nbsp;&nbsp;&nbsp;– Guam &amp; Northern Mariana Islands   | 2012     | ✴️ 
&nbsp;&nbsp;&nbsp;– Hawaii                                | 1998     | ✴️ 
&nbsp;&nbsp;&nbsp;– Puerto Rico &amp; U.S. Virgin Islands | 2003     | ✴️ 
Banded Deaggregation<sup>†††</sup>                        |          | ❌
Conditional Spectrum (deaggregation add-on)<sup>†††</sup> |          | ✴️ 
Fault Source Map<sup>‡</sup>                              | multiple | ✳️
Fault Source Database Search<sup>‡</sup>                  | multiple | ✳️
Vs30 Global Map Server<sup>‡‡</sup>                       |          | ❌

✅ = implemented in UHT  
✳️  = updated tool with new URL  
✴️  = partial implementation or under development for inclusion in UHT  
❌ = retired  

<sup>†</sup> Custom hazard and earthquake probability maps are now included in the _Earthquake Hazard and Probability Maps_ module of the UHT. The current set of layers is limited but will be expanded in the future. Earthquake probabilities for a site of interest are available via a [web service](home#web-services).
  
<sup>††</sup> The legacy _Hazard Curve Tool_ reported precomputed, static hazard curves for multiple site classes and spectral periods, and for the 2008 Conterminous U.S. model exclusively. This functionality has been transferred to the UHT, along with support for numerous outher models. See also the explanation of [Editions](home#editions-explained).
  
<sup>†††</sup> Banded deaggregation will likely be replaced by the ability to deaggregate on the probability of _occurrence_, as opposed to _exceedance_. Conditional spectra data will initially be included in [deaggregation service](home#web-services) responses; in the future the UHT will render these data in plot form.
  
<sup>‡</sup> The fault source map and database search tools that accompanied many model releases are now available in updated locations. For example, for the 2014 Conterminous U.S. model see this [map](https://earthquake.usgs.gov/hazards/qfaults/map/#hazfaults2014) and [database](https://earthquake.usgs.gov/cfusion/hazfaults_2014_search) search. The fault source maps are slated for inclusion in the _Earthquake Hazard and Probability Maps_ module of the UHT.
  
<sup>‡‡</sup> A web service replacement for the the global Vs30 map server is planned.







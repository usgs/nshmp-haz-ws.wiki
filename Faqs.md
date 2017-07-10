
### Frequently Asked Questions
[What is the Unified Hazard Tool (UHT)?](#what-is-the-unified-hazard-tool-uht)  
How long will the UHT be supported?  
Will the URL of the tool change?  
What are strengths and limitations of UHT?  
Where are the earthquake rate, deaggregation, and other tools now?  
Why were the exiting tools retired?  
Are the web-services underlying the UHT documented and available for use?  
I have a question or suggestion; how can I provide feedback?  
[Are time dependent models supported?](#are-time-dependent-models-supported)
[How are UCERF3 deaggregations handled?](#how-are-ucerf3-deaggregations-handled)

#### What is the Unified Hazard Tool (UHT)?
The Unified Hazard Tool provides a single, streamlined interface for accessing various USGS National Seismic Hazard Models and data and analyses derived therefrom. One may use the UHT to obtain probabilistic hazard curves, as well as earthquake rate and probability data. The UHT replaces a suite of independent tools formerly available on the USGS website. For 

#### Are time-dependent models supported?
All models and data provided by the UHT are time-independent. This may change in the future.

#### How are UCERF3 deaggregations handled?
[UCERF3](http://www.wgcep.org/UCERF3) is the California component of the 2014 USGS National Seismic hazard Model (NSHM). It relaxes fault segmentation, allowing for "multi-fault ruptures", and therefore provides rates for hundreds-of-thousands of possible rupture geometries within the California fault network (all the named, 'parent' faults have been discretized into ~7 km long sections). When deaggregating, the list of contributing sources to hazard at a site is very long with no individual rupture or ruptures contributing significantly to the total hazard. To address this, the deaggregation service behind the UHT aggregates contributions on a fault section basis, with rupture contributions only ever counted once. The UHT deaggregation contributor list shows those sections, identified by a 'parent' fault name and section index, which contribute most to hazard at a site. Under the hood, the total contribution of a section is also decomposed by magnitude, however we do not report these results at this time, just the mean magnitude for the section.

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







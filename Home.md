# **Welcome to the _hyStrath_ GitHub Wiki!**

<p align="center">
<img src="https://github.com/vincentcasseau/hyStrath/blob/master/doc/images/satelliteMach.png" width="400">
</p>

#### The _hyStrath_ GitHub repository is the home to OpenFOAM CFD solvers _hyFoam_ (supersonic combusting flows) and _hy2Foam_ (hypersonic reacting flows). It has been developed at the University of Strathclyde, Glasgow, UK. This work is funded by the [Engineering and Physical Sciences Research Council](https://www.epsrc.ac.uk/) (EPSRC).

<div class="paragraph"><p><br>
<br></p></div>
  
<p align="center">
<img src="https://github.com/vincentcasseau/hyStrath/blob/master/doc/images/hy2FoamLogo.png" width="200">
</p>
_hy2Foam_ is an open-source two-temperature computational fluid dynamics (CFD)
solver that has been developed to tackle the highly complex flow physics of the hypersonic planetary
atmospheric entry. Implemented within the OpenFOAM framework, the code has the capability to model physical phenomena relative to the high-speed chemically-reacting environment surrounding a spacecraft. The core of the solver initially relied on OpenFOAM solvers _rhoCentralFoam_ and _reactingFoam_ and it has been complemented with many new features, some of which are listed below

* **non-equilibrium Navier-Stokes-Fourier equations**: **Park's two-temperature CFD model** is implemented and the choice of having a single vibrational energy pool and multiple vibrational energy pools is left to the user. Transfer of energy between the different energy pools are
  + Vibrational-Translational (V-T)
  + Vibrational-Vibrational (V-V)
  + Heavy particle-electron (H-e)
  + Electron-Vibration energy transfer (e-V) --> available soon
* addition of the electronic and electron energy modes
* **finite-rate chemistry**
* chemistry-vibration coupling: **Park TTv model**, coupled vibration-dissociation-vibration (CVDV) model
* **customizable chemistry databases** (Park 1993, Park 1994, Dunn & Kang 1973, quantum-kinetics: Scanlon 2015) including dissociation, electron impact dissociation, electron impact ionization, associative ionization, exchange and charge exchange reactions
* capability to handle species with several characteric vibrational temperatures (_e.g._, CO2) for the Mars atmospheric entry
* transport models: Blottner and Eucken, power law and Eucken, Sutherland and Eucken, constant
* species diffusion models: Lewis number, generalised Fick's law
* mixing rules: Wilke, Armaly & Sutton
* turbulence models (no change made to OF 2.3.0): laminar, k-omega SST, k-Epsilon, Spalart Allmaras
* computation of the convective wall heat flux
* computation of the mean-free-path and the breakdown parameter
* boundary conditions: Smoluchowski temperature jump and Maxwell velocity slip BCs were adapted. Possibility to gradually increase the inlet flow velocity (rampInlet).
* all dictionaries can be re-read on-the-fly: handy on a high-performance computer.

##### Contributors: Vincent Casseau, Daniel E.R. Espinoza and Dr Thomas J. Scanlon

<div class="paragraph"><p><br>
<br></p></div>
 
<p align="center"> 
<img src="https://github.com/vincentcasseau/hyStrath/blob/master/doc/images/hyFoamLogo.png" width="200">
</p>

_hyFoam_ is an open-source computational fluid dynamics (CFD)
solver that is derived from _hy2Foam_. In the latter code, the trans-rotational and vibro-electronic energy modes are considered to be in thermal equilibrium at all times, thus producing a single-temperature CFD solver. _hyFoam_ has the capability to model the high-speed chemically-reacting environment inside a scramjet. Most of _hy2Foam_ features remain accessible and _hyFoam_ further receives the addition of

* **customizable chemistry databases** (Evans & Shexnayder 1980, Jachimoski 1992)
* hydrogen compounds added to the thermochemical database
* transport models: CEA2 (Chemical Equilibrium with Applications, NASA)

##### Contributors: Vincent Casseau, Jimmy-John O.E. Hoste and Dr Thomas J. Scanlon

<div class="paragraph"><p><br>
<br></p></div>

##### Enquiries: hy2Foam@gmail.com


Acknowledgements: Dr Rodrigo C. Palharini and Prof Richard E. Brown  
About us: [http://www.jwfl.org.uk/](http://www.jwfl.org.uk/)  
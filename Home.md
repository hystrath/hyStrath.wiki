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
* chemistry-vibration coupling: **Park TTv model**, coupled vibration-dissociation-vibration (CVDV) model
* several **customizable chemistry databases** (Park 1993, Park 1994, Dunn & Kang 1973, quantum-kinetics: Scanlon 2015) including dissociation, electron impact dissociation, electron impact ionization, associative ionization, exchange and charge exchange reactions
* capability to handle species with several characteric vibrational temperatures (_e.g._, CO2) for the Mars atmospheric entry
* transport models: Blottner and Eucken, power law and Eucken, Sutherland and Eucken, constant
* species diffusion models: Lewis number, generalised Fick's law
* mixing rules: Wilke, Armaly & Sutton
* turbulence models (no change made to OF 2.3.0): laminar, k-omega SST, k-Epsilon, Spalart Allmaras
* computation of the convective wall heat flux
* computation of the mean-free-path and the breakdown parameter
* boundary conditions: Smoluchowski temperature jump and Maxwell velocity slip BCs were adapted. Possibility to gradually increase the inlet flow velocity (rampInlet).
* all dictionaries can be re-read on-the-fly: handy on a high-performance computer.


<div class="paragraph"><p><br>
<br></p></div>
 
<p align="center"> 
<img src="https://github.com/vincentcasseau/hyStrath/blob/master/doc/images/hyFoamLogo.png" width="200">
</p>
#### IN CONSTRUCTION

<div class="paragraph"><p><br>
<br></p></div>

##### Enquiries: hy2Foam@gmail.com

##### Contributors: Vincent Casseau, Daniel E.R. Espinoza and Dr Thomas J. Scanlon
Acknowledgements: Jimmy-John O.E. Hoste, Dr Rodrigo C. Palharini and Prof Richard E. Brown  
About us: [http://www.jwfl.org.uk/](http://www.jwfl.org.uk/)  
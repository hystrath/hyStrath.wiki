<div class="paragraph"><p><br>
<br></p></div>
  
<p align="center">
<img src="https://github.com/vincentcasseau/hyStrath/blob/master/doc/images/hy2FoamLogo.png" width="210">
</p>


---  
# 1) Adiabatic heat bath

+ The working directory for the heat bath case is located [here](https://github.com/vincentcasseau/hyStrath/tree/master/run/hyStrath/hy2Foam/heatBath).  

+ A description can be found in: V. Casseau _et al._, 10/2016: [A Two-Temperature Open-Source CFD Model for Hypersonic Reacting Flows, Part One: Zero-Dimensional Analysis](http://www.mdpi.com/2226-4310/3/4/34/html), Section _3.4. Relaxation of a Chemically-Reacting Mixture_.  

<div class="paragraph"><p><br>
<br></p></div>

<p align="center">
<img src="http://www.mdpi.com/aerospace/aerospace-03-00034/article_deploy/html/images/aerospace-03-00034-g007-550.jpg" width="400">
</p>

> _Influence of the chemistry-vibration model and chemical rate constants on a chemically-reacting N2−N heat bath. (a)Temperature versus time; (b)Normalised number density versus time._


<div class="paragraph"><p><br>
<br></p></div>

---  
# 2) Blunted cone

+ The working directory for the 2D axisymmetric blunted cone is located [here](https://github.com/vincentcasseau/hyStrath/tree/master/run/hyStrath/hy2Foam/bluntedCone).  

+ A description can be found in: V. Casseau _et al._, 12/2016: [A Two-Temperature Open-Source CFD Model for Hypersonic Reacting Flows, Part Two: Multi-Dimensional Analysis](http://www.mdpi.com/2226-4310/3/4/45/html), Section _3.1. Mach 11.3 Blunted Cone_.  

<div class="paragraph"><p><br>
<br></p></div>

<p align="center">
<img src="http://www.mdpi.com/aerospace/aerospace-03-00045/article_deploy/html/images/aerospace-03-00045-g001.png" width="500">
</p>

> _Mesh for the blunted cone (each 5th line is represented in each direction)._

<p align="center">
<img src="http://www.mdpi.com/aerospace/aerospace-03-00045/article_deploy/html/images/aerospace-03-00045-g002.png" width="800">
</p>

> _(a–c) Stagnation line profiles, and (d–f) surface quantities along the blunted cone; (a) normalised temperature; (b) normalised mass density; (c) normalised velocity; (d) pressure coefficient; (e) friction coefficient; (f) Stanton number._

<div class="paragraph"><p><br>
<br></p></div>

---  
# 3) 2D Cylinder

+ The working directory for the 2D planar cylinder is located [here](https://github.com/vincentcasseau/hyStrath/tree/master/run/hyStrath/hy2Foam/cylinderReactingMach20). 

+ A description can be found in: V. Casseau _et al._, 12/2016: [A Two-Temperature Open-Source CFD Model for Hypersonic Reacting Flows, Part Two: Multi-Dimensional Analysis](http://www.mdpi.com/2226-4310/3/4/45/html), Section _3.2. Mach 20 Cylinder_.  

<div class="paragraph"><p><br>
<br></p></div>

<p align="center">
<img src="http://www.mdpi.com/aerospace/aerospace-03-00045/article_deploy/html/images/aerospace-03-00045-g004.png" width="800">
</p>

> _Computational fluid dynamics-direct simulation Monte Carlo (CFD-DSMC) flow-field comparisons for run number 2. In (b–d): the dsmcFoam solution is represented in the upper half and the hy2Foam solution in the lower half. (a) Local gradient-length Knudsen number; (b) Mach number; (c) trans-rotational temperature; and (d) vibrational temperature._ 

<div class="paragraph"><p><br>
<br></p></div>

+ Erratum: there is a typo with the integrated wall heat fluxes that should be multiplied by a factor 2 in Table 5: _Aerothermodynamic coefficients_.

+ NB: the simulations shown in this journal article were obtained using a version of _hy2Foam_ dated May 2016. Multi-species diffusion modelling has been improved and the available options now differ. Thus, small inconsistencies might exist in the aerothermodynamic coefficients.

+ When convergence is difficult (e.g., due to steep gradients, flow chemistry, etc), then different strategies can be adopted to get to the desired result: [Mach ramp](https://github.com/vincentcasseau/hyStrath/wiki/How-to-::-Initial-conditions#4-velocity-field) at the inlet, [inviscid vs viscous flow](https://github.com/vincentcasseau/hyStrath/wiki/How-to-::-Transport#transport-modelling), [non-reacting vs reacting](https://github.com/vincentcasseau/hyStrath/wiki/How-to-::-Chemistry#2-non-reacting-flow), [no diffusion vs species diffusion](https://github.com/vincentcasseau/hyStrath/wiki/How-to-::-Transport#3-mass-diffusion), [no-slip boundaries vs slip and jump boundaries](https://github.com/vincentcasseau/hyStrath/wiki/How-to-::-Initial-conditions#3-temperature-fields), progressive increase in the [degree of rarefaction](https://github.com/vincentcasseau/hyStrath/wiki/How-to-::-Nonequilibrium#32-knudsen-number), different levels of mesh refinement as the simulation progresses, [bounding the temperature field](https://github.com/vincentcasseau/hyStrath/wiki/How-to-::-Advanced#3-bounding-the-temperature-field), etc.

---  

##### Contributor: Dr Vincent Casseau


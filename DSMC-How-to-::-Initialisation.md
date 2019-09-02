# Initialisation

---
## 1) Creating the _0/_ folder  
In the working directory, type in:  
```sh
dsmcInitialise+
```
This command line will create the _0/_ folder. Simulators data is stored into the _0/lagrangian/dsmc/_ subfolder and two volume fields, _cellLevel_ and _dsmcSigmaTcRMax_, are printed. The main DSMC executable will always look for these information in the time folder corresponding to the starting time. 

## 2) Simulators data  

In construction

## 3) Volume fields  
+ _dsmcSigmaTcRMax_ is a first estimate of the maximum value taken by the product of the collision cross-section by the relative speed. For a gas mixture, it is usually obtained by considering the properties (diameter, omega, alpha) of the most abundant species. As the simulation proceeds, this field is updated as soon as a new local maximum is found. It requires no user intervention.

+ _cellLevel_ represents the level of refinement of each cell. At _t_ = 0, it is equal to 0 which means that all cells are root cells (they cannot be further coarsened). This field will only be used when the AMR flag is passed as an argument to the main DSMC executable.

<div class="paragraph"><p><br>
<br></p></div>

---

##### Contributor: Dr Vincent Casseau
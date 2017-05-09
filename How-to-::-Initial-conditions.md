These how-tos are based on the working folder located [here](https://github.com/vincentcasseau/hyStrath/tree/master/run/hyStrath/referenceCase).  
Referencing for the different models cited will be added in due time. 

# Initial conditions: the _0/_ folder

---  
## 1) Species mass fractions
  
+ Within the _0/_ folder should be specified all mass fractions of species appearing in the [_**species()**_ list](https://github.com/vincentcasseau/hyStrath/wiki/How-to-::-Chemistry#12-addingdeleting-species) located in the _**constant/hTCReactions#name**_ dictionary  
+ Naming convention for mass-fraction in OpenFOAM avoids the prefix _Y\__, which means the mass-fraction of _N2_ is simply called _**N2**_.

<div class="paragraph"><p><br>
<br></p></div>

---  

## 2) Temperature fields

### 2.1 Trans-rotational temperature
+ The trans-rotational temperature field is named _**T\_t**_  
+ Its implementation in the _0/_ folder is identical to the standard temperature field in OpenFOAM, except for the Smoluchowski temperature jump boundary condition.

### 2.2 Vibro-electronic temperature

#### 2.2.1 Single vibro-electronic energy pool formulation  
+ Please refer to [D. §2.1](https://github.com/vincentcasseau/hyStrath/wiki/How-to-::-Nonequilibrium#21-two-temperature-solver-single-vibro-electronic-energy-pool) if you are not familiar with this code feature  

#### 2.2.2 Multiple vibro-electronic energy pools formulation  
+ Please refer to [D. §2.2](https://github.com/vincentcasseau/hyStrath/wiki/How-to-::-Nonequilibrium#22-two-temperature-solver-multiple-vibro-electronic-energy-pools) if you are not familiar with this code feature


<div class="paragraph"><p><br>
<br></p></div>

---  

## 3) Velocity field



<div class="paragraph"><p><br>
<br></p></div>

---

## 4) The _include/_ sub-folder


<div class="paragraph"><p><br>
<br></p></div>

---

##### Contributor: Vincent Casseau
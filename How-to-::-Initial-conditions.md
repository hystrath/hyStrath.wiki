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
+ The trans-rotational temperature field is named _**Tt**_  and must be present in the _0/_ folder
+ Its implementation in the _0/_ folder is identical to the standard temperature field in OpenFOAM, except for the Smoluchowski temperature jump boundary condition.  
+ The Smoluchowski temperature jump boundary condition for the trans-rotational counterpart writes as follows
```c++
    wall
    {
        type            nonEqSmoluchowskiJumpT;
        accommodationCoeff 1;
        Twall           uniform $Twall;
        value           $Twall;
    }
```

### 2.2 Vibro-electronic temperature

#### 2.2.1 Single vibro-electronic energy pool formulation  
+ Please refer to [D. §2.1](https://github.com/vincentcasseau/hyStrath/wiki/How-to-::-Nonequilibrium#21-two-temperature-solver-single-vibro-electronic-energy-pool) if you are not familiar with this code feature   
+ The mixture vibro-electronic temperature field is called _**Tv**_ and must be present in the _0/_ folder
+ The Smoluchowski temperature jump boundary condition for the mixture vibro-electronic counterpart writes as follows
```c++
    wall
    {
        type            nonEqSmoluchowskiJumpTvMix;
        accommodationCoeff 1;
        Twall           uniform $Twall;
        value           $Twall;
    }
```


#### 2.2.2 Multiple vibro-electronic energy pools formulation  
+ Please refer to [D. §2.2](https://github.com/vincentcasseau/hyStrath/wiki/How-to-::-Nonequilibrium#22-two-temperature-solver-multiple-vibro-electronic-energy-pools) if you are not familiar with this code feature  
+ The species vibro-electronic temperature fields are called _**Tv\_#nameSpecies**_. There are as many _**Tv\_#nameSpecies**_ fields to define in the _0/_ folder as there are species in the _**species()**_ list.  
+ The Smoluchowski temperature jump boundary condition for the species (molecule) vibro-electronic temperature writes as follows
```c++
    wall
    {
        type            nonEqSmoluchowskiJumpTv;
        accommodationCoeff 1;
        Twall           uniform $Twall;
        value           $Twall;
    }
```


<div class="paragraph"><p><br>
<br></p></div>

---  

## 3) Velocity field

+ The Maxwell velocity slip boundary condition has been slightly re-written (the [mean free path](https://github.com/vincentcasseau/hyStrath/wiki/How-to-::-Nonequilibrium#3-mean-free-path-and-breakdown-parameter) now depends upon the model retained in _transportProperties_ dictionary) and is defined as 

```c++
    wall
    {
        type            nonEqMaxwellSlipU;
        accommodationCoeff 1;
        Uwall           $velocityWall;
        refValue        uniform $velocityWall;
        valueFraction   uniform 1.0;
        thermalCreep    true;
        curvature       true;
        value           uniform $velocityWall;
    }
```

+ The velocity at the inlet patch can increase linearly with time from an _**offset**_ value up to a velocity whose components are given by the entry _**refValue**_, components that can then be multiplied by the _**amplitude**_.
For example, for a linear 1e-4 sec long increase in velocity from 50 m/s up to 1000 m/s with no angle of attack nor slip angle (_**U**_ is thus aligned with the x-axis: (1 0 0)), then the new _**rampInlet**_ boundary condition is

```c++
    inlet
    {
        type            rampInlet;
        refValue        uniform (1 0 0);
        offset          (50 0 0);
        amplitude       1000;
        tRamp           1e-4;
    }
```

> To use the _**rampInlet**_ boundary condition, a line should be added into the _system/controlDict_ dictionary  
```c++
libs ("libstrathFiniteVolume.so");
```

<div class="paragraph"><p><br>
<br></p></div>

---

## 4) The _include/_ sub-folder


<div class="paragraph"><p><br>
<br></p></div>

---

##### Contributor: Vincent Casseau
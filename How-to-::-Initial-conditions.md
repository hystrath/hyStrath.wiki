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
+ The trans-rotational temperature field is named _**Tt**_  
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
+ The mixture vibro-electronic temperature field is called _**Tv**_  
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
+ The species vibro-electronic temperature fields are called _**Tv\_#nameSpecies**_. There are as many _**Tv\_#nameSpecies**_ fields as there are species in the _**species()**_ list.  
+ The Smoluchowski temperature jump boundary condition for the species (molecule) vibro-electronic counterpart writes as follows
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

+ The Maxwell velocity slip boundary condition writes as follows  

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

+

```c++
    inlet
    {
        type            rampInlet;
        refValue        uniform (1 0 0);
        offset          (0 0 0);
        amplitude       $velocityInlet;
        tRamp           1e-4;
    }
```


<div class="paragraph"><p><br>
<br></p></div>

---

## 4) The _include/_ sub-folder


<div class="paragraph"><p><br>
<br></p></div>

---

##### Contributor: Vincent Casseau
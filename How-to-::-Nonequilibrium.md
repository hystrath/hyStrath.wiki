These how-tos are based on the working folder located [here](https://github.com/vincentcasseau/hyStrath/tree/master/run/hyStrath/referenceCase).  
Referencing for the different models cited will be added in due time. 

# Non-equilibrium flow modelling

---  
## 1) Thermal equilibrium

+ The default solver behaviour is to use the two-temperature formulation with multiple vibro-electronic energy pools. In the _thermophysicalProperties_ dictionary, two switches can alter this behaviour to either produce a two-temperature solver with a single vibro-electronic energy pool (_**downgradeToSingleTv**_) or a single-temperature solver (_**downgradeToSingleTemperature**_).  
  
Thus, the single-temperature solver, _hyFoam_, is obtained with the following combination  
```c++
    downgradeToSingleTv          no;
    downgradeToSingleTemperature yes;
```  

> The command line for running _hyFoam_ is identical to _hy2Foam_, _i.e._,  
```c++
hy2Foam > log.hyFoam&
```

<div class="paragraph"><p><br>
<br></p></div>

---  
## 2) Thermal non-equilibrium
+ Within the _constant/_ directory, the _chemDicts/_ folder regroups default chemistry dictionaries. It is preferable not to modify the original files. Thus, a copy of the most appropriate _hTCReactions#name_ dictionary can be made into the _constant/_ folder.



<div class="paragraph"><p><br>
<br></p></div>

---  

##### Contributor: Vincent Casseau
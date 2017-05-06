These how-tos are based on the working folder located [here](https://github.com/vincentcasseau/hyStrath/tree/master/run/hyStrath/referenceCase).  
Referencing for the different models cited will be added in due time. 

# Turbulence modelling

---

## 1) Laminar flow simulation 
  
+ In the _turbulenceProperties_ dictionary, edit the _simulationType_ entry to __*laminar*__

<div class="paragraph"><p><br>
<br></p></div>

---

## 2) Turbulent flow simulation

+ In the _turbulenceProperties_ dictionary, edit the _simulationType_ entry to __*RAS2Model*__  
+ In the _RASProperties_ dictionary, edit the _RAS2Model_ entry to the desired turbulence model and switch the _turbulence_ boolean to __*on*__

Valid _RAS2Model_ entries are _kOmegaSST_, _kEpsilon_, _SpalartAllmaras_.

+ Depending on which model is chosen, some fields may have to be added to the _0/_ directory.


<div class="paragraph"><p><br>
<br></p></div>

---

##### Contributor: Vincent Casseau


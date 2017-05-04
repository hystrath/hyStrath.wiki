**IN CONSTRUCTION**

These how-tos are based on the working folder located [here](https://github.com/vincentcasseau/hyStrath/tree/master/run/hyStrath/referenceCase).

# Transport modelling

## Shear viscosity and thermal conductivity

### Run an inviscid simulation    
+ In the _thermophysicalProperties/thermoType_ dictionary, edit the _transport_ entry to __*constant*__
+ In the _thermoDEM/#nameSpecies/transport/constant_ dictionary, for all #nameSpecies present in the gas mixture, edit the value of the entry _mu_ to be __*0*__

### Run a viscous simulation with constant shear viscosity and thermal conductivity
+ In the _thermophysicalProperties/thermoType_ dictionary, edit the _transport_ entry to __*constant*__
+ In the _thermoDEM/#nameSpecies/transport/constant_ dictionary, for all #nameSpecies present in the gas mixture, edit the value of the entry _mu_ to the desired value
+ The thermal conductivity is then calculated using Eucken's formula

### To go further
The names of all valid entries for the _transport_ entry in the _thermophysicalProperties/thermoType_ dictionary are  

| Model name    | Coefficients          |
|:-------------:|-------------|
| _constant_      | _mu_ |
| _SutherlandEucken_      | _As_, _Ts_     |
| _BlottnerEucken_ | _A_, _B_, _C_     |
| _CEA_      | _temp()_, _visco()_, _kappa()_      |
| _powerLawEucken_ | _diameter_, _omega_     |

> The coefficients of these models are to be found in the _thermoDEM/#nameSpecies_ dictionary. The first four models are employing coefficients located into the _transport_ subdictionary, while the _powerLawEucken_ model is using the species diameter, _diameter_, and species temperature exponent of viscosity, _omega_, located in the _specie_ subdictionary.

#### Print shear viscosity and thermal conductivity
In the _transportProperties/transportModels_ dictionary, edit any of the following booleans to _**on**_  
_writeViscositySpecies_ off;    
_writeViscosityMixture_ off;   
_writeThermalConducSpecies_ off;  
_writeThermalConducMixture_ off;  

---

## Mass diffusion

### Disable multi-species diffusion
In the _transportProperties/transportModels_ dictionary, edit the following entries to  
_multiSpeciesTransport_ __*noSpeciesDiffusion*__;  
_binaryDiffusivityModel_ __*noBinaryDiffusivityModel*__;

---

##### Contributor: Vincent Casseau

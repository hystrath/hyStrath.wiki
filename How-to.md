**IN CONSTRUCTION**

These how-tos are based on the working folder located at [here](https://github.com/vincentcasseau/hyStrath/tree/master/run/hyStrath/referenceCase).

# Basics  

## Transport modelling

### Run an inviscid simulation    
+ In the _thermophysicalProperties/thermoType_ dictionary, edit the _transport_ entry to __*constant*__
+ In the _thermoDEM/#nameSpecies/transport/constant_ dictionary, for all #nameSpecies present in the gas mixture, edit the value of the entry _mu_ to be __*0*__
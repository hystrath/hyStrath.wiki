These how-tos are based on the working folder located [here](https://github.com/vincentcasseau/hyStrath/tree/master/run/hyStrath/referenceCase).  
Referencing for the different models cited will be added in due time. 

# Thermophysical modelling

---

## 1) Species thermophysical properties

+ The species thermophysical properties are given in the _thermoDEM_ dictionary. It is defined as follows for the nitrogen molecule:    
```c++
N2
{
    specie
    {
        nMoles          1;
        molWeight       28.0134;
        particleType    2;
        charge          0;
        diameter        4.17e-10;
        dissocEnergy    3.36e7;
        iHat            2.89e7;
        omega           0.74;
        noVibTemp       1;
        noElecLevels    15; 
    }
    thermodynamics
    {
        decoupledCvCoeffs    ( 1.5 1 1 0 0 0 0 );
        vibrationalList      ( 1  3371 );
        electronicList       (  
                                1  0
                                3  7.223157e4
                                6  8.577863e4
                                6  8.605027e4
                                3  9.535119e4
                                1  9.805636e4
                                2  9.968268e4
                                2  1.048976e5
                                5  1.116490e5
                                1  1.225836e5
                                6  1.248857e5
                                6  1.282476e5
                                10 1.338061e5
                                6  1.404296e5
                                6  1.504959e5
                             );               
    }
    transport
    {}
}
```

In the _specie_ subdictionary, the molecular weight, _**molWeight**_, is given in g/mol.  
The subsequent entry named _**particleType**_ defines the particle type (0: electron, 1: neutral atom, 2: molecule, 3: charged molecule).  
Then, the keyword _**charge**_ indicates the charge of the particle (-1: electron, 0: neutral atom and molecule, +1: charged atom and molecule).  
Next comes the diameter of the particle, _**diameter**_, in meters.  
_**omega**_ is the temperature exponent of viscosity as described in [How-to :: Transport](https://github.com/vincentcasseau/hyStrath/wiki/How-to-%3A%3A-Transport).  
The number of vibrational energy modes of the particle is defined using the keyword _**noVibTemp**_ and finally the number of electronic energy levels is specified by the entry _**noElecLevels**_.

<div class="paragraph"><p><br><br></p></div>

In the _thermodynamics_ subdictionary, the first entry is a list of coefficients called _**decoupledCvCoeffs()**_.


<div class="paragraph"><p><br>
<br></p></div>

---  

##### Contributor: Vincent Casseau
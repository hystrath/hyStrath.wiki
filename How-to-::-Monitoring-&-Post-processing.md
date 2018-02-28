These how-tos are based on the working folder located [here](https://github.com/vincentcasseau/hyStrath/tree/master/run/hyStrath/genericCase).  

# Monitoring & Post-processing

---  
## 1) Monitoring 

### 1.1 Wall heat flux  

+ Pre-requirement: the patch type in _constant/polyMesh/boundary_ has to be _**wall**_.  
+ Open the _transportProperties_ dictionary and make sure the switch is active  

```c++
    writeWallHeatFlux              on;
```
+ The field named _wallHeatFlux_ will be printed as a result in each time folder. In addition, the wall heat flux is integrated for each wall and printed in the log file at write time

```c++
Wall heat fluxes [W]
Patch 4 named lowerWall: 416.2644537
```

+ Thus, the integrated wall heat flux can easily be monitored (and later plotted) during the simulation using the _grep_ command. In the present case: _grep lowerWall log.hy2Foam_

+ Alternatively, use the dedicated monitoring script given in the _gnuplot/_ folder, called _monitorIntegratedWallHeatFlux_ replacing _#patchName_ by the name of the wall patch.  
```c++
set output "gnuplot/integratedWallHeatFlux.eps"

set size 0.95,0.47
set origin 0.03,0.53
set xlabel "Time  [sec]"
set ylabel "Integrated wall heat flux  [kW]"

plot \
"< cat log.hy2Foam | grep -e 'named #patchName:' -e '^Time =' | awk '/^Time =/,/^Time =/ {lastc = $0; next}{ if ( lastc != \"\") { print lastc; lastc = \"\"; } print }' $1 | cut -d ':' -f 2 | cut -d '=' -f 2 | paste -d ' ' - -" u 1:($2/1000.0) w l ls 1 lw 1.8 not
```

### 1.2 Forces

+ In the _system/controlDict_ dictionary, uncomment the correct include statement:  
```c++
functions
{
    //#include "probes"
    
    #include "forces"
}
```
+ Open the _system/forces_ dictionary  

```c++
#include "../0/include/initialConditions"

forces
{
    type forces;
    functionObjectLibs ("libstrathForces.so");
    outputControl timeStep;
    outputInterval 50;
    patches (cylinder); // edit accordingly
    rhoName rho;
    rhoInf 1.363e-05; // edit accordingly
    log false;
    CofR (0 0 0);
    pitchAxis (0 0 1);
}

forceCoeffs
{
    type forceCoeffs;
    functionObjectLibs ("libstrathForces.so");
    outputControl timeStep;
    outputInterval 10;
    patches (cylinder); // edit accordingly
    rhoName rho;
    rhoInf 1.363e-05; // edit accordingly
    magUInf $magVelocityInlet;
    log true;
    CofR (0 0 0);
    dragDir (1 0 0);
    liftDir (0 1 0);
    pitchAxis (0 0 1);
    lRef 0.05; // edit accordingly: see constant/transportProperties/rarefiedParameters/characteristicLength
    Aref 0.2; // edit accordingly
}
```
+ Review and edit the relevant entries

+ Forces / Aerodynamic coefficients (_e.g._ drag coefficient) can be monitored using the script file given in the _gnuplot/_ folder:
  
```c++
set output "gnuplot/dragCoefficient.eps"

set size 0.95,0.47
set origin 0.03,0.53
set xlabel "Write time"
set ylabel "Drag coefficient"

plot \
"< cat log.hy2Foam | grep 'Cd' | cut -d '=' -f 2" w l ls 1 not
```


### 1.3 Residuals

+ An example is given below for monitoring the residuals. The fields (_**Ux**_, _**Uy**_, _**e\_{ve, N2}**_, _**e**_) may be edited depending on the simulation set-up.

```c++
set output "gnuplot/residuals.eps"

set size 0.95,0.47
set origin 0.03,0.53
set logscale y
set format y "10^{%01T}"
set xlabel "Timestep [x 100]"
set ylabel "Residuals"
set mytics 10

plot \
"< cat log.hy2Foam | grep 'Solving for Ux' | cut -d '=' -f 2 | cut -d ',' -f 1" every 100 w l ls 12 t 'Ux initial',\
"< cat log.hy2Foam | grep 'Solving for Ux' | cut -d '=' -f 3 | cut -d ',' -f 1" every 100 w l ls 1  t 'Ux final',\
"< cat log.hy2Foam | grep 'Solving for Uy' | cut -d '=' -f 2 | cut -d ',' -f 1" every 100 w l ls 22 t 'Uy initial',\
"< cat log.hy2Foam | grep 'Solving for Uy' | cut -d '=' -f 3 | cut -d ',' -f 1" every 100 w l ls 2 t 'Uy final',\
"< cat log.hy2Foam | grep 'Solving for evel_N2' | cut -d '=' -f 2 | cut -d ',' -f 1" every 100 w l ls 32 t 'e_{vel,{N_2}} initial',\
"< cat log.hy2Foam | grep 'Solving for evel_N2' | cut -d '=' -f 3 | cut -d ',' -f 1" every 100 w l ls 3 t 'e_{vel,{N_2}} final',\
"< cat log.hy2Foam | grep 'Solving for e,' | cut -d '=' -f 2 | cut -d ',' -f 1" every 100 w l ls 42 t 'e initial',\
"< cat log.hy2Foam | grep 'Solving for e,' | cut -d '=' -f 3 | cut -d ',' -f 1" every 100 w l ls 4 t 'e final'
```

and this can be executed by typing in:
```c++
    gnuplot gnuplot/monitorResiduals
```

<div class="paragraph"><p><br>
<br></p></div>

---  
## 2) Post-processing

### 2.1 Pressure coefficient

+ In a terminal window, type in:  
```c++
    pressureCoeff -latestTime
```

### 2.2 Stanton number

+ The _**wallHeatFlux**_ field is required as an input.  
+ In a terminal window, type in:  
```c++
    StantonNumber -latestTime
```

### 2.3 Skin-friction coefficient

+ In a terminal window, type in:  
```c++
    frictionCoeff2T -latestTime
```

> You might need to temporarily turn the Smoluchowski temperature jump BC into a non-uniform fixedValue BC before running this application. This limitation will be dealt with soon.

### 2.4 y+

+ In a terminal window, type in:  
```c++
    yPlus2T -latestTime
```

### 2.5 ParaView

+ Open ParaView and load wall patches in _Mesh Regions_  
+ Plot any of these wall quantities using the _**plotData**_ filter 

<div class="paragraph"><p><br>
<br></p></div>

---

##### Contributor: Dr Vincent Casseau

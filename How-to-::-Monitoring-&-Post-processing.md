These how-tos are based on the working folder located [here](https://github.com/vincentcasseau/hyStrath/tree/master/run/hyStrath/referenceCase).  
Referencing for the different models cited will be added in due time. 

# Monitoring & Post-processing

---  
## 1) Monitoring 

### 1.1 Wall heat flux  

Pre-requirement: the patch type in _constant/polyMesh/boundary_ has to be _**wall**_.  
Open the _transportProperties_ dictionary and make sure the switch is active  

```c++
    writeWallHeatFlux              on;
```
The field named _wallHeatFlux_ will be printed as a result in each time folder. In addition, the wall heat flux is integrated for each wall and printed in the log file at write time

```c++
Wall heat fluxes [W]
Patch 4 named lowerWall: 416.2644537
```

Thus, the integrated wall heat flux can easily be monitored (and later plotted) during the simulation using the _grep_ command. In the present case: _grep lowerWall log.hy2Foam_

### 1.2 Forces



### 1.3 Residuals



<div class="paragraph"><p><br>
<br></p></div>

---  
## 2) Post-processing

### 2.1 Pressure coefficient

+ In a terminal window, type in:  
```c++
    pressureCoeff -latestTime
```
+ Open ParaView and plot the pressure coefficient along the wall using the _plotData_ filter 

### 2.2 Stanton number

+ The _**wallHeatFlux**_ field is required as an input.  
+ In a terminal window, type in:  
```c++
    StantonNumber -latestTime
```
+ Open ParaView and plot the Stanton number along the wall using the _plotData_ filter  

### 2.3 Skin-friction coefficient



### 2.4 y+


<div class="paragraph"><p><br>
<br></p></div>

---

##### Contributor: Vincent Casseau

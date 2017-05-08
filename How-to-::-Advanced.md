These how-tos are based on the working folder located [here](https://github.com/vincentcasseau/hyStrath/tree/master/run/hyStrath/referenceCase).  
Referencing for the different models cited will be added in due time. 

# Advanced features

---  
## 1) Local time stepping
  
+ In the _system/_ directory, open the _fvSchemes_ dictionary and edit the default _ddtSchemes_ entry to __*localEuler rDeltaT*__

> Local time stepping is inappropriate, _inter alia_, for axisymmetric and chemically-reacting simulations.  

<div class="paragraph"><p><br>
<br></p></div>

---  
## 2) On-the-fly dictionary editing  

On-the-fly editing was made available primarily for computations on high-performance computers on which days can be lost waiting in a priority queue. The different steps to follow are explained below depending on dictionary that is affected by the changes.

+ For the _transportProperties_ dictionary:  
    - Open the _transportProperties_ dictionary  
    - Edit one or several entries inside the _rarefiedParameters_ or _transportModels_ subdictionaries  
    - [NB: if you save the file at that point, nothing will happen] 
    - Add an entry to the modified subdictionary that is: 
```c++
    applyChanges        true;
```
    - Save the file
    - [For safety, once the modification has taken effect, the file can be re-opened and the ```c++ applyChanges        true;``` entry can be removed. Save again.]  
    - If the above operation has worked, then your simulation should have entered into a second sub-phase of the run as shown by the log file:

Before:  
```c++
Phase no 1.0  ExecutionTime = 72.29 s  ClockTime = 74 s  Iteration no 4504 (0.04 s)
```

After:
```c++
Phase no 1.1  ExecutionTime = 72.32 s  ClockTime = 74 s  Iteration no 4505 (0.03 s)
```




<div class="paragraph"><p><br>
<br></p></div>

---  
## 3) Bounding the temperature field

+ Within the _thermophysicalProperties_ dictionary, the _**temperatureBounds**_ subdictionary can be copy-pasted to bound the temperature field and increase robustness. After stopping the simulation, please make sure that the minimum and maximum temperature values are strictly within these bounds.

```c++
temperatureBounds
{
    Tlow      200; //default is   100 K
    Thigh   40000; //default is 40000 K
}
```

+ If the temperature field goes unbounded, a warning will be printed in the log file for this iteration. It tells the number of times the _limit_ function had to be called and the minimum/maximum temperature recorded before bounding.

```c++
Attempt to use rho2ReactionThermo out of temperature range 3197 times during this iteration.
		Thigh: 40000 < 45289
```



<div class="paragraph"><p><br>
<br></p></div>

---

##### Contributor: Vincent Casseau
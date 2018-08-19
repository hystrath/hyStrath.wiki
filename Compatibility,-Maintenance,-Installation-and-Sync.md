# Compatibility

The OpenFOAM versions listed below are the only ones that are supported by this platform.  

#### Master branch (CFD and DSMC)  
+ OF-v1612+: https://www.openfoam.com/releases/openfoam-v1612+  (soon OF-v1706)

#### OF-v1706 branch (CFD and DSMC)  
+ OF-v1706: https://www.openfoam.com/releases/openfoam-v1706  (soon Master)

#### OF-v1612+ branch (CFD and DSMC)  
+ OF-v1612+: https://www.openfoam.com/releases/openfoam-v1612+ 

#### OF-2.4.0 branch (CFD only)   
+ OF-2.4.0-MNF: https://github.com/MicroNanoFlows/OpenFOAM-2.4.0-MNF  
+ OF-2.4.0: http://openfoam.org/download/2-4-0-ubuntu  
+ OF-2.3.0: http://openfoam.org/download/2-3-0-ubuntu  

<br><br>

---  

# Maintenance  

A 4-month notice will be issued when the **Master** branch is to be updated to a newer OpenFOAM version.

| OpenFOAM version | _hyStrath_ branch | Initial release | Code updates until | Support until |
|:-------------:|:-------------:|:-------------:|:-------------:|:-------------:|
| OF-2.4.0-MNF, OF-2.4.0, OF-2.3.0 | OF-2.4.0 | 5 Dec. 2016 | 4 Dec. 2017 | 31 Mar. 2018 |
| OF-v1612+ | OF-v1612+ | 5 Dec. 2017 | 15 Sept. 2018 |   |
| OF-v1706[*](https://github.com/vincentcasseau/hyStrath/wiki/Contributions#list-of-contributors) | OF-v1706 | 12 May 2018 |   |   |
| OF-v1612+ | **Master** |   |   |   |

> **The Master branch will be using OF-v1706 from 15 Sept. 2018 onwards. The OF-v1706 branch will be merged with the Master branch on that day.**

<br><br>

---  

# Installation  
#### OF-v1706    
```sh
git clone https://github.com/vincentcasseau/hyStrath.git --branch OF-v1706 --single-branch && cd hyStrath/
```
+ CFD & DSMC:
```sh 
./install-all.sh nCPUs > logInstall 2>&1 &
```
+ CFD:
```sh 
./install-CFD.sh nCPUs > logInstall 2>&1 &
```
+ DSMC:
```sh 
./install-DSMC.sh nCPUs > logInstall 2>&1 &   
```
 
where _nCPUs_ is the number of processors to be used during the installation.

<br>

#### OF-v1612+    
```sh
git clone https://github.com/vincentcasseau/hyStrath.git --branch OF-v1612+ --single-branch && cd hyStrath/
```   

Other installation commands are identical to that of the OF-v1706 branch.

#### OF-2.4.0-MNF, OF-2.4.0, OF-2.3.0    
```sh
git clone https://github.com/vincentcasseau/hyStrath.git --branch OF-2.4.0 --single-branch && cd hyStrath/  
./install.sh   
```

<br><br>

---  

# Synchronisation
#### OF-v1706    
```sh
git pull origin OF-v1706  
``` 
+ CFD & DSMC:
```sh
./resync-all.sh nCPUs > logSync 2>&1 &
```
+ CFD: 
```sh
./resync-CFD.sh nCPUs > logSync 2>&1 &
```
+ DSMC: 
```sh
./resync-DSMC.sh nCPUs > logSync 2>&1 & 
```

where _nCPUs_ is the number of processors to be used during the synchronisation. 

<br>   

#### OF-v1612+    
```sh
git pull origin OF-v1612+ 
```  

Other sync commands are identical to that of the OF-v1706 branch.

<br>


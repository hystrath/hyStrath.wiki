# Compatibility

The OpenFOAM versions listed below are the only ones that are supported by this platform.  

#### Master branch  
+ OF-v1706: https://www.openfoam.com/releases/openfoam-v1706  

#### OF-v1612+ branch (CFD and DSMC modules)
+ OF-v1612+: https://www.openfoam.com/releases/openfoam-v1612+ 

#### OF-2.4.0 branch (CFD module)   
+ OF-2.4.0-MNF: https://github.com/MicroNanoFlows/OpenFOAM-2.4.0-MNF  
+ OF-2.4.0: http://openfoam.org/download/2-4-0-ubuntu  
+ OF-2.3.0: http://openfoam.org/download/2-3-0-ubuntu  

<br><br>

---  

# Maintenance  

<table>
  <tr>
    <td align="center"><b><i>hyStrath</i> branch</b></td>
    <td align="center"><b>OpenFOAM version</b></td>
    <td align="center"><b>Initial release</b></td>
    <td align="center"><b>Code updates until</b></td>
    <td align="center"><b>Support until</b></td>
  </tr>
  <tr>
    <td align="center">OF-2.4.0</td>
    <td align="center">OF-2.4.0-MNF, OF-2.4.0, OF-2.3.0</td>
    <td align="center">5 Dec 2016</td>
    <td align="center">4 Dec 2017</td>
    <td align="center">31 Mar 2018</td>
  </tr>
  <tr>
    <td align="center">OF-v1612+</td>
    <td align="center">OF-v1612+</td>
    <td align="center">5 Dec 2017</td>
    <td align="center">29 Aug 2018</td>
    <td align="center">30 Nov 2019</td>
  </tr>
  <tr>  
    <td align="center">OF-v1706<a href="https://github.com/vincentcasseau/hyStrath/wiki/Contributions#list-of-contributors">*</a></td>
    <td align="center">OF-v1706</td>
    <td align="center">12 May 2018</td>
    <td align="center" colspan="2">29 Aug 2018, merged into Master</td>
  </tr>
  <tr>
    <td align="center"><b>Master<b/></td>
    <td align="center">OF-v1706</td>
    <td align="center" colspan="3"> </td>
  </tr>
</table>

<br><br>

---  

# Installation  
#### OF-v1706
1. Download the source [.tgz files](https://www.openfoam.com/download/release-history.php) for Ubuntu (30/06/2017: OpenFOAM v1706) for both OpenFOAM and the ThirdParty  
2. Untar them  
3. Install the [system requirements](https://www.openfoam.com/documentation/system-requirements.php) 
4. Run the `./Allwmake` script in `$HOME/OpenFOAM/OpenFOAM-v1706/`    
5. Change directory to `$HOME/OpenFOAM/<username>-v1706/`    
6. Clone the hyStrath Github repository  
```sh
git clone https://github.com/vincentcasseau/hyStrath.git --branch master --single-branch && cd hyStrath/
```
7. Decide what solver(s) you wish to install
+ CFD, DSMC and hybrid PIC-DSMC:
```sh 
./install-all.sh 8 > logInstall 2>&1 &
```
+ CFD:
```sh 
./install-CFD.sh 8 > logInstall 2>&1 &
```
+ DSMC:
```sh 
./install-DSMC.sh 8 > logInstall 2>&1 &   
```
 
where _8_ is the number of processors to be used during the installation.

<br>

#### OF-v1612+    
```sh
git clone https://github.com/vincentcasseau/hyStrath.git --branch OF-v1612+ --single-branch && cd hyStrath/
```   

Other installation commands for the CFD and DSMC modules are identical to that of the master branch.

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
git pull origin master  
``` 
+ CFD, DSMC and hybrid PIC-DSMC:
```sh
./resync-all.sh 8 > logSync 2>&1 &
```
+ CFD: 
```sh
./resync-CFD.sh 8 > logSync 2>&1 &
```
+ DSMC: 
```sh
./resync-DSMC.sh 8 > logSync 2>&1 & 
```

where _8_ is the number of processors to be used during the synchronisation.

<br>   

#### OF-v1612+    
```sh
git pull origin OF-v1612+ 
```  

Other sync commands for the CFD and DSMC modules are identical to that of the master branch.

<br>


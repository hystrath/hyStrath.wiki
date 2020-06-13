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
1. Download the source .tgz files for Ubuntu (30/06/2017: OpenFOAM v1706) for both [OpenFOAM](https://sourceforge.net/projects/openfoam/files/v1706/OpenFOAM-v1706.tgz) and the [ThirdParty](https://sourceforge.net/projects/openfoam/files/v1706/ThirdParty-v1706.tgz)  
2. Untar them  
3. Install the [system requirements](https://www.openfoam.com/documentation/system-requirements.php): 
```sh
sudo apt-get update
sudo apt-get install build-essential flex bison cmake zlib1g-dev libboost-system-dev libboost-thread-dev libopenmpi-dev openmpi-bin gnuplot libreadline-dev libncurses-dev libxt-dev
sudo apt-get install qt4-dev-tools libqt4-dev libqt4-opengl-dev freeglut3-dev libqtwebkit-dev
sudo apt-get install libscotch-dev libcgal-dev
```
4. Run the `./Allwmake` script in `$WM_PROJECT_DIR`    
5. Change working directory to `$WM_PROJECT_USER_DIR`    
6. Clone the hyStrath Github repository:  
```sh
git clone https://github.com/vincentcasseau/hyStrath.git --branch master --single-branch && cd hyStrath/
```
7. Decide which module(s) you wish to install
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
 
where _8_ is the number of processors to be used during the installation (it can be edited).


<br><br>

---  

# Synchronisation
#### OF-v1706   

1. Change the current working directory to your local *hyStrath* repository
```sh 
cd $WM_PROJECT_USER_DIR/hyStrath
```
2. Grab online updates and merge them with your local work
```sh
git pull origin master  
``` 
3. Decide which module(s) you wish to synchronise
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

where _8_ is the number of processors to be used during the synchronisation (it can be edited).

<br>


<div class="paragraph"><p><br>
<br></p></div>
  
<p align="center">
<img src="https://github.com/vincentcasseau/hyStrath/blob/master/doc/images/hyFoamLogo.png" width="210">
</p>

# Anderson's Mach 2 laminar flat plate, with LTS

+ The working directory for the 2D planar laminar flat plate is located [here](https://github.com/vincentcasseau/hyStrath/tree/master/run/hyStrath/hyFoam/laminarFlatPlateLTS-Anderson).  

+ An on-line description of the case scenario will soon be added.  

+ View of the mesh created using _blockMesh_    

<p align="center">
<img src="https://github.com/vincentcasseau/hyStrath/blob/master/doc/images/tutorials/hyFoam/tutorial-laminarFlatPlateLTS-mesh.png" width="400">
</p>


+ Running this tutorial:  
`./Allclean`  
`./Allrun`  

<div class="paragraph"><p><br>
<br></p></div>

+ Monitoring:   
`gnuplot gnuplot/monitorResiduals`    

<p align="center">
<img src="https://github.com/vincentcasseau/hyStrath/blob/master/doc/images/tutorials/hyFoam/tutorial-laminarFlatPlateLTS-residuals.png" width="400">
</p>

<div class="paragraph"><p><br>
<br></p></div>


+ Flow visualisations using Paraview:  

<p align="center">
<img src="https://github.com/vincentcasseau/hyStrath/blob/master/doc/images/tutorials/hyFoam/tutorial-laminarFlatPlateLTS-fieldTt.gif" width="500">  
<img src="https://github.com/vincentcasseau/hyStrath/blob/master/doc/images/tutorials/hyFoam/tutorial-laminarFlatPlateLTS-fieldMach.gif" width="500">  
</p>

<div class="paragraph"><p><br>
<br></p></div>

+ Post-processing:   
`gnuplot gnuplot/monitorCd`   
`gnuplot gnuplot/monitorIntegratedWallHeatFlux`  

<p align="center">
<img src="https://github.com/vincentcasseau/hyStrath/blob/master/doc/images/tutorials/hyFoam/tutorial-laminarFlatPlateLTS-dragCoefficient.png" width="400">
<img src="https://github.com/vincentcasseau/hyStrath/blob/master/doc/images/tutorials/hyFoam/tutorial-laminarFlatPlateLTS-integratedWallHeatFlux.png" width="400">
</p>

+ Solution: IN PROGRESS
<p align="center">
<img src="" width="800">
</p>

> _IN PROGRESS_

<div class="paragraph"><p><br>
<br></p></div>


---  

##### Contributors: Jimmy-John O.E. Hoste, Dr Vincent Casseau
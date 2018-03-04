<div class="paragraph"><p><br>
<br></p></div>
  
<p align="center">
<img src="https://github.com/vincentcasseau/hyStrath/blob/master/doc/images/hyFoamLogo.png" width="210">
</p>

# Mach 9.3 HB2 configuration  

+ The working directory for the ogive-cylinder-flare HB2 configuration is located [here](https://github.com/vincentcasseau/hyStrath/tree/master/run/hyStrath/hyFoam/axisymmetric-HB2).  

+ An on-line description of the case scenario will soon be added.  

+ View of the mesh created using _blockMesh_    

<p align="center">
<img src="https://github.com/vincentcasseau/hyStrath/blob/master/doc/images/tutorials/hyFoam/tutorial-axisymmetricHB2-mesh.png" width="400">
</p>


+ Running this tutorial:  
`./Allclean`  
`./Allrun`  

<div class="paragraph"><p><br>
<br></p></div>

+ Monitoring:   
`gnuplot gnuplot/monitorResiduals`    


<div class="paragraph"><p><br>
<br></p></div>


+ Flow visualisations using Paraview:  

<p align="center">
<img src="https://github.com/vincentcasseau/hyStrath/blob/master/doc/images/tutorials/hyFoam/tutorial-laminarFlatPlateLTS-fieldTt.gif" width="600">
<img src="https://github.com/vincentcasseau/hyStrath/blob/master/doc/images/tutorials/hyFoam/tutorial-laminarFlatPlateLTS-fieldMach.gif" width="600">  
</p>

<div class="paragraph"><p><br>
<br></p></div>

+ Post-processing:   
`gnuplot gnuplot/monitorCd`   
`gnuplot gnuplot/monitorIntegratedWallHeatFlux`  


<div class="paragraph"><p><br>
<br></p></div>

+ Solution: IN PROGRESS

<div class="paragraph"><p><br>
<br></p></div>


---  

##### Contributors: Jimmy-John O.E. Hoste, Daniel E.R. Espinoza, Dr Vincent Casseau
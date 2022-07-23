To create model with multiple meshes made of particles first prepare everything as described in this tutorial. You can see that you can assign only one mesh in the mesh property in the system. But what if your model is made of multiple meshes? Go to the scripts folder which you imported during installation. Drag and drop "MultipleMeshes" script to your particle system (not model). Then drag and drop your object to the object field. Now when you start the game it will generate particle systems for each mesh parented to your object.  

**PLEASE NOTE:**  
* Delay field indicates a time before generating particle systems. This value CANNOT BE 0 if your system is enabled at start, it will freeze Unity.

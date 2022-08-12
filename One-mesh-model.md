To create 3D object made of particles, create a new particle system, set the speed of particles to 0 and expand the shape module. In the shape option choose mesh renderer or skinned mesh renderer if your object has deformable mesh. Drag and drop object with mesh renderer or skinned mesh renderer (it can be a child of your object) into mesh property. Drag and drop a texture to the texture property.  

**PLEASE NOTE:**  
* You need to increase particle amount in your system to see your model properly.
* Particles will spawn on the model, so if you want to move particle system you should move the model, not the system.
* Because particles are spawned on the model they can be hardly visible. To prevent it you can disable mesh renderer in your model components.

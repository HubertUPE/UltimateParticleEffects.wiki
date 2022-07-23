Creating particle Effects:  
There are two types of controlling particle effects:
* Particle Effect created at a specific location:  
/upe create location \<file name\> \<world\> \<x\> \<y\> \<z\> [particle type] [loop] [backwards] [collide] [id]  
File name – The name of file containing your particle effect  
Backwards – if the effect should be played from end to start  
Id – You can specify an id, so you can access this effect later. It is set by default to the file name.  
* Particle effect created at Entity location/following Entity  
/upe create entity \<file name\> \<entity\> [particle type] [follow] [rotate] [loop] [backwards] [collide] [id]  
File name – The name of file containing your particle effect  
Entity – Player name or Entity UUID. The particle effect will be created at entity’s location.  
Follow – true/false – if a position of the effect should be always entity’s position. The effect will follow the entity.  
Rotate – true/false – if a rotation of the effect should be always entity’s rotation. The effect will rotate with entity.  
Backwards – if the effect should be played from end to start  
Id – You can specify an id, so you can access this effect later. It is set by default to the file name.  

Permissions:  
* ultimateparticleeffects.op – gives you access to all plugin commands

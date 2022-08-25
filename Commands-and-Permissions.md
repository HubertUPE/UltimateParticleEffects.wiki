# Creating particle Effects:
### There are two types of creating particle effects:
* Particle Effect created at a specific location:  
/upe create location \<file name\> \<world\> \<x\> \<y\> \<z\> [particle type] [loop] [backwards] [collide] [scale] [id]  
File name – The name of your effect  
Loop - should the effect start again when it ends  
Backwards – should the effect be played from end to start  
Collide - should players collide with particles  
Scale - scale of the effect  
Id – You can specify an id, so you can access this effect later.
* Particle effect created at entity location/following entity  
/upe create entity \<file name\> \<entity\> [particle type] [follow] [rotate] [loop] [backwards] [collide] [scale] [id]  
File name – The name of your effect  
Entity – Player name or entity UUID. The particle effect will be created at entity location.  
Follow – should the effect follow the entity.  
Rotate – should the effect rotate with entity.  
Loop - should the effect start again when it ends  
Backwards – should the effect be played from end to start  
Collide - should players collide with particles  
Scale - scale of the effect  
Id – You can specify an id, so you can access this effect later.  

# Removing particle effects:
* Removing all particle effects:  
/upe removeall
* Removing specific particle effect:  
/upe remove \<effect id\>  

# Permissions:
* ultimateparticleeffects.op – gives you access to all plugin commands

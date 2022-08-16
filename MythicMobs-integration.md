Ultimate Particle Effects adds new mechanics and condition to controll particle effects.  
LocationParticleEffect  
Creates an effect at target location.  
Aliases: lpe  
| Attribute | Aliases | Description | Default value |
|-----------|---------|-------------|---------------|
|filename|file_name, file, f|The name of the effect file|
|particletype|particle_type, particle, pt, p| You can see all particle types [here](https://jd.papermc.io/paper/1.19/org/bukkit/Particle.html)|REDSTONE
|id||You can specify an id, so you can access this effect later|
|loop||Should the effect start again when it ends|false
|backwards|backward|Should the effect be played from end to start|false
|collide|collisions, collision, collides, col|Should players collide with particles|false

EntityParticleEffect  
Creates an effect at entity location/following entity.  
Aliases: epe
| Attribute | Aliases | Description | Default value |
|-----------|---------|-------------|---------------|
|filename|file_name, file, f|The name of the effect file|
|particletype|particle_type, particle, pt, p| You can see all particle types [here](https://jd.papermc.io/paper/1.19/org/bukkit/Particle.html)|REDSTONE
|id||You can specify an id, so you can access this effect later|
|follow||Should the effect follow the entity|true
|rotate||Should the effect rotate with entity|true
|loop||Should the effect start again when it ends|false
|backwards|backward|Should the effect be played from end to start|false
|collide|collisions, collision, collides, col|Should players collide with particles|false
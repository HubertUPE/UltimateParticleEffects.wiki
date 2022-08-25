Ultimate Particle Effects adds new mechanics and condition to controll particle effects.  
# Mechanics
## LocationParticleEffect  
### Description:
Creates an effect at target location.  
### Aliases: 
lpe  
| Attribute | Aliases | Description | Default value |
|-----------|---------|-------------|---------------|
|filename|file_name, file, f|The name of the effect file|
|particletype|particle_type, particle, pt, p| You can see all particle types [here](https://jd.papermc.io/paper/1.19/org/bukkit/Particle.html)|REDSTONE
|id||You can specify an id, so you can access this effect later|
|loop||Should the effect start again when it ends|false
|backwards|backward|Should the effect be played from end to start|false
|collide|collisions, collision, collides, col|Should players collide with particles|false
|scale|size|The scale of the effect|1
### Example:
\- lpe{f=example} @selflocation

## EntityParticleEffect  
### Description
Creates an effect at entity location/following entity.  
### Aliases: 
epe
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
|scale|size|The scale of the effect|1
### Example:
\- epe{f=example} @self

## RemoveParticleEffect  
### Description:
Removes specific particle effect.  
### Aliases: 
rpe  
| Attribute | Aliases | Description | Default value |
|-----------|---------|-------------|---------------|
|id||The ID of the effect you want to remove|
### Example:
\- rpe{id=example}
## RemoveAllParticleEffects
### Description:
Removes all particle effects.
### Example:
\- RemoveAllParticleEffects

## TintParticleEffect
### Description:
Tints the effect to a specific color.  
### Aliases:
tpe
| Attribute | Aliases | Description | Default value |
|-----------|---------|-------------|---------------|
|id||The ID of the effect you want to tint|
|duration|d|Duration in ticks, after this time the tint will disappear|10|
|color|colour, col, c|The hex color of the tint effect|#ff0000
### Example:
\- tpe{id=example, d=20, color=#00e33d
# Conditions
## CollidesWithParticles
### Description:
Checks if caster/target collides with particles.
### Aliases:
CollideWithParticles
| Attribute | Aliases | Description | Default value |
|-----------|---------|-------------|---------------|
|id||The ID of the effect you want to check for collisions. If not given will check for collisions with all active effects.|
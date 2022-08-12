If you don’t have a ready Unity project, please see [[Installation|Installation]].
1. Creating particle effect  
On the top of the screen select GameObject > Effects > Particle System.  
![obraz](https://user-images.githubusercontent.com/109823960/184408032-b88c1458-159b-4a92-819f-0d7bf3e74c04.png)
A new particle system will appear. You can rename it to whatever you want (cannot contain spaces), this name will be used by the plugin. In transform component set position in every dimension to 0 so an effect created in Minecraft will be in the same position you will create it. You can change these values to create offset of the effect.  
![obraz](https://user-images.githubusercontent.com/109823960/184411731-3ab4c5d9-ba09-4e52-9921-0b10a5650d0d.png)
2. Changing particle properties  
You can change every particle property expect these located in: Texture Sheet Animation, Lights, Trails, and Renderer. Changing them will not affect how particle effect will look in Minecraft. The best way of understanding what each property do is to test them yourself. You can also read unity documentation [here](https://docs.unity3d.com/Manual/class-ParticleSystem.html).  
![obraz](https://user-images.githubusercontent.com/109823960/184411977-468ded21-eb50-46ef-8d4f-1c8a130dc3b5.png)
3. Exporting particle effect  
To export your particle system, you have to open scripts folder, which you imported in the installation process, in your assets folder. Drag and drop the “SaveEffect” script on your particle effect. In Save Effect script properties set “duration” to duration of your effect in ticks. Now when you enter play mode it will start recording the effect. Wait until information about saved effect appears in the console. Then you can exit play mode. Now go to Assets/Effects. You should see a new file with a name of the object with “SaveEffect” script. If you don’t click right mouse button and select “refresh”.
4. Importing effect to Minecraft   
Copy the effect file to Effects folder inside plugin folder. You can use this command in game to test your effect:  
**/upe create location \<effect name\>**  
For more information see [[Commands and parmissions|Commands and permissions]] and [[MythicMobs integration|MythicMobs integration]].  
**PLEASE NOTE:**  
**You don’t have to reload plugin/restart server when importing particle effects.**

### 1. Importing 3D objects into Unity  
To import an object into Unity, you can just drag and drop your object into your assets folder.
### 2. Prepairing your model
Drag and drop the model from the assets folder to the scene. Look at the hierarchy and click the arrow to expand a list of child objects. Check parent object and every child object and count how many mesh renderers/skinned mesh renderers they have.  
If your object has only one mesh renderer/skinned mesh renderer, follow [[this|One mesh model]] tutorial.  
If your object has multiple mesh renderers, follow [[this|Multiple meshes model]] tutorial.

**If you are still unsure, add "CheckHowManyMeshes" script to your model (not the effect) and click start button. The information about how many meshes your model has will appear in the console.**

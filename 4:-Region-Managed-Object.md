This component should go on every object that you want controlled by the region system. Although it is primarily focused on lights you can use it to control any GameObject if desired.

## Settings
* Object Type: If set to light the GameObject must have a light component attached or you must provide on in the inspector interface.
* Center Offset: The point that is used for the ray test when baking. Adjust it to roughly match the position of the light component if not attached directly to the object.
* Debug Raytracing: Will draw the rays of the light after bake (Scene view only).


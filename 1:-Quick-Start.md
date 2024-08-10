### Step 1: Create layers.
Create 2 new layers "Region" and "LightInfluenceMesh".

### Step 2: Create the Region Manager.
Right click in the hierarchy and select Light Regions -> Region Manager

### Step 3: Create a Region.
Then right click the hierarchy again and select Light Region -> Region

### Step 4: Create more Regions.
 Populate the scene with regions. Try to avoid overlapping them.
* Tip 1: It's usually easier to start with the most open areas first.
* Tip 2: Using the 'Fit' button on the region's inspector menu will attempt to fit to the space by raycasting in each direction.

### Step 5: Bake.
Go to the Region Manager and check both 'Bake occlusion' and 'Bake influence' and then select 'Bake'. It will start baking the light occlusion.
* Note: You may not need the light influence system as it won't affect performance very much unless the scene geometry is complex. 

### Step 6: Add a Region Updater
Right click and add a 'Region Updater' from the hierarchy. By default it will track the main camera. If this is not the desired behavior pick a transform instead.

### Step 7: Add a Shadow Updater
If you are using the influence system add an ActiveShadowUpdater component to the GameObjects that should cast real-time shadows.
* Tip 1: If an object is animated (A character with an idle animation for example) select enable 'Cast While Still' or the shadows will freeze if the GameObject's actual position isn't changing.
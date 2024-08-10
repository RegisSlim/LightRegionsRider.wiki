This is the core component that controls all the regions in a scene.

## Settings

### Bake Occlusion

* Bounces per ray: How many bounces each raycast should take. Default value is 3.
* Rays per light: How many rays each light casts during the baking process. Default value is 1024.
* Occlusion baking LayerMask: The LayerMask used to bake the occlusion. Should be set to the layers that are visible to the player.
* Region Layer: Should be set to 'Region' or other specified layer. See Quick Start Guide.

### Bake Influence

* Influence mesh layer: Should be set to 'LightInfluenceMesh' or other specified layer. See Quick Start Guide.
* Mesh projection subdivisions: The amount of subdivisions the light projection mesh gets before projecting. Higher values tend to result in more accurate influence meshes but higher vertex count meshes. Default value is 2.
* Mesh post decimation factor: After the mesh is generated and before it gets handed off to the mesh collider it is decimated with a planar algorithm. Raising this value will create less vertices and lowering it will create more.





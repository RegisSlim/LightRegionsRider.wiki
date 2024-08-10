The region component contains all it's connected regions and overrides.

## Overrides
Overrides are a way to connect or disconnect regions manually if desired.

Select a region in the inspector and ensure that gizmos are enabled.
* Yellow = Unconnected
* Cyan = Connected
* Green = Positive override
* Red = Negative override

A positive override ensures that the region will always be connected to the other regardless of bake output.

A negative override does the reverse.

## Settings
* Fit Layer Mask: The LayerMask should be set to the same layer as your level geometry and the region layer. If the 'Region' layer is not selected the fit tool will not work as intended.
* Fit Range: The maximum range the region will try to fit to.
* Fit Horizontal Thickness: The horizontal offset from the raycast hit point. Useful for compensating for the thickness of walls.
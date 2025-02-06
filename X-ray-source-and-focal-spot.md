The focal spot is modeled by a number of sample points, each defined by a location (x,y,z) and its relative weight w. These locations and weights are defined by a source callback function, specified by<br>

<code>cfg.callback_source = <i>'SourceCallbackFunctionName'</i>;</code></br>

CatSim includes callback functions <code>Source_Uniform.m</code> to define a uniform (rectangular) focal spot, <code>Source_Gaussian.m</code> to define a Gaussian focal spot, and <code>Source_Performix.m</code> to define a typical bi-modal Performix focal spot. Input arguments these callback functions include:

<code>cfg.target_angle = <i>SourceTargetAngle_Degrees</i>;</code></br>

the angle of the target (degrees) relative to the xy-plane: a positive angle means that the plane of the focal spot is tilted away from the positive y-axis in the negative z-direction (similar to gantry tilt angle).<br> 

<code>cfg.fs_width = <i>FocalSpotWidth_Millimeters</i>;</code></br>

the width of the focal spot (x-direction) (mm).<br>

<code>cfg.fs_length = <i>FocalSpotOpticalLength_Millimeters</i>;</code></br>

the (optical) length of the focal spot (z-direction) (mm), as viewed from the detector.<br>

Instead of defining the (optical) length, one can also specify<br>

<code>cfg.fs_thermal_length = <i>FocalSpotThermalLength_Millimeters</i>;</code></br>

the thermal length of the focal spot (yz-direction) (mm). If both are specified, the thermal length will be ignored and computed from the (optical) length.<br>

In addition to the source locations and weights, the source callback functions also associate a planar convex hull with the focal spot, defined by a number of corner points. It is the responsibility of the user to ensure that all sample points are inside the hull, as seen from the detector.
The source callback functions also associate three unit vectors with the source: front represents the central direction of the x-ray beam, lateral represents the lateral or fan direction, and long represents the longitudinal or cone direction. These are used to define a direction-dependent flux profile, source collimation, bowtie, ...<br>

The source and focal spot are defined as a structure src containing the following fields:
```
src.n_samples	number of source samples
src.samples	[3 x n_samples] array of (x,y,z)
src.weights	[n_samples] array of weights
src.front	3D vector defining the central direction of the x-ray beam
src.lateral	3D vector defining the lateral (fan) direction of the x-ray beam
src.long	3D vector defining the longitudinal (cone) direction of the x-ray beam
src.n_corners	number of corners of a convex and planar focal spot region
src.corners	[3 x n_corners] array of (x,y,z) coordinates of the corners
```
<b>Note:</b> In order to take full advantage of the focal spot and detector models, and correctly model spatial resolution, appropriate oversampling must be utilized.  See the Sampling section of the Wiki.


<br>

[Back to Main menu](https://github.com/xcist/documentation/wiki)
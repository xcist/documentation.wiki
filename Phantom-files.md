Any of the phantoms can be converted to a voxelized phantom using the function <code>catvoxel.m</code>. This will produce output that can be used by <code>catdose.m</code> and <code>catscatter.m</code> as well as by <code>catsim.m</code>.<br>

The routine that reads and parses the phantom is specified using
<code>cfg.callback_phantom = '<i>PhantomCallback</i>';</code><br>
where '<i>PhantomCallback</i>' is one of

* Phantom_Analytic
* Phantom_NCAT
* Phantom_Voxelized
* Phantom_Polygonal

<br>
This is set according to which type of phantom file is used, and which projector callback is specified. For details of these dependencies see Table 1: Phantom types and associated callback functions.<br>


The phantom file is given by<br>

<code>cfg.phantom_filename = '<i>FileName</i>';</code><br>

where <i>FileName</i> is a file with extension <code>.pp</code> (FORBILD syntax), <code>.ppm </code>(CatSim syntax), or <code>.nrb</code> (NCAT syntax). These can be located in the phantoms directory, but a full path can be included optionally, or the file can be specified relative to the current working directory.<br>
* [Analytic phantoms](https://github.com/xcist/main/tree/master/gecatsim/phantom)
* [NCAT phantoms](https://github.com/xcist/phantoms-NURBS)
* [Voxelized phantoms](https://github.com/xcist/phantoms-voxelized)
* [Polygonal phantoms](https://github.com/xcist/phantoms-polygonal)


<code>cfg.phantom_scale = <i>ScaleFactor</i>;<br>

is an optional scale factor to be applied to the phantom. Generally CatSim uses mm for all dimensions. 

For analytical phantom, two formats are supported: `pp` and `ppm`. When a `pp` phantom is used, ` phantom.force_phantom_conversion = 1` should be set so that the phantom format can be converted to `ppm` and correctly read by XCIST.
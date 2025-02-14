# Phantoms and projectors

There are several different phantom types/formats, including
* voxelized,
* analytic,
* polygonal, and
* NURBS (the format for files produced by XCAT software).

Each type requires its own projector because, as a ray is traced from the source to the detector, we need to determine the pathlength though each material in the phantom, as well as the volume fraction of that material. Determination of the pathlength and material properties depends on the phantom format, hence the need for projectors that can parse each format.

Voxelized files are specified as one or more 2D images. For details about the format, see
* [Phantom files: Voxelized format](https://github.com/xcist/documentation/wiki/Phantoms-and-projectors#voxelized-file-format)

Because voxelized phantoms are specified as images, they can be visualized using an image viewer. For details about visualization using ImageJ, see
[Viewing image files using ImageJ](NEW-‐-User-Manual-(under-construction)#viewing-xcist-image-files-using-imagej).

The latter three phantom types are specified in text files, each with their own unique format. For details about those formats, see
* [Phantom files: Analytic format](https://github.com/xcist/documentation/wiki/Phantoms-and-projectors#analytic-file-format)
* [Phantom files: Polygonal format](https://github.com/xcist/documentation/wiki/Phantoms-and-projectors#polygonal-file-format)
* [Phantom files: NURBS format](https://github.com/xcist/documentation/wiki/Phantoms-and-projectors#nurb-file-format)

These phantom types are difficult to visualize, because it would be necessary to parse the file and render an image of what it describes. At this time, no such utilities are provided with XCIST.

## [CatVoxel](https://github.com/xcist/documentation/wiki/CatVoxel) (future content)

## Voxelized File Format

### Projector<br>
As explained in the Wiki manual page [Simulation Models and Software Architecture](https://github.com/xcist/documentation/wiki/Simulation-Models-and-Software-Architecture), CatSim is in principle able to use different phantom types, provided a C library is provided to perform the corresponding projection operations. The projector is specified by the field<br>

<code>cfg.callback_projector = *'ProjectorCallbackFunctionName'*;</code><br>

Where _ProjectorCallbackFunctionName_ is one of
```
'C_Projector_Analytic'
'C_Projector_NCAT'
'C_Projector_Polygon'
'C_Projector_Voxelized'
```
These all have been reasonable well tested, with the exception of the polygon projector. Prior to Release 5.7, the voxelized projector was limited to a monochromatic spectrum and a single material (water). With Release 5.7, we extended the voxelized projector to perform polychromatic simulations of multi-material voxelized phantoms.<br>

The core <code>catsim.m</code> routine has only a few calls to the C libraries. The various components in the projection process are parsed and passed to C in the following sequence, via the routines specified by these variables:
```
cfg.callback_getphantom
cfg.callback_setMaterial
cfg.callback_setSource
cfg.callback_setDetector
cfg.callback_projector
```
The type of phantom that is used determines the projector callback required, which in turn determines the callback that will be used for each of the others. This relationship is summarized in <b>Table 1: Phantom types and associated callback functions</b>. <br>

Some projectors also use the following fields:<br>

The maximum number of threads is specified using<br>
<code>cfg.n_threads=1;</code>

The detector bounding box computation is specified using<br>
<code>cfg.detector_bounding_box_strategy=2;</code>

where 1 means that only v limits are computed for the detector bounding box, and 2 means that both u and v limits are used.

**Table 1: Phantom types and associated callback functions** 
![](https://github.com/xcist/documentation/blob/master/images/CatSim_Manual_Figure_Table_1.png)

### The voxelized projector
#### Voxelized projector usage
Obviously, the first thing the voxelized projector needs is a voxelized phantom. Please read the CatVoxel section of the Wiki.<br>

The features in an analytic phantom are continuous (not approximated as discrete linear elements), therefore these produce “ideal” simulation results – there is no relationship between the intrinsic phantom characteristics and the pixel size of the detector, or the voxel size in the reconstruction matrix. In contrast, a voxelized phantom inherently contains linear segments that might represent continuous curves. Therefore, one needs to be cautious about the precision of the voxelized phantom uses, depending on the application.<br>

In general, we recommend that the voxelized phantom contain voxels where<br>

•	The phantom voxel size in X and Z is smaller than the detector size in X and Z, divided by the geometric magnification.<br>
•	The phantom voxel size in X, Y, and Z is smaller than the reconstruction matrix size in the same directions.<br>

In some cases, a voxelized phantom with somewhat large voxels (e.g. > 1 mm) may be perfectly adequate for the application. But typically, the voxelized phantom should have sub-millimeter voxels.<br>

The effect of the choice of phantom voxel size relative to reconstruction voxel size is illustrated in section [Voxelized projector validation](#voxelized-projector-validation).<br>

Because voxelized phantoms are image volumes for each material, the total memory required for a phantom of many materials could be large, especially if the phantom represents a large object (in XY and Z), is made with high resolution (many small voxels), and includes many materials.<br>

Required memory can be calculated by<br>

<code>M = NumVoxelsX * NumVoxelsY * NumVoxelsZ * NumMaterials * 4 bytes per voxel</code>

As extreme examples, a (200 mm)<sup>3</sup> phantom with 2 materials, represented as a (100 pixel)<sup>3</sup> volume (i.e. 2 mm voxels), will require only 8 MB of memory.<br>

However, a (500 mm)<sup>3</sup> phantom with 20 materials, represented as a (1k pixel)<sup>3</sup> volume (i.e. 0.5 mm voxels), will require 80 GB of memory.<br>

If the required memory size can fit in available RAM, then the entire phantom can be loaded at once, and the simulation will be most efficient. Alternatively, one material can be loaded into RAM at a time. However, this needs to be repeated for each view, therefore efficiency and simulation performance suffer dramatically. The behavior of the voxelized projector in this regard is specified by<br>

<code>cfg.enough_memory_for_voxelized_phantom = <i>Flag</i>;</code>

If the flag is set to 1, CatSim will attempt to load the entire phantom, and a fatal error will occur if there is insufficient memory. In that case, the flag must be set to 0 in order to perform the simulation.

#### Voxelized projector validation
To validate the voxelized projector when using multiple materials and a polychromatic spectrum, we ran two experiments, using multiple variations in each. One experiment used an analytic phantom and the analytic and voxelized projectors; the second experiment used an NCAT phantom and the NCAT and voxelized projectors. In each experiment, we compared the results of the two projectors after reconstructing images using identical reconstruction parameters.<br>

For the configuration files used for these experiments, see <br>

```
/base/samples/test_uniformity/readme.txt
/base/samples/test_NCAT/readme.txt
```


All experiments were performed under the following conditions:
1.	Multi-material phantoms were used.
2.	A 120 kVp spectrum was applied, using (12) 10 keV bins.
3.	“LightSpeed VCT” system and detector geometry were used. For some of Experiment 2, the detector pixels were binned 4X and the number of views was reduced 4X.
4.	<u>No source or detector oversampling</u> was used for the analytic and NCAT projectors.
5.	Oversampling of 11 was used when voxelizing the phantoms.<br>



* [Polygonal Phantoms](https://github.com/xcist/documentation/wiki/Polygonal-Phantoms)
* [NURB Phantoms](https://github.com/xcist/documentation/wiki/NURB-Phantoms)
* [Hybrid Phantoms](https://github.com/xcist/documentation/wiki/Hybrid-Phantoms)
* [Dynamic Phantoms](https://github.com/xcist/documentation/wiki/Dynamic-Phantoms)
* [Large Phantoms on LSF](https://github.com/xcist/documentation/wiki/Large-Phantom-Files-on-LSF)

<br>



[Back to Main menu](https://github.com/xcist/documentation/wiki)


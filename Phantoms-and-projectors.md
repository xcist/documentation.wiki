# Phantom

Any of the phantoms can be converted to a voxelized phantom using the function <code>catvoxel.m</code>. This will produce output that can be used by <code>catdose.m</code> and <code>catscatter.m</code> as well as by <code>catsim.m</code>.<br>

The routine that reads and parses the phantom is specified using
<code>cfg.callback_phantom = '<i>PhantomCallback</i>';</code><br>
where '<i>PhantomCallback</i>' is one of
```
'Phantom_Analytic'
'Phantom_NCAT'
'Phantom_Voxelized'
```
<br>
This is set according to which type of phantom file is used, and which projector callback is specified. For details of these dependencies see Table 1: Phantom types and associated callback functions.<br>


The phantom file is given by<br>

<code>cfg.phantom_filename = '<i>FileName</i>';</code><br>

where <i>FileName</i> is a file with extension <code>.pp</code> (FORBILD syntax), <code>.ppm </code>(CatSim syntax), or <code>.nrb</code> (NCAT syntax). These can be located in the phantoms directory, but a full path can be included optionally, or the file can be specified relative to the current working directory.<br>

<code>cfg.phantom_scale = <i>ScaleFactor</i>;<br>

is an optional scale factor to be applied to the phantom. Generally CatSim uses mm for all dimensions. 

# Phantoms and projectors

There are several different phantom types/formats, including
* voxelized,
* analytic,
* polygonal, and
* NURBS (the format for files produced by XCAT software).

Each type requires its own projector because, as a ray is traced from the source to the detector, we need to determine the pathlength though each material in the phantom, as well as the volume fraction of that material. Determination of the pathlength and material properties depends on the phantom format, hence the need for projectors that can parse each format.

Voxelized files are specified as one or more 2D images. For details about the format, see
* [Phantom files: Voxelized format](https://github.com/xcist/documentation/wiki/NEW-%E2%80%90-Physics-Models-(under-construction)#voxelized-file-format)

Because voxelized phantoms are specified as images, they can be visualized using an image viewer. For details about visualization using ImageJ, see
[Viewing image files using ImageJ](NEW-‐-User-Manual-(under-construction)#viewing-xcist-image-files-using-imagej).

The latter three phantom types are specified in text files, each with their own unique format. For details about those formats, see
* [Phantom files: Analytic format](https://github.com/xcist/documentation/wiki/NEW-%E2%80%90-Physics-Models-(under-construction)#analytic-file-format)
* [Phantom files: Polygonal format](https://github.com/xcist/documentation/wiki/NEW-%E2%80%90-Physics-Models-(under-construction)#polygonal-file-format)
* [Phantom files: NURBS format](https://github.com/xcist/documentation/wiki/NEW-%E2%80%90-Physics-Models-(under-construction)#nurb-file-format)

These phantom types are difficult to visualize, because it would be necessary to parse the file and render an image of what it describes. At this time, no such utilities are provided with XCIST.

## Voxelized File Format

### Projector<br>
As explained in the Wiki manual page [Simulation Models and Software Archiecture](https://github.com/xcist/documentation/wiki/Simulation-Models-and-Software-Architecture), CatSim is in principle able to use different phantom types, provided a C library is provided to perform the corresponding projection operations. The projector is specified by the field<br>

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
The type of phantom that is used determines the projector callback required, which in turn determines the callback that will be used for each of the others. This relationship is summarized in Table 1: Phantom types and associated callback functions. <br>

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


## Analytic File Format
<img align="right" width="20%" src="https://github.com/xcist/documentation/blob/master/images/CatSim_Manual_Figure_Section_18.2.png">

CatSim was originally developed to simulate the following analytic objects: cylinders, ellipsoids, boxes, and clipping planes. Subsequently, the capability to simulate other analytic objects has been added including hyperboloids of one plane, hyperboloids of two planes, cones, and tori (see figure to the right). However, the FORBILD phantom model does not support all these objects. For this and other reasons, we developed a new phantom format that’s based on Matlab syntax. We use the extension <code>.ppm</code> for the new (Matlab-based) format.

This syntax supports phantom files that contain <b>one</b> of two classes of shapes: analytic and polygonal.<br>

For analytic phantoms, use <code>cfg.callback_projector = 'C_Projector_Analytic';</code><br>

For polygonal phantoms, use <code>cfg.callback_projector = 'C_Projector_Polygon';</code><br>

Files in the .ppm file syntax are read in by executing them as Matlab scripts. At the end of execution, it is expected that each object in the phantom will be stored in a structure called <code>object</code>, and a list of the materials will be stored in a cell array called <code>materialList</code>. The object structure contains various fields as described below.<br>

<u>These fields are relevant to analytic and polygonal phantoms</u>:<br>

<table>
<tr>
<td><code>object.material</code></td>
<td>filename that describes the material or an index into the <code>materialList</code> (for example, if the <code>materialList</code> contains <code>‘water’</code>, and <code>‘bone’</code>, one could use the number 2 instead of the string <code>‘bone’</code>.</td>
</tr>

<tr>
<td><code>object.density</code></td>
<td>A density relative to the default density of the material.</td>

</table>

<u>These fields are relevant only to polygonal phantoms</u>:<br>

<table>
<tr>
<td><code>object.vertices</code></td>
<td>The vertices of the polygon</td>
</tr>

<tr>
<td><code>object.tri_inds</code></td>
<td>The indices of the vertices of each triangular face.  Faces with more than three vertices should be subdivided into triangles.</td>
</tr>
</table>


<u>These fields are relevant only to analytic phantoms</u>:

<table>
<tr>
<td><code>object.center</code></td>
<td>The center of the object</td>
</tr>

<tr>
<td><code>object.half_axes</code></td>
<td>The size of the object along 3 object axes</td>
</tr>

<tr>
<td><code>object.euler_angs</code></td>
<td>Three rotation angles that are applied sequentially (about z, y, and z axes respectively) in order to rotate the object to the desired orientation</td>
</tr>

<tr>
<td><code>object.type</code></td>
<td>can be any of the following: <code>Ellipsoid, Cylinder, Torus, Cone, Hyperboloid2, Hyperboloid1, VesselSeg, Box</code></td>
</tr>

<tr>
<td><code>object.axial_lims</code></td>
<td>Simple way to establish two basic clipping planes for cones and hyperboloids</td>
</tr>

<tr>
<td><code>object.shape</code></td>
<td>Used only for the torus object to define the thickness relative to the radius of curvature</td>
</tr>

<tr>
<td><code>object.clip</code></td>
<td>A set of clipping planes specified as a vector and a distance</td>
</tr>

<tr>
<td><code>object.name</code></td>
<td>object name (optional... used in PhantaSee)</td>
</tr>

<tr>
<td><code>object.color</code></rd>
<td>optional... used only in PhantaSee</td>
</tr>

<tr>
<td><code>object.group</code></td>
<td>optional... used only in PhantaSee</td>
</tr>

<tr>
<td><code>object.transparency</code></td>
<td>optional... used only in PhantaSee</td>
</tr>

</table>

There are many ways to structure the phantom description file since it is executed within Matlab. The most straightforward (and verbose) way to specify a given object is to set each parameter of each object on a separate line. For example:<br>

```
object{1}.center = [0.000000 0.000000 0.000000];
object{1}.half_axes = [108.000000 108.000000 17.500000];
object{1}.euler_angs = [0.000000 0.000000 0.000000];
object{1}.density = 1.000000;
object{1}.type = 'Cylinder';
object{1}.material = 'water';
object{1}.axial_lims = [0.000000 0.000000];
object{1}.shape = 0.000000;
object{1}.clip = [];
object{1}.color = [1.000000 0.000000 0.000000];
object{1}.group = 0;
object{1}.transparancy = 0.000000;   
```
<br>
Note that this can be problematic if you have a phantom of 100 objects and you want to add an object at the beginning of the list such that the former object 1 becomes object 2, the former object 2 becomes object 3 and so on. It is better, therefore, to use the function <code>AddObject()</code> to add the objects into the phantom as in the example <code>.ppm</code> file. Note also that most parameters have default values (the half_axes parameter does not), so there is no need to specify a parameter if you are happy with the default. There is a default header for <code>.ppm</code> files as follows:<br>
<br>

```
obj=[];object=[];
update = '[obj,object]=AddObject(obj,object,materialList);'
```

If this header is included, you can specify an object in a variable called obj and then evaluate the update step to add it to the phantom (which is stored in object).<br>

Furthermore, loops can be used to add many objects (e.g. resolution bars) with a small amount of code.<br>

## Polygonal File Format

Body phantoms are described in the [NCAT NURB syntax](https://github.com/xcist/documentation/wiki/NEW-%E2%80%90-Physics-Models-(under-construction)#nurb-file-format), while lesion phantoms are described as mesh, triangular polygons. Several lesion phantoms can be described in a single file.

The polygonal mesh syntax is described as follows:
* The file name starts with "tmod_" to indicate a mesh phantom
* For each lesion model described in the file:
     * The first line describes the phantom object
     * The second line denotes the material (see [Table 2](https://github.com/xcist/documentation/wiki/NEW-%E2%80%90-Physics-Models-(under-construction)#:~:text=Table%202%3A%20NCAT%20Materials) below)
     * The third line is an integer describing the total number of triangles that make up the phantom
     * Each line that follows consists of three sets of x,y,z coordinates that describe the three vertices of a triangle in three-dimensional space.




Example: the file "tmod_lung_lesion_8mm.nrb" describes six different lesion phantoms made up of muscle material: 8 mm-, 7 mm-, 6 mm-, 11 mm-, another 11 mm-, and another 6 mm-long lesion. The first six lines for the 8 mm and 7 mm phantoms are excerpted from "tmod_lung_lesion_8mm.nrb" below: the 8 mm is made up of 80,636 triangles, the 7 mm is made of 49,938 triangles:

```
tmod_lung_lesion_8mm
1
80636
-11.842316,12.247543,122.757446 -11.817810,12.261429,122.778320 -11.836731,12.230606,122.772827 
-11.836731,12.230606,122.772827 -11.817810,12.261429,122.778320 -11.845520,12.235504,122.801025 
-11.817810,12.261429,122.778320 -11.842712,12.252777,122.817139 -11.845520,12.235504,122.801025 
...

tmod_lung_lesion_7mm
1
49938
-69.139404,8.895981,126.426636 -69.155350,8.924042,126.414673 -69.183807,8.918701,126.470337 
-69.183807,8.918701,126.470337 -69.205612,8.875168,126.515503 -69.139404,8.895981,126.426636 
-69.155350,8.924042,126.414673 -69.194672,8.933533,126.446289 -69.183807,8.918701,126.470337 
...

```

## NURB File Format


For these phantoms, use<br>
<code>cfg.callback_projector = 'C_Projector_NCAT';</code><br>

Two programs, which are not part of CatSim, are used to produce phantoms in this format. These programs, developed by Paul Segars, et. al., are called NCAT and XCAT. Therefore, the resulting phantoms, and the functions associated with using them, often contain NCAT or XCAT in their names. Both NCAT and XCAT produce phantoms in the NURB format.<br>

<u>Note to GE’s academic collaborators</u>: To obtain the software required to produce NCAT phantoms, please contact Paul Segars at [paul.segars@duke.edu](https://radiology.duke.edu/profile/william-paul-segars).<br>

NCAT and XCAT phantoms are described in files with the .nrb extension. This format is used to specify non-uniform rational b-spline (NURBS) objects for use with the ncat projector. There are <i>m × n</i> control points that specify a mesh that controls the shape of the NURBS object.  For more information on NURBS, Wikipedia is a good resource. The files have a series of objects, with each object specified as follows:<br>

<i>\**object_name<br>
material_id<br>
m </i>:M<br>
<i>n</i> :N<br>


U Knot Vector<br>
<i>u(1)<br>
...<br>
u(n+4)</i><br>

V Knot Vector<br>
<i>v(1)<br>
...<br>
v(m+4)</i><br>

Control Points<br>
<i>c(1,1)<br>
...<br>
c(1,n)<br>

<i>c(2,1)<br>
...<br>
c(2,n)<br>
...<br>
...<br>
c(m,1)<br>
...<br>
c(m,n)</i><br>

The <i>material_id</i> is a number from 0 to 34 that specifies the material. The ncat materials are as follows:<br>

<table>
<figcaption><b>Table 2: NCAT Materials</b></figcaption>
<tr><td><b>material_id</b></td>	<td><b>Material</b></td></tr>
<tr><td>0</td>	<td>ncat_water</td></tr>
<tr><td>1</td>	<td>ncat_muscle</td></tr>
<tr><td>2</td>	<td>	ncat_lung</td></tr>
<tr><td>3</td>	<td>	ncat_dry_spine</td></tr>
<tr><td>4</td>	<td>	ncat_dry_rib</td></tr>
<tr><td>5</td>	<td>	ncat_adipose</td></tr>
<tr><td>6</td>	<td>	ncat_blood</td></tr>
<tr><td>7</td>	<td>	ncat_heart</td></tr>
<tr><td>8</td>	<td>	ncat_kidney</td></tr>
<tr><td>9</td>	<td>	ncat_liver</td></tr>
<tr><td>10</td>	<td>	ncat_lymph</td></tr>
<tr><td>11</td>	<td>	ncat_pancreas</td></tr>
<tr><td>12</td>	<td>	ncat_intestine</td></tr>
<tr><td>13</td>	<td>	ncat_skull</td></tr>
<tr><td>14</td>	<td>	ncat_cartilage</td></tr>
<tr><td>15</td>	<td>	ncat_brain</td></tr>
<tr><td>16</td>	<td>	ncat_spleen</td></tr>
<tr><td>17</td>	<td>      ncat_iodine_blood</td></tr>
<tr><td>18</td>	<td>      ncat_iron</td></tr>
<tr><td>19</td>	<td>      ncat_pmma</td></tr>
<tr><td>20</td>	<td>      ncat_aluminum</td></tr>
<tr><td>21</td>	<td>      ncat_titanium</td></tr>
<tr><td>22 </td>	<td>     ncat_air</td></tr>
<tr><td>23</td>	<td>      ncat_graphite</td></tr>
<tr><td>24 </td>	<td>     ncat_lead</td></tr>
<tr><td>25 </td>	<td>     ncat_breast_mammary</td></tr>
<tr><td>26</td>	<td>      ncat_skin</td></tr>
<tr><td>27 </td>	<td>     ncat_iodine</td></tr>
<tr><td>28 </td>	<td>     ncat_eye_lens</td></tr>
<tr><td>29</td>	<td>      ncat_ovary</td></tr>
<tr><td>30 </td>	<td>     ncat_red_marrow</td></tr>
<tr><td>31 </td>	<td>     ncat_yellow_marrow</td></tr>
<tr><td>32</td>	<td>      ncat_testis</td></tr>
<tr><td>33 </td>	<td>     ncat_thyroid</td></tr>
<tr><td>34 </td>	<td>     ncat_bladder</td></tr>
</table>



## Hybrid

We have implemented a "list" configuration for simulating a Hybrid projector.


An example of a hybrid projector simulation script file <code>Sim_Sample_Hybrid.py</code> that incorporates voxelized and analytic projectors can be found at:

(https://github.com/xcist/main/blob/master/gecatsim/examples/Sim_Sample_Hybrid.py)


An example of the corresponding configuration file <code>Phantom_Sample_Hybrid.cfg</code> can be found at:

(https://github.com/xcist/main/blob/master/gecatsim/examples/cfg/Phantom_Sample_Hybrid.cfg)




## Dynamic Phantoms                                  


CatSim now provides a very basic means of producing dynamic simulations. This is done by specifying a series of phantom files, each of which provides a snapshot of the phantom at a particular time. The filenames of these phantoms must all be identical except for the specification of the phase number. For example, if simulation of a phantom with 200 unique phases is desired, 200 different files would be needed. These could, for example, be named <code>my_dynamic_1.ppm, my_dynamic_2.ppm, my_dynamic_3.ppm, …, my_dynamic_200.ppm</code>. In the <code>.cfg</code> file, the phantom filename would be specified as <code>my_dynamic_&.ppm</code> in this case. Other changes to the config file might be as follows:<br>

```
cfg.dynamic_phantom = 1;
Nphases = 200;
bpm = 60;
cfg.phase_length = (60/bpm)*(ones(1,Nphases)/Nphases);
start_time=0;
% optional dynamic phantom parameters
% (do not specify one but not the other)
cfg.phase_start_time = start_time;
cfg.current_phase = 1;
```


Note that there are two required variables. The first is the <code>cfg.dynamic_phantom</code> flag, which must be set to 1. The other is <code>cfg.phase_length</code>, which is a vector that specifies the amount of time that the phantom is in each state. There are also two optional parameters (<code>cfg.phase_start_time</code> and <code>cfg.current_phase</code>) that allow one to specify a phase other than the first phase as the initial phase.<br>

There is a second means for specifying a dynamic phantom that requires only one filename.  To use this second dynamic phantom mode, you must set the following:<br>

```
cfg.dynamic_phantom = 2;
```

This second dynamic mode is only compatible with the <code>.ppm</code> format.  Each time the phantom is reloaded (i.e., you are in a new phase), the <code>.ppm</code> file is re-executed.  The mechanism for making the phantom different is that the <code>cfg</code> parameter time is available when the <code>.ppm</code> file is executed.  Thus, to make a sphere that moves in z sinusoidally at a rate of one period per second and an amplitude of 10 mm, you could do this:<br>

```
obj.center = [0 0 10*sin(cfg.time*2*pi)];
obj.type = ‘Ellipsoid’;
obj.half_axes = [50 50 50];
eval(update);
```

This assumes you are using the <code>.ppm</code> header specified in <code>example.ppm</code>
<br>

## How to add large phantom files to LFS

If you have phantom files that are large, you will need to add it to the GitHub LFS (Large File System).
First, install LFS on your computer by following these instructions:
https://docs.github.com/en/repositories/working-with-files/managing-large-files/installing-git-large-file-storage?platform=windows
After you've verified that LFS is installed correctly, run the following commands:
```
git lfs track "*.nrb"
```
This is to tell git which files will be stored in the LFS. In the above example, all files with the ".nrb" extension will be stored in the LFS. If your phantom files have a different extension, use that instead of ".nrb".

Next, run this command to add a phantom file. (This is similar to adding a regular file to git.)
```
git add <my_phantom_file_name.nrb>
```
You can also add multiple files at the same time as in the case of regular files:
```
git add *.nrb
```

However, because phantom files are typically quite large (50-70+ MB), it is recommended that you add one phantom file at first to make sure that it is correctly uploaded to the GitHub LFS without any issues. Once that file has been successfully uploaded, you can upload the rest of them together.

Commit your files and push, just as with regular files:
```
git commit -a
git push
```

Verify that the files you uploaded are in the LFS. There are two ways to do this:
* Go to the URL of the repository and folder via your regular web browser. Look for the file size and also a line indicating 'Stored with Git LFS.'
* From the command line, you can run this command to show all your files that in the LFS:
```
git lfs ls-files
```


<br>

[Back to Main menu](https://github.com/xcist/documentation/wiki)


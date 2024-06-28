# 1. Acknowledgements
CatSim was developed by Samit Basu, Jed Pack and Bruno DeMan at the CT and X-ray Laboratory in GE Global Research (Niskayuna, NY). Many other people at GE Global Research, GE Healthcare and collaborating academic institutions contributed by means of code, feedback, and validation experiments. A generic version of CatSim (excluding project-specific data files) is shared with academic collaborators under a license agreement.
CatSim includes material files developed by Members of the Geant4 Collaboration (http://cern.ch/geant4).
CatSim includes spectra produced using XSPECT (http://www.engin.umich.edu/class/ners580/ners-bioe_580/index580.html).

# 2. Document Use and Maintenance
This document contains many hyperlinks. To navigate the document conveniently, the reader can use these hyperlinks, the subheadings in the GitHub Wiki Pages menu under "Manual", "Page Up" and "Page Down" keys, and mouse scrolling.<br>


Any user may revise this document. If you find an error or omission, please fix it! If you do so, please summarize your revisions in section 41: Document revision log, increment the last field of this document’s revision number (in the document filename), and commit it to the SVN code repository under “Documents”.<br>

If you find an error in the document but you don’t want to revise it yourself, please contact [Paul FitzGerald](mailto:fitzgerald@ge.com) and he will make the revision.

# 3.	Introduction: what is CatSim?
CatSim stands for “Computer Assisted Tomography SIMulator” and is a simulation tool for Computed Tomography. The CatSim imperatives are:
Accuracy: CatSim incorporates many physics effects: polychromaticity, bowtie, non-linear partial volume, detector cross-talk, electronic noise, quantum noise, scatter, detector efficiency, ... CatSim has been validated relative to VCT measurements to some extent [[1]](#38-references)
. We are continuously trying to improve the physical models and data files.
Efficiency: One of the primary requirements for CatSim is to be computationally efficient. While modeling numerous complex phenomena, researchers need a practical tool to simulate large datasets with a high degree of oversampling in a reasonable time frame. Efficiency is achieved by performing the inner loops in optimized C code, by using bounding boxes, by running multiple threads, etc.
Customizability: Everybody has different research goals, simulating different geometries, different phantoms, interested in different aspects of the physics, and therefore CatSim needs to have a high degree of flexibility. This is achieved by using a modular approach using callback functions. CatSim has a number of standard routines for every stage in the simulation. A beginning user can use these standard routines. More advanced users can use callback functions to define their own routines to define the acquisition geometry, protocol, phantom, detection process, etc.
Simplicity: We make every effort to keep the CatSim code as simple and elegant as possible, provided no severe penalty is paid in terms of the other three imperatives. This makes the code easier to maintain and upgrade, especially for future CatSim developers.

# 4.	CatSim Development Process
## 4.1 CatSim Users and Roles
All CatSim users have been invited to visit a Wiki that’s based on a GE “Library”.
http://libraries.ge.com/LibrariesWiki/16946499101/Home<br>
In the Catsim Library there’s a spreadsheet that lists all users.
http://libraries.ge.com/download?fileid=164776924101&entity_id=16949873101&sid=101<br>
Users are grouped by organization/location. Each user’s name is a hyperlink to that person’s e-mail address. Each site has a designated leader; the leader’s name is in bold.
Also in this spreadsheet is a list of all CatSim “Components”. The idea is that each “component” should have an “owner” who is familiar with that code, and through whom code changes should be coordinated.
In the spreadsheet, owners are indicated by a green cell at the intersection between the owner and the component. People who are contributors to that component are indicated with a yellow cell.

<u>What is a “component”?

<a style="text-decoration:none">This term refers to either a set of files (e.g. spectrum, bowtie), a major function (e.g. projector), a system model (e.g. VCT), or a major utility (e.g. CatDose), etc.

<u>Why should you agree to be a contributor?

CatSim is being developed collaboratively, by users across the globe. For everyone to benefit, everyone has to make a contribution. We will collectively reap what we sow.
We hope that everyone will agree to be a contributor to at least one component. This would most likely be in the area where your projects require you to focus, or an area that’s of particular interest to you.

<u>What does it mean to be a contributor?<u>

In the component(s) of CatSim that you agree to contribute, you might revise code, write documentation, verify code, and/or validate results.
You should work closely with the component “owner”, in order to maximize efficiency and minimize redundancy.
As an expert with that component, you may be asked to assist others who have questions.
If you revise code or perform any sort of testing/validation in any component (even if you’re not officially signed up as a contributor to that component), you should coordinate with the owner of that component.
Why should you agree to be an owner?
In order to coordinate effort in each component of CatSim, We feel there needs to be a primary owner of each component.
As an owner, you can make a significant contribution by ensuring the overall integrity of that component.

<u>What does it mean to be an owner?

Owners will probably make contributions, but will also need to coordinate with others, to help streamline everyone’s effort.<br>
Owners will be the primary go-to people when there are questions or issues with that component.<br>
Owners will also “own” (i.e. coordinate) any documentation, verification, and validation effort related to that component.<br>
**Important**: Everyone’s work on CatSim is funded by the projects that they are using CatSim for – there is very little funding for general CatSim effort. All of our projects are under financial and time pressure. We all need to “push back” to be sure to reserve some project effort to “finish the job” – submit our CatSim work back into CatSim, so that others may benefit. CatSim is championed by leadership, and they are expecting us to continue to improve it. Please make contributions (code, documentation, verification, and validation) part of your project plan & deliverables.

## 4.2	CatSim programming “style guide”
CatSim was originally developed in a somewhat ad hoc manner, without any formal attempt at consistency in programming style. Clearly, there are many different and entirely valid styles. However, to make it easier to understand and revise the code, an initiative was taken with version 5.1 to improve consistency in programming style. Please attempt to conform to the following.<br>

**A.   Comments**<br>
Rather than a cryptic reminder to yourself, take a minute to write enough information that someone other than you will understand your point.<br>

**B. Dead code**<br>
If you’re editing code, don’t copy it and comment it out, then revise. We have a revision-control system and we can always recover older versions. Commented-out code can be confusing and distracting, especially as it accumulates over time.<br>

**C. Code replication**<br>
It’s a wide standard in programming to avoid replicating the same or similar functionality in multiple places (copy-paste programming). Much replicated m-code was reduced in CatSim 5.2. Please attempt to:<br><br>
     <u>Avoid replicating code<br>

   If you need functionality that already exists as part of another function,
  1.	Create a new function (use the naming conventions below).
  2.	Move the code you need into your new function.
  3.	Call the new function from the original place that you moved the code from.
  4.	Test the original application for identical functionality with your new function.
  5.	Implement your new code with a call to your new function.<br>

   If you need functionality that is very similar to what already exists in another function,
  1.	Do the above.
  2.	Add your variation to the new function, perhaps with an argument or with a “cfg” variable.
  3.	Test the original application for identical functionality with your new function (with variation disabled).
  4.	Implement your new code with a call your new function, with your variation enabled.

**D.	Whitespace in code**<br>
Young people: old eyes have a hard time enough time already. Please give us a break. 
Leave space before and after:

```
= signs
+ and – operators
comparison operators (e.g. ~=)
“dot” matrix operators (e.g. ./)
: characters (array range delimiters)
```

Leave space after commas in argument lists (as if writing a sentence).<br>
_Some people like <u>not</u> to leave spaces around * and / operators, because this serves as a reminder of order of precedence – this is ok. Similarly, sometimes it’s clearer to not leave spaces around a delimiter. The idea is to make it easy to read, and easy to see the sequence of operations_.<br>

Example:<br>
```alphas=(double(1:n_modules)-double(n_modules+1)/2.0)*dalpha+offset;```<br>

is hard on old eyes. This is better:<br>

```alphas = (double(1:n_modules) - double(n_modules+1)/2.0)*dalpha + offset;```<br>

**E.	Variable names**<br>
In general, it’s better to use verbose names – this can improve readability and document functionality. A common practice is to use simple but unique names when developing (e.g. a1 or xx), then use search-and-replace to document your code with verbose names. Using a too-simple name like i makes it harder to replace with a more meaningful name.<br>

There are a number of commonly-used structures, structure fields, and values for fields in these structures. The names of these structures, and fields of these, are typically all lower case, with underscores between words. However, there is some inconsistency, as sometimes field names use upper case characters; these were all left unchanged. These include:<br>
```
cfg     contains many configuration parameters for the simulation
src     contains source information
spec    contains spectrum information
det     contains detector information
```
Examples of structure field names (existing names kept)

```
cfg.callback_flux
src.corners
det.modcoords
spec.Evec
```

To set other variables apart from these, we’ve named many variables using the convention that all words begin with upper case, and underscores are used only occasionally. Examples of other variable names:<br>
```
ViewNumber
SourceRotation
NumberOfMaterials
```


**F.	Function names**<br>
There are a few different types of functions found in CatSim code:
-	Built-in Matlab functions
-	Catsim’s Matlab functions
-	Catsim’s Matlab functions that are “wrappers” for calls to C functions
-	C functions (compiled and part of CatSim’s run-time library)<br>

In pre-5.2 versions, as one reviewed the code, it wasn’t obvious which type of function was being called, or what aspect of the model was being affected by the function call. Therefore, we have initiated the following standards. Many m-files have been re-named to conform to this. <br>

-	<u>**Built-in Matlab functions**</u><br>
Named by Matlab, typically using all lower case.<br>
-	<u>**Catsim’s Matlab functions**</u><br>
Begin words with upper case character<br>
Names begin with component of model that is affected.<br>
Then, type of projector is identified.<br>
Then, action is identified.<br>
Example: Phantom_Analytic_BoundObjects.m<br>
-	<u>**Catsim’s Matlab functions that are “wrappers” for calls to C functions**</u><br>
Names begin with C_.<br>
Then, conform to rules for other CatSim Matlab functions.<br>
Example: C_Phantom_Analytic_SetBoundary.m<br>
-	<u>**C functions**</u><br>
These are not always consistently or clearly named, but have not been changed.<br>
All C functions should be called from a clearly named “wrapper” function.<br>

# 5. Installation and Configuration
CatSim is supported under Linux and Windows, for both 32-bit and 64-bit machines.<br>
CatSim must be run under Matlab.<br>
Freemat-based CatSim (Releases 4.x and earlier) is not supported.<br>

Note: For 32- and 64-bit Linux installations, and 32-bit Windows installations,
single- and multi-thread processing is supported. For 64-bit Windows, only single-
thread processing is supported. This will only affect processing speed, not
functionality or accuracy. This is due to an issue with “pthreadGC2_x64.dll” –
Matlab has been found to crash when this is used. However, “pthreadGC2.dll” (the
32-bit version) seems to work fine. Currently, this issue is avoided by limiting
64-bit Windows execution to single-thread processing. Resolving this issue would
take some effort, since the “pthread” dll comes from open-source software. At this
time, there is no plan to resolve this, since very few CatSim users are running on
64-bit Windows machines.

**Installation instructions:**

1. include:
 ```
     base/mfiles
     base/phantoms
     base/samples
     base/mfiles/unittest
     base/mfiles/test_util
     base_prop/mfiles
     HD/mfiles
     LS16/mfiles
     NCAT/phantoms
     VCT/mfiles
     VCT/spectrum
```

   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Save your new path, and close pathtool.
 
2. Set permissions on the Windows run-time library to execute. If CatSim is
   installed on a Linux drive, type from a Linux prompt:
```
     chmod -c 755 <InstalledPath>/mcatsim/base/bin/libcatsim.dll
``` 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Note that this is only required if you’re running Matlab from Windows but your<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CatSim code is installed on a Linux drive.
 
3. Go to the base/samples directory and review:
 ```
     readme.txt
     test_all.m
 ```

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;For more examples, see the following: 

```
base/samples/test_orientation
base/samples/test_uniformity
base/samples/test_NCAT
```

4. The Linux run-time Libraries included with the distribution were compiled on
   the HPC at GRC. They will probably work for most systems/users. However, it may
   be necessary to re-compile for your specific Linux system. If so, do this:
 ```
     cp make_dist/Make* base_prop/src
     cd base_prop/src
     make clean
     make
```

# 6.	Software architecture
CatSim is written in Matlab (m-files) and C (c-files)<br>

The intersection lengths <i>l<sub>iso</i> are computed in the projector. This is CatSim’s engine and it is written in C for efficiency. In the case of analytic objects, all object intersections for a given line are sorted and the incremental path lengths are computed. For voxelized objects, path lengths are computed using the Distance Driven Projector. The Monte Carlo scatter and dose simulations also support voxelized objects. <br>

The CT architecture, physics and acquisition are written in Matlab. The design is highly modular, so that – for example – different detector models can be readily applied to the spectrum present at the surface of the detector. In particular, CatSim uses the notion of "callbacks", which are user-provided scripts that can be inserted into the processing chain. These callbacks allow CatSim to simulate any acquisition geometry of interest, as well as to model any focal spots, detector geometries, etc.
The two levels (Matlab and C-code) are talking to each other through a clearly defined interface, which makes it straightforward to plug in new phantom types and the corresponding projector. 


<p align="center" width="100%">
    <img width="50%" src="https://github.com/xcist/documentation/blob/master/images/CatSim_Manual_Figure_1.png"><br>
<b>Figure 1: Software architecture</b>
</p>


# 7.	Units and conventions
## 7.1	Units<br>

Unless specified otherwise, the standard units in CatSim are<br>
•	mm for length<br>
•	s for time<br>
•	degrees for angles<br>

## 7.2	Coordinate system<br>
Figure 2 shows CatSim’s coordinate system, as viewed from the back of the gantry. Note that we use a left-handed system!

<p align="center" width="100%">
<img width="50%" src="https://github.com/xcist/documentation/blob/master/images/CatSim_Manual_Figure_2.png"><br>
<b>Figure 2: Schematic of CatSim coordinate system and conventions</b><br>
</p>




The Z axis is defined as the axis of rotation of the source-detector assembly, or the axis of rotation of the subject. The "central ray" is defined as the ray originating at the source (the center of the x-ray focal spot) and perpendicular to the Z axis. The origin of the coordinate system is defined as the intersection of the Z axis and the central ray. This is often referred to as "isocenter". The distance from the x-ray source to the origin is defined as the Source to-Isocenter Distance, (SID). The intersection of the central ray and the detector surface is defined as the "pierce point", and the distance from the origin to the pierce point is defined as the Detector-to-Isocenter Distance (DID). The distance from the source to the pierce point is defined as the Source-to-Detector Distance (SDD). SDD = SID + DID.<br>

The patient table, when withdrawn from the scanner, lies along the positive Z axis.<br>

The view angle is the angle from the positive Y axis to the central ray. Therefore, for a view angle of 90°, the source is at <br>(X = -SID, Y = 0).

## 7.3	Data storage within Matlab variables
We feel that the convention described below makes things conceptually easier when programming within Matlab, because the direction of the indices is the same as the direction of the coordinates. However, this does cause some issues, as discussed in section 7.4: Data storage in files.<br>

### 7.3.1	Projection images
From Figure 2, we can see that detector rows are numbered in the same direction as the Z coordinates, and, when the source is at 0°, the detector columns are numbered in the same direction as the X axis. When projection data are produced in CatSim, these data are stored in internal Matlab matrices as shown in Figure 3.

<p align="center" width="100%">
<img width="50%" src="https://github.com/xcist/documentation/blob/master/images/CatSim_Manual_Figure_3.png"><br>
<b>Figure 3: CatSim's "internal" projection image data storage</b><br>
</p>


From inside Matlab, we reference the pixels within a projection image matrix by applying the pixel’s indices in the order (DetectorColumn, DetectorRow). Be careful to distinguish between this and the Matlab concept of referencing by (row, column). A Matlab “row” corresponds to a CatSim DetectorColumn index, and a Matlab “column” corresponds to a CatSim DetectorRow index. Therefore, a “row” of pixels in Figure 3 is <u>**not**</u> a Matlab “row”!!! This is confusing but correct, and necessary. The reason for this is that we want our data to be stored (in computer memory) in “DetectorRow major” order, i.e. we want data to be stored in memory such that the fastest-changing dimension of our array to be the DetectorColumn dimension.<br>

Within the Matlab level of CatSim, one should <i>**primarily**</i> think in terms of Figure 3, and reference matrices using the convention:<br>
```
PixelValue = DetectorProjection(DetectorColumn, DetectorRow);
```

However, for some functions, it’s more efficient to operate on the transform, so <u>be aware of situations where the detector projection is transformed!</u>

### 7.3.2	Image volumes
When a phantom is defined, the orientation of the phantom within the system is determined by the coordinate system shown in Figure 2. If the phantom is voxelized, then the ordering of the elements in the voxelized matrix is also determined by this system: increasing matrix indices correspond to increasing voxel coordinates, as shown in Figure 4. The same convention also applies to images produced using CatSimRecon. The actual coordinate of each voxel is determined by the voxel’s indices, combined with variables that define the origin and voxel size in each dimension.

<p align="center" width="100%">
<img width="50%" src="https://github.com/xcist/documentation/blob/master/images/CatSim_Manual_Figure_4.png"><br>
<b>Figure 4: CatSim's "internal" image volume data storage</b><br>
</p>


From inside Matlab, we reference the voxels within an image volume matrix by applying the voxel’s indices in the order (X, Y, Z). Be careful to distinguish between this and the Matlab concept of referencing by (row, column). A Matlab “row” corresponds to a CatSim X index, and a Matlab “column” corresponds to a CatSim Y index. Therefore, a “row” of voxels in Figure 4 is <b><u>not</u></b> a Matlab “row”!!! This is confusing but correct, and necessary. The reason for this is that we want our data to be in “Z major, X minor” order, i.e. we want data to be stored in memory such that the fastest-changing dimension of our array to be the X dimension, and the slowest-changing to be the Z dimension. Mathematically stated, we want the data to be stored (in computer memory) in the sequence:



![](https://github.com/xcist/documentation/blob/master/images/CatSim%20Manual%20Section%207.3.2%20Slice%20Description.PNG)

In this way, we can reference a single image “slice” (an XY plane at constant Z) using the Matlab syntax:
```
ImageXYPlane = ImageVolume(:,:,k);
```

We can pass this image to another Matlab function or to a C function by reference, and the entire image slice will be stored in contiguous memory.
For some CatSim functions, in particular C functions that use the Distance-Driven concept for forward or back-projection, it’s more efficient to operate on each XZ plane, rather than XY planes. In that case, the matrix must be reordered to be in Y-major, Z-minor order. This reordering is performed in the Matlab functions that act as “wrappers” to the C functions. Therefore, this housekeeping is generally transparent at the Matlab level; mention is made here primarily for informational purposes. Within the Matlab level of CatSim, one should think in terms of Figure 4, and reference matrices using the convention:
```
VoxelValue = ImageVolme(X, Y, Z)
```

## 7.4	Data storage in files
A long-standing convention in image display is to write from the top left corner of the display – the display columns are therefore written from left to right (like Figure 3), but the display rows are written from top to bottom (unlike Figure 3). Television works this way, and therefore a great number of image display software standards assume this format by default (such as the DICOM standard, and commonly-used utilities like ImageJ). Therefore, if we write data to files in the CatSim’s “internal” format as defined above, the lowest index (and therefore lowest coordinate) gets written first. When such a files is displayed, the lowest index (coordinate) gets written first, at the top of the display. Therefore, the image appears to be flipped top-to-bottom.<br>

Fortunately, the common display conventions are the same as CatSim’s conventions when it comes to which dimension is fastest-changing and which is slowest. In television “raster scanning” sweeps across all columns along a row (sweep X’s left to right, at constant Y) and then increments the row to create a 2D image. Subsequent images (in time) can be thought of as subsequent “slices”, or increasing Z. Therefore, our convention of “DetectorRow major” works out fine to display detector projections, and our convention of “Z major, X minor” works out fine to display image volumes.<br>

### 7.4.1	Projection images
When CatSim writes projection images to file, they’re written in CatSim’s “internal” format. When displayed, these images appear as shown in Figure 5. <br>
We made this choice to be compatible with the format written by actual scanners, and because people who are familiar with working with projection images expect this format.

<p align="center" width="100%">
<img width="50%" src="https://github.com/xcist/documentation/blob/master/images/CatSim_Manual_Figure_5.png"><br>
<b>Figure 5: CatSim's "external" projection image data storage, as displayed</b><br>
</p>


### 7.4.2	Image volumes<br>
CatSim writes image volumes when CatVoxel writes a voxelized phantom, when CatSimRecon writes a reconstructed volume, or when CatDose, CatMC, or CatScatter produce their output volumes. CatSim reads image volumes when CatSim, CatDose, CatMC, or CatScatter reads a voxelized phantom.<br>

When CatSim writes image volumes to file, they’re written by first flipping the Y index of CatSim’s “internal” format. When displayed, these images appear as shown in Figure 6. When CatSim reads image volumes from file, the Y index is “flipped” to put it into CatSim’s “internal” format.<br>

We made this choice to be compatible with the format used by image viewers, and so that phantoms and images appear as most users would expect, with positive Y “up”.

<p align="center" width="100%">
<img width="50%" src="https://github.com/xcist/documentation/blob/master/images/CatSim_Manual_Figure_6.png"><br>
<b>Figure 6: CatSim's "external" image volume data storage</b><br>
</p>


## 7.5	Examples
There is a set of phantoms, and corresponding configuration files, which can be used to further understand these concepts. See
```
/base/samples/test_orientation/readme.txt
```
# 8.	File types and directories
In the Open GE repository and in the primary directory of your local CatSim installation, the following subdirectories exist:

```
base/	    * non-GE-proprietary common files (independent of system model)
LS16/	    * Files that were first created to model the LightSpeed 16 specifically
VCT/	    * Files that were first created to model the LightSpeed VCT specifically
obsolete    * not recommended for use – provided for compatibility
base_prop/    GE-proprietary common files (independent of system model)
HD/	      Files that were first created to model the Discovery CT750 HD specifically
Future/	      Files that were first created to model a future revision of GEHC CT
IGCT/	      Files that were created to model inverse geometry CT source and system technology
PCED/	      Files that were created to model photon-counting energy-discriminating detector technology
NCAT/	    * Files associated with Paul Segars’ proprietary NCAT software
make_dist/    Files used to package up CatSim for distribution
```
Note that since some content within CatSim is GE-proprietary or restricted, permission to access each directory is granted on an individual basis. Everyone should have access to the directories designated by (*) above. If you don’t have access to these directories or if you think you need access to a restricted directory, please contact: [catsim_admins@ge.com](mailto:catsim_admins@ge.com). <br>

CatSim uses a number of different input and output files, which by default (but not necessarily) are located in the different sub-directories, beneath the above-listed directories.
```
bin/	      compiled C-code
bowtie/	      bowtie files
docs/	      documentation
materials/    material definitions
phantoms/     software phantom definitions
spectrum/     spectrum data files
mfiles/	      core CatSim mfiles – do not modify !
samples/      sample configuration scripts
src/	      C source code
```
The syntax of the different file types is discussed in subsequent sections.

# 9.	Getting started
The following sections describe different levels of using CatSim, ranging from the most elementary usage (level 1) to reprogramming of the CatSim core routines (level 5).
## 9.1	Level 1: running a CatSim simulation
Matlab is started by clicking on the Matlab icon (Windows) or by typing Matlab (Linux). If the installation is performed correctly and completely, CatSim is run from within Matlab using

<code>catsim *ConfigFilename*;</code>

or

<code>catsim('*ConfigFilename*');</code>

where _ConfigFilename_ is the name of the configuration file: either including the full path, or relative to the current working directory. In general, the configuration file contains a list of “tags”, or keywords, that are set to either a string or a numeric value. The contents of the configuration file are discussed in detail in the next sections. The result of the simulation is written to a file specified in the configuration file, using a write routine specified in the configuration file (see section 10: Simulation modes & output).<br>

CatSim can pre-compute a Monte Carlo scatter sinogram using

<code>catscatter *ConfigFilename*;</code>

This has to be done before the actual CatSim simulation. The result can be added to a CatSim simulation by using the callback routine <code>CatScatterCallback </code>. See section 29: Scatter.<br>

Similarly, CatSim can generate an absorbed dose map using

<code>catdose *ConfigFilename*;</code>

See section 31: CatDose.<br>

For all of the above commands, note the terminating semicolon (;). This is used because these applications return the configuration (cfg) structure, which can be quite large. Matlab prints this to the console unless the semicolon is used. If you want to see the contents of cfg when the application exits, remove the trailing semicolon on the command line.<br>

For all of the above commands, the adjust flag is optionally used to pass a string with commands to adjust the configuration specified by the configfile. For example
```
adjust='cfg.phantom_filename=W20.pp; cfg.phantom_scale=10;'
catsim('test.cfg', '', adjust);
```
This makes it possible to run a simulation as specified in a cfg-file, but with a few adjusted parameters. This makes it possible to produce variations of simulations that are invoked by a script. This is convenient for some experiments, however in general this approach has the disadvantage that the actual configuration for each variation is undocumented. For most situations, defining a new cfg-file for every single CatSim experiment will ensure that each simulation experiment is uniquely defined by its configuration file.<br>


## 9.2	Level 2: configuring a CatSim simulation

See the <code>cfg</code> variable summary in section [36.1](#361-console-output).<br>


Each simulation experiment is defined by a configuration file. This configuration file contains a number of user parameters (e.g. number of detector channels), data filenames (e.g. name of the file describing the phantom to be simulated), and names of callback functions (e.g. the name of a gantry geometry generation routine, or the scatter generation routine). The user can customize their configuration file using a text editor. Look in the samples/ directory for some sample configuration files. When running CatSim, any missing fields will either result in an ERROR, or a default value will be assigned accompanied by a WARNING. The next sections give a detailed description of all the fields in the configuration structure.
When a configuration file is edited and run, you can verify intended operation by changing cfg.verbose* parameters. These are listed in section 36.1: Console output. You can enable them individually, or you can enable them all by setting 
```
cfg.verbose_default = 1
```
and then disable the ones you don’t want enabled.<br>

## 9.3	Level 3: modifying or creating a new CatSim data file
CatSim contains a number of data files, including the spectrum files, the material files, the bowtie files, and the phantom files. CatSim users can add their own data file and use them by specifying them in the cfg file. The detailed syntax of these data files is presented in the corresponding sections. CatSim has a utility to view, modify, or create a new phantom file. This utility is called PhantaSee and runs only in Matlab (preferably under windows). In many cases, users may find it easier to create or modify phantom files in a text editor. PhantaSee is documented in more detail in section 20: PhantaSee.<br>

If you modify or create CatSim data file(s), **_please_** contribute your work back into CatSim, so that others may benefit. See section 3: Level 4: modifying or creating a new CatSim user routine.<br>

This section is reserved for more advanced users. <br>

The user can write his own m-files to be used by CatSim, and store them in a separate directory (e.g. user_mfiles). The user can add his own mfiles, for instance to generate a custom detector geometry, a custom detection process, a custom focal spot shape, a custom DAS model, a custom acquisition protocol, etc ... By specifying the corresponding callback functions in the configuration file, CatSim will use these user-defined functions instead of the standard CatSim routines.<br>

For example, CatSim currently only has a uniform or a Performix focal spot. If the user wants to add his own focal spot routine, he has to write an m-file, e.g. MyFocalSpot.m, make sure it is in the user-mfiles directory, and – in the cfg file – define
```
callback_source ='MyFocalSpot'
```
If a certain capability is missing in CatSim, users can also submit a request for enhancement via the primary contacts or via catsim.openge.ge.com.
If you modify or create routine(s), **_please_** contribute your work back into CatSim, so that others may benefit. See section 4: CatSim Development Process.

## 9.4	Level 4: modifying or creating a new CatSim core routine
This is reserved for CatSim developers. Please visit catsim.openge.ge.com to report bugs or request any additional features. And please become a developer! See section 4: CatSim Development Process.

# 10.	Simulation modes & output
See the <code>cfg</code> variable summary in section [36.2](#362simulation-mode-and-name).<br>

A typical CatSim simulation model is given by:

![](https://github.com/xcist/documentation/blob/master/images/CatSim%20Manual%20Section%2010%20Equation.PNG)

where:<br>
* <i>y<sub>i</i> is the detector signal at sinogram index <i>i</i>,<br>
* <i>k</i> is the energy index, <i>s</i> is the beam sub-sampling index,<br>
* <i>A<sub>ik</i> is the number of photons arriving at the detector without attenuator for energy bin <i>k</i>, <br>
* <i>I<sub>iso</i> is the intersection length between the line with index is and the object with index <i>o</i>,<br>
* <i>&#956;<sub>ok</i> is the linear attenuation coefficient of object <i>o</i> at energy <i>k</i>, <br>
* <i>y<sub>ik</sub><sup>scatter</sup></i> is the scatter signal, for example computed by the Monte Carlo simulation, <br>
* <i>DQE</i> is the detector quantum efficiency (fraction of photons absorbed),<br>
* <i>f<sub>CONV</i> is a factor to convert from keV to the number of electrons, and <br>
* <i>&#963;<sub>electronic</i> is the standard deviation of the electronic noise.<br>

Performing all of these requires many different models, applied at different steps in the simulation process. Here we summarize the most commonly-used simulation modes and the output files they produce. <br>

CatSim was originally developed to produce sinograms to be used in the process of developing new reconstruction algorithms. Therefore, the focus is on simulation, rather than reconstruction. However, CatSim is also used by non-reconstruction experts, for producing reconstructed images following simulation. Therefore, some basic “prep” and reconstruction functionality is included with CatSim.<br>

In general, these can be invoked after running catsim, and the same configuration file can be used for prep and reconstruction as was used for the simulation itself, provided that the fields required by catprep and catsimrecon are specified in the configuration file.<br>

All results of CatSim and related commands are written to files for which the base name is specified in the cfg structure:

<code>cfg.results_basename = *'Basename'*;</code>

<i>Basename</i> can (optionally) include a full path. If a <i>Basename</i> is provided without a full path, then the <i>Basename</i> will be interpreted relative to the current Matlab working directory.<br>

CatSim will automatically add an extension to complete the file name:
```
.scan	regular scan, without prep
.offset	offset scan
.air	air scan
.prep	prepped scan
.recon	reconstructed image or volume
```

A number of fields are used to define what type of simulation catsim should perform. 
```
cfg.this_is_an_airscan = 0;
cfg.this_is_an_offsetscan = 0;
```
These fields define whether the current simulation experiment is an air scan or offset scan (yes=1; no=0). An air scan is a scan without phantom, so any phantom will be ignored. An offset scan is a scan without X-rays and without phantom, so any mA settings and phantoms will be ignored. The number of views to be used for an air or offset scan is defined in the scan protocol (see section 13: Scan protocol). Air and offset scans are written to files with extension .air and .offset.
```
cfg.compute_airscan = 1;
cfg.compute_offsetscan = 1;
```
These fields define whether CatSim should also compute the air and offset scans, along with the regular scan. This is required if the convert_to_prep flag is set and no air scan or offset scan has been computed yet.
```
cfg.convert_to_prep = 1;
```
This field defines whether the prep steps should be performed. (See section 26: Prep)<br>

For most simulations it is desired to write the entire sinogram to a single file. For very large simulations it may be desired to write the data in separate files per view. This is decided by changing a flag in the cfg structure:
```
cfg.split_files_per_view = 0
```
The default value is 0, in which case all results are appended to the same file. 

# 11.	Projector<br>
See the <code>cfg</code> variable summary in section [36.3](#363-projector).<br>
As explained in section 6: Software architecture, CatSim is in principle able to use different phantom types, provided a C library is provided to perform the corresponding projection operations. The projector is specified by the field<br>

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
The type of phantom that is used determines the projector callback required, which in turn determines the callback that will be used for each of the others. This relationship is summarized in Table 1: Phantom types and associated callback functions. Also see section 36: Summary of cfg structure parameters for details of these dependencies.<br>

Some projectors also use the following fields:<br>

The maximum number of threads is specified using<br>
<code>cfg.n_threads=1;</code>

The detector bounding box computation is specified using<br>
<code>cfg.detector_bounding_box_strategy=2;</code>

where 1 means that only v limits are computed for the detector bounding box, and 2 means that both u and v limits are used.

**Table 1: Phantom types and associated callback functions** 
![](https://github.com/xcist/documentation/blob/master/images/CatSim_Manual_Figure_Table_1.png)

## 11.1	The voxelized projector
### 11.1.1	Voxelized projector usage
Obviously, the first thing the voxelized projector needs is a voxelized phantom. Please read section 19: CatVoxel.<br>

The features in an analytic phantom are continuous (not approximated as discrete linear elements), therefore these produce “ideal” simulation results – there is no relationship between the intrinsic phantom characteristics and the pixel size of the detector, or the voxel size in the reconstruction matrix. In contrast, a voxelized phantom inherently contains linear segments that might represent continuous curves. Therefore, one needs to be cautious about the precision of the voxelized phantom uses, depending on the application.<br>

In general, we recommend that the voxelized phantom contain voxels where<br>

•	The phantom voxel size in X and Z is smaller than the detector size in X and Z, divided by the geometric magnification.<br>
•	The phantom voxel size in X, Y, and Z is smaller than the reconstruction matrix size in the same directions.<br>

In some cases, a voxelized phantom with somewhat large voxels (e.g. > 1 mm) may be perfectly adequate for the application. But typically, the voxelized phantom should have sub-millimeter voxels.<br>

The effect of the choice of phantom voxel size relative to reconstruction voxel size is illustrated in section 11.1.2.<br>

Because voxelized phantoms are image volumes for each material, the total memory required for a phantom of many materials could be large, especially if the phantom represents a large object (in XY and Z), is made with high resolution (many small voxels), and includes many materials.<br>

Required memory can be calculated by<br>

<code>M = NumVoxelsX * NumVoxelsY * NumVoxelsZ * NumMaterials * 4 bytes per voxel</code>

As extreme examples, a (200 mm)<sup>3</sup> phantom with 2 materials, represented as a (100 pixel)<sup>3</sup> volume (i.e. 2 mm voxels), will require only 8 MB of memory.<br>

However, a (500 mm)<sup>3</sup> phantom with 20 materials, represented as a (1k pixel)<sup>3</sup> volume (i.e. 0.5 mm voxels), will require 80 GB of memory.<br>

If the required memory size can fit in available RAM, then the entire phantom can be loaded at once, and the simulation will be most efficient. Alternatively, one material can be loaded into RAM at a time. However, this needs to be repeated for each view, therefore efficiency and simulation performance suffer dramatically. The behavior of the voxelized projector in this regard is specified by<br>

<code>cfg.enough_memory_for_voxelized_phantom = <i>Flag</i>;</code>

If the flag is set to 1, CatSim will attempt to load the entire phantom, and a fatal error will occur if there is insufficient memory. In that case, the flag must be set to 0 in order to perform the simulation.

### 11.1.2	Voxelized projector validation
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
5.	Oversampling of 11 was used when voxelizing the phantoms.<br.


<b><u>Experiment 1: Methods</u></b><br>
For this experiment, water cylinders of 100 mm and 400 mm diameter were used. Only 2D simulations were performed. The phantoms were voxelized using different pixel sizes, but constant voxelized phantom volume sizes were used for all pixel sizes: 120 mm for the 100 mm cylinder, and 480 mm for the 400 mm cylinder. The phantoms were voxelized using a Z voxel size of 10X the XY voxel size. All simulations were reconstructed using a pixel size of (1 mm)2, using a reconstructed FOV the same size as the phantom volume size (120 mm for the 100 mm cylinder, and 480 mm for the 400 mm cylinder). Table 2 summarizes all relevant simulation parameters.

**Table 2: Simulation parameters (uniformity phantoms)**
![](https://github.com/xcist/documentation/blob/master/images/CatSim_Manual_Figure_Table_2.png)

<b><u>Experiment 1: Results and Discussion</u></b>
See Figure 7: Analytic and Voxelized simulation results (uniformity phantoms).<br>

The 100 mm phantom is in the left three columns, and the 400 mm phantom is in the right three columns. Within each group, the voxelized phantom pixel size decreases from 1.25 mm, to 1 mm, to 0.5 mm. Note that given the 1 mm reconstructed pixel size, the Nyquist frequency at isocenter is 0.5 mm, which suggests that the phantom pixel size should ideally be less than 0.5 mm. However, for best simulation performance, one might want to compromise on that. This experiment was intended to evaluate the effect of such a compromise.<br>

The top row of images contains the reconstructions from the analytic phantoms/projector. Within each group of three, the images are identical (the analytic results are independent of the voxelized phantom’s pixel size); the image is duplicated for clarity.<br>

The second row of images contains the reconstructions from the voxelized phantoms/projector, displayed with the same window and level as the first row (level = 0 HU, window = 20 HU).<br>

The third row is the difference between the two, displayed with level = 0 HU, window = 10 HU.<br>

The bottom row is a histogram of the difference.<br>

Note that r the analytic simulation isn’t considered to be “ground truth”, in part because no oversampling was used. In principle, for a small enough phantom voxel size, the voxelized simulation should produce more precise edges than the analytic simulation.<br>

In the 100 mm cylinder images, we can see some subtle aliasing artifacts, which reduce as the phantom pixel size decreases, and are “mostly” gone when a 0.5 mm phantom pixel is used. The width of the histogram of the difference image decreases accordingly.<br>

In the 400 mm phantom images, we see the same trend, however the artifacts are more severe, and the distribution is broader.<br>

Note that for both phantoms, for the pixel sizes used, we see continued reductions in artifacts. Therefore, even using a relatively small phantom pixel size, we get better results with the analytic simulation, with no oversampling. Further evaluation might be interesting, using “ultra-fine” voxels of perhaps 0.25 mm or less.
 
<b><u>Experiment 2: Methods</u></b>
This experiment has a few purposes:<br>

1.	Evaluate the voxelized projector using a realistic, anatomical phantom containing biological materials.
2.	Evaluate the voxelized projector using a two dimensional (2D) phantom and an equivalent three dimensional (3D) phantom.
3.	Evaluate the voxelized projector’s 3D performance at the center and edge of the cone angle (i.e. center and first slices).
4.	Verify the results from Experiment 1, applied to an anatomical phantom, at the center and first slices.<br>

An NCAT thoracic phantom of <600 mm diameter was used. One 2D and three 3D simulations were performed. The phantom was voxelized using different pixel sizes, but a voxelized phantom volume size of (600 mm)<sup>2</sup> × 60 mm was used for all pixel sizes. Simulations were reconstructed using a voxel size of either (5 mm)<sup>2</sup>, (5 mm)<sup>3</sup>, or (1 mm)<sup>3</sup>, always using a (500 mm)<sup>2</sup> reconstructed FOV. Table 3 summarizes all relevant simulation parameters.<br>

<b>Table 3: Simulation parameters (NCAT phantoms)</b>
![](https://github.com/xcist/documentation/blob/master/images/CatSim_Manual_Figure_Table_3.png)

<b><u>Experiment 2: Results and Discussion</u></b><br>

See Figure 8: NCAT and Voxelized simulation results (NCAT phantom, center slice) and Figure 9: NCAT and Voxelized simulation results (NCAT phantom, first slice).<br>

The “coarse” simulations (5 mm reconstructed pixels) are in the left two columns, and the “medium” and “fine” simulations (1 mm reconstructed pixels) are in the next two columns.<br>

The “coarse” simulations include one 2D example and one 3D example. The purpose of these was to compare 2D and 3D functionality, and to evaluate the utility of using fairly coarse resolution to produce quick results. The purpose of the “fine” examples was to compare different phantom resolutions (an extension of Experiment 1).<br>

The top row of images contains the reconstructions from the NCAT phantoms/projector. Within each group of two, the images are identical (the NCAT results are independent of the voxelized phantom’s pixel size); the image is duplicated for clarity. The image at the far right in this row is the difference between the two images to the left; its zero values verify that these are the same image.<br>

The second row of images contains the reconstructions from the voxelized phantoms/projector, displayed with the same window and level as the first row (level = 0 HU, window = 100 HU).<br>

The third row is the difference between the two, displayed with level = 0 HU, window = 50 HU.<br>

<b><u>Experiment 2, center slice results</u></b> (see Figure 8)<br>

In the “coarse” images, we can see substantial aliasing artifacts, due to the substantial undersampling. Even with these artifacts, it seems that these results might be of some use in some applications. Perhaps a more optimal performance/quality tradeoff can be found through further experimentation. The results seem very similar between the 2D and 3D examples, with the exception of the feature in the right lung (left side of image). This was not investigated.<br>

In the “medium” and “fine” images, we can see greatly reduced aliasing artifacts, especially with the “fine” results (using the phantom containing 0.5 mm voxels). The image in the middle row of the far right column is the difference between the two images to the left. This shows that reducing the phantom voxel size is affecting the results at the edges of features in the phantom. This is entirely consistent with our Experiment 1 results. As was found with Experiment 1, it might be interesting to try an even smaller phantom voxel size.<br>

In both the “coarse” and “fine” images, we see a curious difference between the NCAT and voxelized results, in the form of an asymmetry. The streak artifact in the difference images emanating from the patient’s left arm (right side of the image) is a residue of the “truncation artifact” that exists in the images both the NCAT and voxelized projectors. The truncation artifact itself is as expected. The mystery is: why does the voxelized result agree with the NCAT result better on one side than the other?<br>

<b><u>Experiment 2, first slice results</u></b> (see Figure 9) <br>

In terms of aliasing, the results for all images are consistent with the center slice results, and are as expected.<br>

Note the large object in all images in the right lung (left side of images). This is assumed to be a tumor.<br>

As expected, the results from both the NCAT and voxelized simulations contain what appear to be cone-beam artifacts. Comparing the results from the NCAT and voxelized phantoms/projectors, we see a difference in the degree of cone-beam artifacts. This is attributed to the phantom voxel size, since the disagreement is reduced when the phantom voxel size is reduced from (1.0 mm)<sup>2</sup> to (0.5 mm)<sup>2</sup>.<br>

Finally, note the substantial artifacts in the difference images, at the spine and in the left lung (right side of images). These were not investigated.

<p align="center" width="110%">
    <img width="110%" src="https://github.com/xcist/documentation/blob/master/images/CatSim_Manual_Figure_7.png"><br>
<b>Figure 7: Analytic and Voxelized simulation results (uniformity phantoms)</b>
</p>
<br>


<p align="center" width="110%">
    <img width="110%" src="https://github.com/xcist/documentation/blob/master/images/CatSim_Manual_Figure_8.png"><br>
<b>Figure 8: NCAT and Voxelized simulation results (NCAT phantom, center slice)</b>
</p>
<br>


<p align="center" width="110%">
    <img width="110%" src="https://github.com/xcist/documentation/blob/master/images/CatSim_Manual_Figure_9.png"><br>
<b>Figure 9: NCAT and Voxelized simulation results (NCAT phantom, first slice)</b>
</p>
<br>


# 12.	Gantry geometry
See the <code>cfg</code> variable summary in section [36.4](#364-geometry-and-detector).<br>
The overall gantry geometry is by<br>
```
cfg.sid = Source-To-IsocenterDistance_Millimeters;
cfg.sdd = Source-To-DetectorDistance_Millimeters;
```

The detector can be positioned slightly off-center relative to isocenter. This is specified by<br>
```
cfg.col_offset = ColumnOffset_Columns;
cfg.row_offset = RowOffset_Rows;
```
which give the relative offset in the u and v direction respectively, in units of columns and rows. <br>

This can be used to achieve quarter detector offset.<br>


The lateral center of the detector, in units of columns, is
```
cfg.col_center = (1 + cfg.col_count)/2.0 - cfg.col_offset;
```
The longitudinal center of the detector, in units of rows, is
```
cfg.row_center = (1 + cfg.row_count)/2.0 - cfg.row_offset;
```



# 13.	Scan protocol
See the <code>cfg</code> variable summary in section [36.5](#365-scan-protocol).<br>

The gantry rotation and table translation are defined by the gantry callback function:<br>
<code>cfg.callback_gantry = 'Gantry_Helical';</code><br>
The same function can be used to compute vibration, multi-source acquisitions, focal spot wobble, etc. The number of views per 360 degrees of rotation is defined by<br>
<code>cfg.views_per_rotation = <i>NumberOfViews</i>;</code><br>

The tube current (without mA modulation) is given by<br>
<code>cfg.mA = <i>XrayTubeCUrrent_mA</i>;</code>

The X-ray quantum noise can be disabled by setting<br>
<code>cfg.disable_xray_noise = <i>XrayNoiseDisableFlag</i>;</code>

The seed of the random generators can be set by<br>
<code>cfg.seed = [];</code>
or<br>
<code>cfg.seed = <i>SeedInteger</i>;</code><br>
If the seed is empty, every run has a different noise realization. If it is set to a particular (integer) value, the same random realization will be used every time.<br>

The mA modulation callback routine and level are set using<br>
<code>cfg.callback_mA_modulation = [];</code>
or<br>
<code>cfg.callback_mA_modulation = 'mA_modulation_sin';</code><br>
<code>cfg.mA_modulation = 0;</code><br>
If the callback function field is empty, no mA modulation is applied. Otherwise, a level of 0.0 means NO modulation and 1.0 means modulation between 0% and 200%.<br>

The gantry rotation speed is defined by<br>
<code>cfg.rotation_period = <i>GantryRotationPeriod_Seconds</i></code><br>

The initial time (in s, usually 0s), the initial table position (in mm) and the initial rotation angle (in degrees) of the simulation are defined by<br>
<code>cfg.start_time = <i>ScanStartTime</i>;</code><br>
<code>cfg.start_z = <i>ScanStartZ_Millimeters</i>;</code><br>
<code>cfg.start_angle = <i>ScanStartAngle_Degrees</i>;</code><br>

For example, if an object is positioned at -100mm, it will be at the center of the gantry for a table z-position of +100mm. The table speed (in mm/s) is defined along the positive z-axis by<br>
<code>cfg.table_speed = <i>TableSpeed_MillimetersPerSecond</i>;</code><br>
which is zero for axial acquisitions.<br>

The rotation direction is defined by<br>
<code>cfg.rotation_direction = <i>GantryRotationDirecton</i>;</code><br>
where 1 means counterclockwise and –1 means clockwise (as viewed from the back) of the gantry.<br>

The total scan length can be defined by the total number of views (always integer) or by the total number of rotations (can be non-integer):<br>
<code>cfg.total_n_views = 5*cfg.views_per_rotation;</code><br>
or<br>
<code>cfg.n_rotations = 5;</code><br>

The gantry tilt angle (in degrees) is defined by<br>
<code>cfg.tilt_angle = <i>GantryTiltAngle_Degrees</i>;</code><br>
The gantry is tilted around the x-axis: positive tilt angle means that for positive y, the mid-plane is tilted away in the negative z-direction (left-handed convention).<br>

It is possible to break up simulations into a number of sub-simulations by defining particular start and stop views:<br>
<code>cfg.start_view = <i>StartViewNumber</i>;</code><br>
<code>cfg.stop_view = <i>StopViewNumber</i>;</code><br>
Normally a simulation would start at view 1 and stop at view <code>cfg.total_n_views</code>.<br>

Air and offset scans typically consist of a single noise-free view (in simulations):<br>
<code>cfg.airscan_total_n_views = <i>AirScan_NumberOfViews</i>;</code><br>
<code>cfg.offsetscan_total_n_views = <i>OffsetScan_NumberOfViews</i>;</code><br>
except for multi-source simulations in which each source produces a different air flux at the detector.<br>


# 14.	X-ray source and focal spot
See the <code>cfg</code> variable summary in section [36.6](#366-source--focal-spot-dimensions).<br>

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
<b>Note:</b> In order to take full advantage of the focal spot and detector models, and correctly model spatial resolution, appr


# 15.	Spectrum
See the <code>cfg</code> variable summary in section [36.7](#367-spectrum).<br>
```
cfg.callback_spectrum = 'Spectrum';
```
specifies the function that reads or computes the spectrum.
<code>cfg.spectrum_filename</code> specifies the file that contains the spectral information of the source. More details are given below.
<code>cfg.energy_weighting</code> is a flag to switch between photon counting (0) and energy integration (1).<br>

The energy dependence of the X-ray source is defined by a spectrum file. The detector dependence is defined by the scintillator material, scintillator thickness and the energy weighting. The spectrum files are ASCII text files. The first row contains an integer defining the number of energy bins in the spectrum file. All other rows contain a pair of numbers: the energy (in keV) and the number of photons in that energy bin. The first row represents the lowest energy in the spectrum, and the last row represents the highest energy in the spectrum. If needed, the spectrum will be re-binned to the desired number of energy bins. The X-ray takeoff angle may be provided in the end of the file, otherwise it always assumes that the target anode angle is its takeoff angle.<br>

In 2011, the existing CatSim x-ray spectrum files were carefully evaluated related to the contrast and noise that were produced by equivalent simulations and measurements in uniform circular phantoms. Results, particularly related to noise, we not as closely matched as we had hoped. New spectra were then developed and evaluated using three different spectrum generation tools, at the four common kVs (80, 100, 120, 140). The spectra were also evaluated by performing simulations and measurements of the signal detected after transmission through various thicknesses of PMMA and also aluminum, using the same four spectra. Validation results are recorded in separate documentation. We evaluated the four common kVps with a 20 cm water phantom (the “QA” phantom), and 35 cm and 48 cm LDPE phantoms. We found disagreement of <5% in noise over the entire range of conditions, except that the disagreement was even greater for 80 kVp in the larger phantoms. This was a substantial improvement over the existing spectra.<br>

The results led us to a new strategy for CatSim spectra:

<ol>

<li>For most accurate results, use the new spectrum files in the “spectrum” directory. These include the attenuation of the inherent filtration of the VCT/HD (“Hercules”) X-ray tube. They are named in the format <code>xspect_tar7_<i>kVp</i>_filt.dat</code>, which indicates that they were produced using XSPECT (v3.5), a 7° tungsten anode angle, <i>kVp</i> available from 60 to 160 kVp in 10 kVp steps, and the <b>inherent filtration was applied</b>. These spectra were only evaluated <u>in the central few planes</u>; expect some modest errors at the extreme ends of the VCT/HD cone beam.</li><br>

When using these files, if you want to use the spectrum of the VCT/HD, be sure that the <code>cfg.flat_filters</code> parameter is not specified in your configuration file. (This will default to no added filtration.) But of course, if you want to simulate a system that has added filtration, <code>cfg.flat_filters</code> can be used to do that.<br>

The older spectrum files (sp_<i>kVp</i>.dat and VCT<i>kVp</i>N.dat, as well as a few miscellaneous others) were moved to a “obsolete/spectrum” directory. If you would like to use these files, (e.g. for compatibility with older experiments) you will need to revise your configuration file to point to the “obsolete/spectrum” directory. Please do <u>not</u> move them into the primary “spectrum” directory in your local copy of CatSim, because then if you inadvertently “commit” these back into the CatSim code repository, they will be in the wrong place.<br>
</li>

<li>If you want to perform simulations with other conditions (e.g. other anode angles, inherent filtration, etc.), there are a few options:<br>

<ol>
<ol type="a">
<li>You can use the same spectrum files, but add more filtration using the <code>cfg.flat_filters</code> parameter.</li><br>

<li>You can use the spectra that don’t include the inherent filtration of the VCT/HD (“Hercules”) X-ray tube. They are named in the format <code>xspect_tar7_<i>kVp</i>_orig.dat</code>, which indicates that they were produced using XSPECT (v3.5), a 7° tungsten anode angle, <i>kVp</i> available from 60 to 160 kVp in 10 kVp steps, and <b>no filtration was applied</b>.</li><br>

You can apply your own inherent filtration using the “cfg.flat_filters” parameter.<br>

<li>You can generate new spectra for any anode angle and any kVp, using XSPECT. We have explicit permission from the authors to use this. It can be downloaded from: http://www.engin.umich.edu/class/ners580/ners-bioe_580/index580.html </li><br>


</ol type="a">

<ul>

This is a complex process, because the spectra from XSPECT need to be calibrated. If you want to pursue this, please contact [Paul FitzGerald](mailto:fitzgerald@ge.com). If you take this approach, you will need to consider this:

<b><u>Important note on photon amplitude:</u></b><br>
We found that the photon amplitude in the spectra provided by XSPECT does not result in noise in simulations that agrees well with measurements. Therefore, a scaling factor is needed in order to achieve the right level of noise when using CatSim. A <b>scaling factor of ~931</b> for spectra generated by the XSPECT with an increment of 0.5 keV <b>was empirically determined</b> on GE's LightSpeed VCT system under 120 kVp with a cylindrical 20 cm water phantom ("QA" phantom).<br>

One of the major reasons that the scaling factor is required is the unit difference between XSPECT and CatSim: <br>
XSPECT produces photons/sec/cm<sup>2</sup>/<b>mA</b> at 1 m per energy bin, whereas<br>
CatSim expected photons/sec/cm<sup>2</sup>/<b>A</b> at 1 m per energy bin.<br>

This accounts for a factor of 1000, meaning that the unexplained disagreement is approximately 7% (1 - 0.931). One possible explanation for this might be difference between simulated photon production rate (using XPECT) and the true rate (on the VCT).<br>

The spectrum files are stored as produced by XSPECT. This means that scale factors must be applied that correct for this.<br>

In versions of CatSim prior to 5.2, the units of the spectrum files were not handled clearly and consistently, leading to some confusion.<br>

As of CatSim version 5.2:<br>

- CatSim assumes, by default, spectrum file units  of photons/sec/cm<sup>2</sup>/mA at 1 m (like XSPECT output).<br>
- CatSim provides for "cfg" parameters that allow for scaling the spectrum file.<br>
- The new factors can be specified in the "cfg" file. For example,<br><br>

```
cfg.spectrum_scale_mm = 0;
cfg.spectrum_scale_mA = 1;
cfg.spectrum_scale_correction_factor = 0.931;
```
<br>

<ul>

The first statement tells CatSim whether or not the spectrum file is stored in CatSim's internal units of photons/sec/mm<sup>2</sup>/\<current>.
<ul>
If this is 1, CatSim will not apply a scale factor for area.<br>
If this is 0, CatSim will assume that the file data is in units of photons/sec/cm<sup>2</sup>/<&#99;&#117;&#114;&#114;&#101;&#110;&#116;>, and apply a factor of 10<sup>-2</sup>, to convert to CatSim's internal units.<br>
(This is the default.)<br>
</ul>
<br>

The second statement tells CatSim whether or not the spectrum file is stored in CatSim's internal units of photons/sec/\<area>/mA.<br>

<ul>
If this is 1, CatSim will not apply a scale factor for current. (This is the default.)<br>
If this is 0, CatSim will assume that the file data is in units of photons/sec/<&#0097;&#0114;&#0101;&#0097;>/A, and apply a factor <br>of 10<sup>-3</sup>, to convert to CatSim's internal units.<br>
</ul>
<br>

The third statement tells CatSim that the spectrum file needs to be adjusted by an empirically-determined "fudge factor".<br>
<ul>

By default, no factor is applied.<br>
This is where our empirically-determined factor can be applied.<br>

</ul>

</ul>

# 16.	Bowtie and flat filters<br>

See the <code>cfg</code> variable summary in sections [36.8](#368-bowtie) and [36.9](#369-filtration).<br>

Bowtie filters are specified by the thickness (in cm) of Al, graphite, Cu, and Ti, as a function of alpha (the fan-angle of a detector column relative to the center channels).<br>

<code>cfg.bowtie_filename = '<i>BowtieFilename</i>';</code><br>


specifies the file that defines the bowtie.<br>

Bowtie definition files are text files located in the directory bowtie. Each file contains one row for each alpha, and each row contains 5 numbers: alpha, Al thickness (cm), graphite thickness (cm), Cu thickness (cm), and Ti thickness (mm). <code>VCTlarge.txt</code> and <code>VCTsmall.txt</code> represent approximations of the GE LightSpeed bowtie filters. If no bowtie is needed, specify <code>none.txt</code>.<br>

<code>cfg.callback_bowtie = 'Bowtie';</code><br>

specifies the function that gets the bowtie definition from <i>BowtieFilename</i> and converts into the format desired by CatSim. <code>GetBowtie</code> does not support variations in z such as the Heel effect.<br>

<code>cfg.enable_dynamic_bowtie</code> is a flag that enables dynamic bowties.<br>

For most accurate results, the “VCT” bowties should be used. The older bowtie files (<code>bodybow.txt</code>, <code>headbow.txt</code>, and <code>none.txt</code>) have been moved to the <code>obsolete/bowtie</code> directory. If you would like to use these files, (e.g. for compatibility with older experiments) you will need to revise your configuration file to point to the <code>obsolete/bowtie</code> directory. Please <u>do not</u> move them into another bowtie directory in your local copy of CatSim, because then if you inadvertently <code>svn</code> commit these back into the CatSim code repository, they will be in the wrong place.<br>

Note: The bowtie file does <b>not</b> specify a “solid model” of the bowtie – it specifies the <i>path</i> length through the different materials of a bowtie. The only bowtie files implemented are for the LightSpeed VCT. For the 750HD, the bowtie is the same physical design, but it’s located at a slightly different position with respect to the source focal spot. Therefore, the bowtie files for the 750HD would have to be different, but they have not been updated to reflect this change.<br>

Flat filters can also be placed between the source and the subject. <code>cfg.flat_filters</code> can specify a series of materials and thicknesses to define flat pre-patient filters. The material of the filter has to correspond to material files in materials/. See section17: Materials. For example:<br>

```
cfg.callback_filtration = 'Filter_Flat';
cfg.flat_filters = {'al' 1.5 'cu' 0.075};
```
<br>
specifies a filter stack of 1.5 mm aluminum and 75 microns of copper.<br>
<br>
Note: CatSim applies a cosine factor to compute the path length through these filters across alpha (in-plane angle). Because the filters are flat, there is no dependence on the filter position with respect to the source focal spot. CatSim does <b>not</b> apply a cosine factor across gamma (angle in the cone beam (z) direction), unless the spectrum is also defined as a function of cone angle, in which case a cosine factor in the gamma direction is also applied.

# 17.	Materials<br>

The ASCII text-files for the material composition and constants are located in a directory <code>catsim/materials/</code> and have no extension (files with extension .mac and .rho are obsolete material definition files, and have been moved to the <code>obsolete/materials</code> directory). The first line specifies the number of elemental components. The second line contains the mass density (g/cm<sup>3</sup>), and the next lines contain the atomic number and the mass fraction of the respective components. The mass density is absolute. The mass fractions are relative (they don’t need to sum to 1 – they are normalized in the code).<br>

<u>Disclaimer</u>: Material files included with CatSim may or may not be precisely correct. In general, you can probably assume that elemental material files are correct, but material files for mixtures may include approximations.<br>

The mass attenuation coefficients of the materials are determined from files that are stored in subdirectories under <code>catsim/materials</code>. These files separate the energy-dependent Compton, photoelectric, and Rayleigh absorption processes for each element. These files were obtained from Geant4, and are used under the Geant4 Software License, found at http://geant4.cern.ch/license/LICENSE.html.

# 18.	Phantom
See the <code>cfg</code> variable summary in section [36.11](#3611-input-phantom-and-scale).<br>

CatSim accepts three different phantom syntaxes, as well as voxelized phantoms. These are described in sections 18.1: FORBILD syntax, 18.2: CatSim syntax, and 18.3: NURB syntax.<br>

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
This is set according to which type of phantom file is used, and which projector callback is specified. For details of these dependencies see Table 1: Phantom types and associated callback functions, and section 36: Summary of cfg structure parameters.<br>


The phantom file is given by<br>

<code>cfg.phantom_filename = '<i>FileName</i>';</code><br>

where <i>FileName</i> is a file with extension <code>.pp</code> (FORBILD syntax), <code>.ppm </code>(CatSim syntax), or <code>.nrb</code> (NCAT syntax). These can be located in the phantoms directory, but a full path can be included optionally, or the file can be specified relative to the current working directory.<br>

<code>cfg.phantom_scale = <i>ScaleFactor</i>;<br>

is an optional scale factor to be applied to the phantom. Generally CatSim uses mm for all dimensions. Since a lot of the FORBILD phantoms are defined in cm, they need to be combined with a scale factor of 10 in order to represent the correct phantom sizes in mm. Similarly, any phantom can be scaled up and down to represent the same phantom with different sizes.

## 18.1	FORBILD syntax<br>
This syntax is currently preserved for backward compatibility. <b>In the near future, we might discontinue support for this syntax. We recommend that all new phantoms be implemented in one of the other syntaxes, and that existing FORBILD phantoms be converted to one of the other syntaxes.</b><br>
For these phantoms, use<br>

<code>cfg.callback_projector = 'C_Projector_Analytic';</code><br>

The phantom file can contain one or more objects and each object is specified using the following syntax:<br>

<code>{[<i>Type: x=X, y=Y, z=Z, Geometry</i>], material=<i>Mat</i>, density=<i>Den</i>}</code><br>

where:<br>

<table>
<tr>
<td>Type</td>  
<td> defines the type of object and can be Sphere, Box, Cylinder_x, Cylinder_y, Cylinder_z, Cylinder, Ellipsoid, Ellipsoid_free, Ellipt_Cyl, Ellipt_Cyl_x, Ellipt_Cyl_y, Ellipt_Cyl_z.</td>
</tr>

<tr>
<td>X, Y, and Z</td>
<td>represent the location of the center of the object</td>
</tr>

<tr>
<td>Geometry</td>	
<td>represents the type-dependent geometrical parameter (see http://www.imp.uni-erlangen.de/forbild/english/results/drasim.html for a more detailed syntax)</td>
</tr>

<tr>
<td>Mat</td>
<td>is the material of the object. This has to correspond to material files in <code>materials/</code>. See section 17: Materials. The default material is water.</td>
</tr>

<tr>
<td>Den</td>
<td>not to be confused with the mass density, represents the density of this object relative to the normal mass density of the specified material. The default value is 1.0.</td>
</tr>
</table>

The order in which the objects are specified will determine the priority: an object replaces an earlier-defined object wherever they overlap.<br>

Figure 10 shows some examples of FORBILD-type phantoms simulated with CatSim: head phantom, high-contrast resolution phantom, and thorax phantom. More details on the FORBILD phantoms are found on the FORBILD website at
http://www.imp.uni-erlangen.de/forbild/english/forbild/. The line intersections are computed in closed form.<br>

<p align="center" width="110%">
    <img width="110%" src="https://github.com/xcist/documentation/blob/master/images/CatSim_Manual_Figure_10.png"><br>
<b>Figure 10: Example FORBILD phantoms</b>
</p>



## 18.2	CatSim syntax
<img align="right" width="20%" src="https://github.com/xcist/documentation/blob/master/images/CatSim_Manual_Figure_Section_18.2.png">

CatSim was originally developed to simulate the following analytic objects: cylinders, ellipsoids, boxes, and clipping planes. Subsequently, the capability to simulate other analytic objects has been added including hyperboloids of one plane, hyperboloids of two planes, cones, and tori (see figure to the right). However, the FORBILD syntax does not support all these objects. For this and other reasons, we developed a new phantom format that’s based on Matlab syntax. We use the extension <code>.ppm</code> for the new (Matlab-based) format.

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

## 18.3	NURB syntax<br>

For these phantoms, use<br>
<code>cfg.callback_projector = 'C_Projector_NCAT';</code><br>

Two programs, which are not part of CatSim, are used to produce phantoms in this format. These programs, developed by Paul Segars, et. al., are called NCAT and XCAT. Therefore, the resulting phantoms, and the functions associated with using them, often contain NCAT or XCAT in their names. Both NCAT and XCAT produce phantoms in the NURB format.<br>

<u>Note to GE’s academic collaborators</u>: To obtain the software required to produce NCAT phantoms, please contact Paul Segars at [paul.segars@duke.edu](mailto:paul.segars@duke.edu).<br>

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

The <i>material_id</i> is a number from 0 to 16 that specifies the material. The ncat materials are as follows:<br>
```
0	ncat_water
1	ncat_muscle
2	ncat_lung
3	ncat_dry_spine
4	ncat_dry_rib
5	ncat_adipose
6	ncat_blood
7	ncat_heart
8	ncat_kidney
9	ncat_liver
10	ncat_lymph
11	ncat_pancreas
12	ncat_intestine
13	ncat_skull
14	ncat_cartilage
15	ncat_brain
16	ncat_spleen
```
## 18.4	Dynamic Phantoms<br>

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

# 19.	CatVoxel<br>

See the <code>cfg</code> variable summary in section [36.19](#3619-catvoxel).<br>

In many cases, it is useful to have a voxelized version of an analytic phantom. For example, one may wish to compare reconstructed images against a gold standard. Also, CatDose and CatScatter use voxelized phantoms so it is useful to be able to translate phantoms for this reason. CatVoxel provides a means of producing such a dataset. To run CatVoxel, simply type: <br>

<code>catvoxel <i>ConfigFilename</i>;</code><br>

Note the terminating semicolon (;). This is used because catvoxel returns a large 3D matrix, and Matlab prints this to the console unless the semicolon is used.<br>

The parameters from the configuration file that are used are<br>

```
cfg.phantom_filename
cfg.phantom_scale
cfg.recon_size
cfg.recon_fov
cfg.recon_xcenter
cfg.recon_ycenter
cfg.recon_planes
cfg.recon_slice_thickness
cfg.recon_zcenter
```

<table>
<tr>
<td><code>cfg.material_volumes</code></td>	
<td>specifies whether to compute (1) a volume for each material in the phantom, representing the volume fraction of that material within each voxel; or (0) a volume representing the linear attenuation coefficient at each voxel.</td>
</tr>

<tr>
<td><code>cfg.make_img_kv</code></td>
<td>specifies the energy at which the linear attenuation coefficient is to be computed (if <code>cfg.material_volumes</code> is 0).</td>
</tr>

<tr>
<td><code>cfg.vol_os</code></td>	
<td>indicates the amount of oversampling that is to be done in computing the voxel values.</td>
</tr>

<tr>
<td><code>cfg.write_vp</code></td>
<td>if <code>cfg.material_volumes</code> is true, indicates whether or not to write out a .vp file and the material volume fraction volume files.</td>
</tr>

</table>

Many of these parameters are described elsewhere. The key ones are explained next.<br>

CatVoxel can produce one of two types of output; the mode is controlled by <code>cfg.material_volumes</code>. If this is 1, CatVoxel produces image volumes for each material in the phantom, representing the volume fraction of that material within each voxel. Otherwise, CatVoxel produces an image volume representing the linear attenuation coefficient at each voxel. In the latter mode, the coefficients are determined at a single specified energy, specified by <code>cfg.make_img_kv</code>.<br>

In the material volume mode, the image volumes are produced in the order of the materials in the phantom’s material list (one image volume per material).<br>

For voxels that are intersected by an analytic shape, the value of that voxel for a given volume represents the average over the voxel. In the attenuation coefficient mode, the value is calculated considering the proportional density and composition of all materials that are present in the voxel. In the material volume mode, the volume fraction is proportional to the fraction of the voxel that contains that particular material. For example, if half of a given voxel is within an object made of the given material and the object includes this material at the standard density (1), the value for this voxel will be 0.5.<br>

The precision with which partial voxels are calculated is determined by <code>cfg.vol_os</code>. To explain this requires a brief summary of the inner workings of CatVoxel. The 3D image is formed by computing object intersection points along a series of parallel rays through the phantom. If <code>cfg.vol_os</code> is 1, there is one ray for each (x,y) pair in your 3D grid (or in other words, for each 1-D stack of voxels in the z direction). CatVoxel outputs for each of these voxels the average linear attenuation coefficient on the line segment formed by the intersection of the ray and the voxel. If <code>cfg.vol_os</code> is N, there are N<sup>2</sup> rays used (a uniform N by N grid) for each stack of voxels. In this case, the average is taken over the intersection between a voxel and all N<sup>2</sup> rays. The higher N is, the better the estimate of the average linear attenuation coefficient in each voxel will be, and the longer CatVoxel will take to run.<br>

If you want to use these voxelized phantoms for catdose, you need to also write a <code>.vp</code> file (i.e., set <code>cfg.write_vp = 1</code>). Alternatively, you can use an analytic phantom directly as input to catdose or catscatter and these programs will convert them to voxelized phantoms internally. <br>

A <code>.vp</code> file describes a voxelized phantom.  Such files can be used as input for catvoxel. They contain the following information:
```
vp.n_materials
```

And for each material:<br>

```
vp.mat_name
vp.densitymap_filename
vp.densitymap_type
vp.cols
vp.rows
vp.slices
vp.x_size
vp.y_size
vp.z_size
```

For example, this <code>.vp</code> file has only one material, if a second material was used, it would be specified with {2}.<br>

```
vp.n_materials = 1;
vp.mat_name{1} = 'water';
vp.volumefraction_filename{1} = 'mcatsim/base/phantoms/ph.VolumeFraction_water ';
vp.volumefraction_type{1} = 'float';
vp.cols{1} = 128;
vp.rows{1} = 128;
vp.slices{1} = 20;
vp.x_size{1} = 2.000000;
vp.y_size{1} = 2.000000;
vp.z_size{1} = 2.000000;
```


<b><u>CatVoxel examples:</u></b><br>

The following examples convert a simple analytic phantom to a voxelized equivalent. They produce image volumes for each material in the phantom (in this case PMMA and water). The data in the image volumes represent the fraction, by volume, of each material in each voxel. The image volumes will be written to the /base/phantoms directory. These can be viewed using an image viewer such as ImageJ. For each of these, read /base/phantoms/CTDI_16cm_0p6ccWaterChambers.VolumeFraction_pmma into your viewer. The data type is 32-bit real Leave each viewer window open, because each example will overwrite the files from the previous ones.<br>

```
catvoxel('test_catvoxel_Analytic_materials.cfg', '', 'cfg.vol_os=1', 'cfg.recon_size=80');
```

will produce a low spatial resolution conversion, using no oversampling. The matrix size is 80x80x1.<br>
```
catvoxel('test_catvoxel_Analytic_materials.cfg', '', 'cfg.vol_os=11', 'cfg.recon_size=80');
```

will produce a low spatial resolution conversion, using typical oversampling. The matrix size is 80x80x1. Inspect this image, and compare with the previous example. The gradient at the boundaries are a result of the oversampling. Note that with insufficient oversampling, the phantom conversion process could produce an unacceptably asymmetric phantom.<br>

Screenshots of the previous two examples are shown in Figure 11.
```
catvoxel('test_catvoxel_Analytic_materials.cfg', '', 'cfg.vol_os=11', 'cfg.recon_size=200');
```

will produce a higher spatial resolution conversion (1 mm pixels), using typical oversampling. The matrix size is 200x200x1. Inspect this image, and compare with the previous example. The edges are smoother, but since these pixels are similar in size to a typical reconstruction grid, this phantom may not be an acceptable equivalent to the original analytic phantom.<br>
```
catvoxel('test_catvoxel_Analytic_materials.cfg', '', 'cfg.vol_os=11', 'cfg.recon_size=1000');
```

will produce an even higher spatial resolution conversion (0.2 mm pixels), using typical oversampling. The matrix size is 1000x1000x1. Inspect this image, and compare with the previous example. The edges are smoother yet. Since these pixels are smaller than those used in a typical reconstruction grid, this phantom may be an acceptable equivalent to the original analytic phantom. However, phantoms with such small voxel size suffer from two disadvantages: the phantoms take longer to construct, and simulations that use them will take longer to run.<br>

Screenshots of the two previous examples are shown in Figure 12.<br>

<p align="center" width="100%">
    <img width="100%" src="https://github.com/xcist/documentation/blob/master/images/CatSim_Manual_Figure_11.png"><br>
<b>Figure 11: Results of CatVoxel's oversampling.</b>
</p>


Both images are 200 mm * 200 mm, 2.5 mm * 2.5 mm pixels.<br>
A) <code>vol_os</code> = 1.<br>
B) <code>vol_os</code> = 11.<br>
Orange arrows: Note gradient produced by oversampling.<br>
Green arrows: Note gradient in both images.<br>
Red arrows: Note gradient produced by oversampling.<br>
Green and red arrows show the asymmetric nature of CatVoxel, when insufficient oversampling is used.<br>

<p align="center" width="100%">
    <img width="100%" src="https://github.com/xcist/documentation/blob/master/images/CatSim_Manual_Figure_12.png"><br>
<b>Figure 12: Results of CatVoxel's voxel size.</b>
</p>


Both images show the edge of a 160 mm diameter phantom and a 13 mm diameter hole, and are zoomed to the same scale. Both voxelized phantoms were made with. <code>vol_os</code> = 11.<br>

A) 1.0 mm * 1.0 mm pixels.<br>
B) 0.2 mm * 0.2 mm pixels.<br>

# 20.	PhantaSee<br>

As mentioned previously, CatSim now includes a utility that allows users to view, modify, and design phantoms. This utility currently has some limitations including i) a lack of robustness; ii) incompatibility with FreeMat (it is for use in Matlab only); iii) GUI non-idealities when run under Linux (we suggest running it under Windows); and iv) inability to read FORBILD style phantoms (<code>.pp</code> files) (takes <code>.ppm</code> files only). The main window of this utility is shown in Figure 13.

<p align="center" width="100%">
    <img width="50%" src="https://github.com/xcist/documentation/blob/master/images/CatSim_Manual_Figure_13.png"><br>
<b>Figure 13: PhantaSee control window</b>
</p>


Each object in the phantom has a check box next to its name. The checkmark determines if the object is visible in the viewer window. Objects can be grouped together and manipulated as one. When objects are grouped, they share the same color. Object properties can be modified in the “Object Editor” panel. These properties include location, size, angles, clipping planes, axial limits (hyperboloids only), and shape (torus only). After selecting a property, the value can be modified using the plus and minus buttons. The step size can be changed by clicking on the up and down buttons.<br>

Objects can be deleted or added using the popup menus on the bottom left. Phantoms can also be saved, loaded, scaled and reboxed using the appropriate buttons. It may be necessary to change the camera properties when the phantom is scaled or modified significantly. This can be done using the camera toolbar on the viewer window.<br>

The phantom viewer window is shown in Figure 14. It shows a surface rendering of the phantom. The rendering can be rotated, translated, etc. using the mouse and the camera Toolbar. The scene light can be toggled using the yellow button. In this example, the skull and nose objects have been made partially transparent so that interior objects can be seen.<br>


<p align="center" width="100%">
    <img width="50%" src="https://github.com/xcist/documentation/blob/master/images/CatSim_Manual_Figure_14.png"><br>
<b>Figure 14: PhantaSee Viewer window</b>
</p>

Note that converting a <code>.pp</code> file to <code>.ppm</code> format is as easy as running CatSim since CatSim automatically translates <code>.pp</code> files into <code>.ppm</code> files each time one is read in.

# 21.	Detector and detector modules<br>

See the <code>cfg</code> variable summary in sections [36.4](#364-geometry-and-detector) and [36.13.2](#36132-crosstalk).<br>

The detector is defined by a callback function. In principle, there can be multiple callback functions available, each with its own features and configuration variables. In practice, there is currently only one released callback function, which is specified by the following line in CatSim’s configuration file.<br>

<code>cfg.callback_detector = 'Detector_ThirdgenCurved';</code><br>

This computes the entire detector structure, including the module definitions, module coordinates, cell coordinates, sample coordinates and weights. This routine uses the parameters discussed below.

## 21.1	Third generation/Curved CT detector
The detector is built as a set of planar detector modules, which can but do not have to represent actual (manufactured) detector modules. These modules are arranged side by side in an arc such that columns in the detector modules are parallel, and rows in the detector modules form a piecewise linear arc. The radius of the arc (in mm), from the nominal center of the source to the center of each detector module, is given by<br>

<code>cfg.sdd = <i>Source-to-Detector Distance</i>;</code><br>

Only one row of modules is permitted (i.e. modules can be replicated laterally – in the row direction – but not longitudinally). The number of modules in the detector, i.e. replicates in the row direction,  is specified by<br>

<code>cfg.n_modules = <i>number of detector modules</i>;</code><br>

There will be typically only one module type, but many modules. However, it is possible to model a planar detector by specifying a single module. One disadvantage to this is that some of the projectors are multi-threaded. This is accomplished by distributing the projection task on a per-module basis. Therefore, the performance improvement of multi-threading would not be realized if a single detector module were specified.<br>

The numbers of columns and rows per module are specified by<br>

<code>cfg.cols_per_mod = <i>number of columns per module</i>;</code><br>
<code>cfg.rows_per_mod = <i>number of rows per module</i>;</code><br>

The total number of rows in the detector is given by <br>
<code>cfg.row_count = cfg.rows_per_mod;</code><br>

The total number of columns in the detector (sum for all modules) is given by <br>
<code>cfg.col_count = <i>number of detector columns</i>;</code><br>

If this is specified as a constant that is less than <code>cfg.cols_per_mod*cfg.n_modules</code>, then the size of the “edge” modules is reduced accordingly.<br>

The total number of cells in the detector (sum for all modules) is given by <br>
<code>cfg.total_n_cells = cfg.col_count*cfg.row_count; </code><br>

The detector column size and row size, or the u and v dimensions of a single detector cell (in mm) are specified by<br>
<code>cfg.col_size = <i>detector pixel u dimension (mm)</i>; </code><br>
<code>cfg.row_size = <i>detector pixel v dimension (mm)</i>; </code><br>

The detector fill fraction is specified by<br>
<code>cfg.col_fillfraction = <i>detector pixel fill fraction in u direction</i>; </code><br>
<code>cfg.row_fillfraction = <i>detector pixel fill fraction in v direction</i>; </code><br>

This models the fact that there is a small dead zone between detector columns and rows respectively. A fill fraction of 1.0 means that the detector has no dead space. A fill fraction of 0.0 means that the detector is completely inactive.<br>

Note: In order to take full advantage of the focal spot and detector models, and correctly model spatial resolution, appropriate oversampling must be utilized. See section 23: Sampling.<br>

The number of samples to use per detector cell in the column and row direction is specified by<br>
<code>cfg.col_oversample = <i>detector pixel oversampling in u direction</i>; </code><br>
<code>cfg.row_oversample = <i>detector pixel oversampling in v direction</i>; </code><br>

The sample locations are distributed uniformly inside the active area of the detector. Some additional samples are placed at the edge of the neighboring detector cells to model x-ray crosstalk. X-ray crosstalk (not including optical crosstalk) is specified by <br>
<code>cfg.col_crosstalk = <i>detector pixel crosstalk fraction in u direction</i>; </code><br>
<code>cfg.row_crosstalk = <i>detector pixel crosstalk fraction in v direction</i>; </code><br>

which is the fraction of the signal that is detected as cross-talk in neighboring detector columns/rows. For example 0.05 means that each column/row receives 5% of the x-rays from both neighboring columns/rows.<br>

If a CatSim user defines his own <code>detector_callback</code> routine, some additional parameters may be required.<br>

In the detector callback function, the detector is defined as a structure <code>det</code> containing the following fields: (see Figure 15: Detector definition)

<table>
<tr>
<td><code>det.n_modules</code></td>
<td>number of detector modules</td>
</tr>

<tr>
<td><code>det.modtypes</code></td>
<td>vector of size [<code>det.n_modules</code>] specifying the module types; this is one-based in Matlab and will automatically be converted to zero-based when passing to C. So if all modules are of the same type, this should be an [<code>det.n_modules</code>] array of all ones.</td>
</tr>

<tr>
<td><code>det.modcoords</code></td>
<td>[<code>3 * det.n_modules</code>] array of module centers (x,y,z) in mm.</td></tr>


<tr>
<td><code>det.uvecs</code></td>
<td>[<code>3 * det.n_modules</code>] array of unit vectors defining a u-direction (x,y,z) for each module. The u-vector is typically perpendicular to the rotation axis.</td></tr>


<tr>
<td><code>det.vvecs</code></td>
<td>[<code>3 * det.n_modules</code>] array of unit vectors defining a v-direction (x,y,z) for each module. The v-vector is typically parallel to the rotation axis.</td></tr><br> 


<tr>
<td><code>det.total_n_cells</code></td>
<td>total number of detector cells, i.e., the sum of the number of cells in all modules.</td></tr>


<tr>
<td><code>det.n_moddefs</code></td>
<td>number of different module definitions; often this will be one, assuming all modules are of the same type. </td></tr>


<tr>
<td><code>det.n_cells</code></td>
<td>[<code>det.n_moddefs</code>] array with the number of cells in each module type</td></tr>


<tr>
<td><code>det.cellcoords</code></td>
<td>[<code>2 * max(n_cells) * det.n_moddefs</code>] array with the cell (u,v) coordinates for each module type. The cell coordinates are defined relative to the module center, along the u and v coordinates, in mm.</td></tr>


<tr>
<td><code>det.n_samples</code></td>
<td>[<code>det.n_moddefs</code>] vector with the number of samples per cell.</td></tr>


<tr>
<td><code>det.samplecoords</code></td>
<td>[<code>2 x max(det.n_samples) * det.n_moddefs</code>] array of sample centers for each module type. All cells in a module type have the same sampling pattern. The sample coordinates are defined relative to the cell centers, along the u and v coordinates, and in mm. The samples may include x-ray crosstalk samples in neighboring cells.</td></tr>


<tr>
<td><code>det.weights</code></td>
<td>[<code>max(det.n_samples) * det.n_moddefs</code>] array of relative sample weights for each module type. The weights have to sum up to one!</td></tr>


<tr>
<td><code>det.activearea</code></td>
<td>[<code>det.n_moddefs</code>] array of the cell active area for a given module type. </td></tr>


<tr>
<td><code>det.width</code></td>
<td>[<code>det.n_moddefs</code>] array of module widths. This serves as bounding box for all cell samples.</td></tr>


<tr>
<td><code>det.height</code></td>
<td>[<code>det.n_moddefs</code>] array of module heights. This serves as bounding box for all cell samples.</td>
</tr>
</table>


<p align="center" width=100%>
<img width=100% src="https://github.com/xcist/documentation/blob/master/images/CatSim_Manual_Figure_15.png"><br>
<b>Figure 15: Detector definition</b>
</p>



## 21.2	Pack-Module structure and Multi-Z-Module <br>

Pack-Module structure and Multi-Z-Module are the new design of detector in Release 6.0. The detector is built as 2D arrays of modules, and a module is a 2D array of packs, a pack is a 2D array of cells, as shown in Figure 16, the detector is defined with 4 by 3 modules, the module is defined with 2 by 2 packs and the pack is defined with 3 by 3 cells.<br>

* Kerf size<br>
<ul>For each cell, the pitch size and kerf size are defined along both column and row direction. The kerf size is the width of the kerf between two cells, which is filled with reflector material, so that the active area (fill fraction) is defined.</ul><br>

* Pack gap and module gap<br>
<ul>Pack gap/module gap are the gaps between two packs or two modules along u/v vector. This module allows defining different pack/module gap values for all the gaps.</ul><br>

* Module rotation around u vector and position offset along w vector<br><br>


All the modules can have a rotation around u vector, and a position offset along w vector (w vector is the orthogonal vector of u and v vector). With that we can define the “chiclet” detector.<br>

<p align="center" width=90%>
<img width=100% src="https://github.com/xcist/documentation/blob/master/images/CatSim_Manual_Figure_16.png"><br>
<b>Figure 16: Detector defined with Pack-Module structure</b>
</p>

<br>


The <code>cfg</code> variables are:<br>

```
% DEFINE PACK
cfg.col_size = 1.0915;		                    % Detector column size or x-pitch (mm)
cfg.row_size = 1.0915;			            % Detector row size or z-pitch (mm)
cfg.col_cast = 0.120;			            % Reflector thickness at column direction (mm)
cfg.row_cast = 0.120;			            % Reflector thickness at raw direction (mm)
cfg.cols_per_pack = 8;			            % Number of detector columns per pack
cfg.rows_per_pack = 16;			            % Number of detector rows per pack

% DEFINE MODULE
cfg.col_packs_per_mod = 2;		            % Number of column packs per module
cfg.row_packs_per_mod = 2;		            % Number of row packs per module
cfg.col_pack_gap = 0;			            % Inter-pack gap at column direction (mm)
cfg.row_pack_gap = 0.12;		            % Inter-pack gap at row direction (mm) 

% DEFINE DETECTOR
cfg.mods_per_det_x = 52;                            % Number of modules per detector along X axis
cfg.mods_per_det_z = 8;			            % Number of modules per detector along Z axis
cfg.mod_gap_u = 0.;			            % Inter-module gap at column direction (mm)
cfg.mod_gap_v = 0.1;			            % Inter-module gap at column direction (mm)
cfg.col_offset = -4.25;			            % In-plane detector offset (in mm)
cfg.mod_offset_w = zeros(1,cfg.mods_per_det_z);	    % module position offset along w vector
cfg.mod_rotation_u = ones(1,cfg.mods_per_det_z)*0;  % module rotation around u vector
cfg.mod_row_offset = zeros(1,cfg.mods_per_det_x);   % module position offset along row direction

```

# 22.	Anti-Scatter Grid
## 22.1	2D A-S-Grid Model
The A-S-Grid partially blocks the incoming X-ray, as shown in Figure 17. The blocking weight (i.e. the transmittance) is defined as:<br>
 
![](https://github.com/xcist/documentation/blob/master/images/CatSim%20Manual%20Section%2022.1%20Equation%201.PNG)

Suppose the grid materiel is powerful to block all the X-ray, i.e. the ideal case, the blocking weight will be:<br>

![](https://github.com/xcist/documentation/blob/master/images/CatSim%20Manual%20Section%2022.1%20Equation%202.PNG)<br>
 
<p align="center" width=100%>
<img width=50% src="https://github.com/xcist/documentation/blob/master/images/CatSim_Manual_Figure_17.png"><br>
<b>Figure 17: 2D A-S-Grid definition</b>
</p>


 


The <code>cfg</code> variables:<br>
 
```
cfg.callback_AntiScatterGrid = 'Grid_2D_Ideal';		% Build Anti-Scatter-Grid
cfg.ideal_grid_width_u = 0.1;				% grid width along u direction
cfg.ideal_grid_width_v = ones(1,16)*0.1;	 	% grid width along v direction
```
<br>

The grid width is of the grid in one module, and the width can be individual for each grid. Currently only the ideal model is available.<br>
<br>

# 23.	Sampling
See the <code>cfg</code> variable summary in section [36.12](#3612-oversampling-parameters).<br>

There are a number of variables that can be used to adjust sampling, in order to reduce simulation time by sacrificing precision, or increase precision at the expense of simulation time. These are:<br>

<table>

<tr>
<td><code>cfg.number_Ebins</code></td>
<td>number of energy bins used for the spectrum (1=monochromatic, empty=use the number of energy bins used in the source spectrum file)
</td>
</tr>

<tr>
<td><code>cfg.focal_oversample_x</code></td>
<td>number of samples in the x-direction for the focal spot.</td>
</tr>

<tr>
<td><code>cfg.focal_oversample_y</code></td>
<td>number of samples in the y-direction for the focal spot.</td>
</tr>

<tr>
<td><code>cgf.col_oversample</code></td>
<td>number of samples in the column-direction for the detector cells.</td>
</tr>

<tr>
<td><code>cfg.row_oversample</code></td>
<td>number of samples in the row-direction for the detector cells.</td>
</tr>

<tr>
<td><code>cfg.subviews_per_view</code></td>
<td>number of sub-samples for each view (at different rotation increments). <code>cfg.subviews_per_view=1</code> represents a pulsed X-ray source.
</td>
</tr>

</table>

<b>Note:</b> In order to take full advantage of the focal spot and detector models, and correctly model spatial resolution, appropriate oversampling must be utilized. The required sampling depends on a number of factors, including focal spot specification (size and distribution), system geometry, phantom specification (feature size and location within the FOV), and detector specification (cell size and crosstalk). As a starting point, if simulating a 50 µm wire, the following oversampling is suggested.<br>

```
cfg.focal_oversample_x = 10;   % vary in the range of 7-15 to evaluate
                               % dependency on this parameter.
cfg.focal_oversample_y = 1;
cgf.col_oversample = 30;       % vary in the range of 20-40 to evaluate
                               % dependency on this parameter.
cgf.col_oversample = 1;
cfg.subviews_per_view =  1;    % vary in the range of
                               %  1 for features at the center of the FOV,
                               % 10 for features at the edge of the FOV.
```
<br>

# 24.	Detection Process<br>

See the <code>cfg</code> variable summary in section [36.13](#3613-detection-process).<br>

The following variables specify the detector performance.<br>

## 24.1	Detection efficiency<br>

<table>

<tr>
<td><code>cfg.callback_detresponse</code></td>	
<td>callback for detector behavior.
</td>
</tr>

<tr>
<td><code>cfg.detector_prefilter</code></td>	
<td>series of materials and thicknesses to define pre-detector filtration.
</td>
</tr>

<tr>
<td><code>cfg.callback_dqe</code></td>	
<td>callback for DQE.
</td>
</tr>

<td><code>cfg.scintillator_material</code></td>	
<td>name of the scintillator material. Default: <code>cfg.scintillator_material = 'cesiumiodide';</code>
</td>
</tr>

<tr>
<td><code>cfg.scintillator_depth</code></td>	
<td>depth of the scintillator (mm). This impacts the detector efficiency. Use 1000 for 100% efficiency.</td>
</tr>

</table>

## 24.2	Noise<br>

## 24.3	Energy weighting<br>

## 24.4	Lag<br>

See the <code>cfg</code> variable summary in section [36.13.1](#36131-lag).<br>

<table>

<tr>
<td><code>cfg.callback_lag</code></td>
<td>computes lag. Default:<code>cfg.callback_lag='Detection_Lag';</code></td>
<tr>

<tr>
<td><code>cfg.lag_constant</code></td>	
<td>fraction of each view that is added to the next view due to lag, afterglow, or other memory effects. Use 0.0 to eliminate lag.
</td>
</tr>

<tr>
<td><code>cfg.lag_compute</code></td>	
<td>boolean that specifies whether or not to include lag in the simulations
</td>
</tr>

</table>

## 24.5	Optical crosstalk<br>
See the <code>cfg</code> variable summary in section [36.13.1](#36131-lag) and [36.13.2](#36132-crosstalk).

<table>
<tr>

<td><code>cfg.col_crosstalk_opt</code></td>	
<td>fraction of the signal that is detected as optical cross-talk in neighboring detector columns. For example 0.05 means that each channel receives 5% of the x-rays from each of its neighboring channels. No longer used.
<tr>

<td><code>cfg.row_crosstalk_opt</code></td>	
<td>fraction of the signal that is detected as optical cross-talk in neighboring detector rows.

</tr>

</table>

## 24.6	Accurate Detection Model<br>

We have developed a hybrid method that accurately models the X-ray detection process. It builds on the basic CatSim simulator. Figure 18 is an overview of the new sophisticated/hybrid model, over-and-above the basic CatSim. It includes a scintillator-based detector model with depth-dependent gain factors and incident-angle dependent effects coupled with a fast look-up-table (LUT) approach, together with a capability to model electronic and quantum noise. While the depth-dependent gain factors account for intra-pixel absorption and light transport, the incident-angle dependent effects model inter-pixel X-ray absorption, i.e., parallax effect. We describe the various components of detector modeling, in the following sub-sections.<br>

<p align="center" width=100%>
<img width=60% src="https://github.com/xcist/documentation/blob/master/images/CatSim_Manual_Figure_18.png"><br>
<b>Figure 18:  Overview of the hybrid-simulator model</b>
</p>

The callback is <code>'Detection_Accurate_1D'</code><br>

The <code>cfg</code> variables are<br>

``` 
cfg.detector_material = 'lumex';		                   % Detector conversion material
cfg.detector_depth = 2.8;			                   % Depth of the conversion layer (mm)
cfg.cast_material = 'cast';			                   % Cast reflector material
cfg.lce_filename = 'LCE_sample.txt';	                           % Filename of light collection efficiency table to use
cfg.detector_layers = 50;			                   % Number of conversion sublayers
cfg.detector_depth_step = cfg.detector_depth/cfg.detector_layers;  % Depth of conversion sublayer to calculate position-dependente absorption and gain
cfg.light_yield = 60;				                   % Conversion factor for absorbed x-ray energy to light photons, in photons/keV
cfg.callback_lce_table = 'LCE_Table_Get';	                   % Light collection efficiency table reader callback
cfg.pd_qe = 0.8;					           % Quantum efficiency of Si photodiodes
cfg.include_PXT = 0;				                   % include detection efficiency and parallax cross-talk

```
# 25.	DAS<br>

See the <code>cfg</code> variable summary in section [36.14](#3614-das).<br>

The following variables specify the DAS performance.<br>

<table>
<tr>
<td><code>cfg.callback_DAS</code></td>
<td>callback function for DAS.
</td>
</tr>

<tr>
<td><code>cfg.callback_DAS_air</code></td>
<td>callback function for DAS during air scans.
</td>
</tr>

<tr>
<td><code>cfg.callback_DAS_offset</code></td>
<td>callback function for DAS during offset scans.
</td>
</tr>

<tr>
<td><code>cfg.das_offset</code></td>
<td>offset for DAS.
</td>
</tr>

<tr>
<td><code>cfg.das_enoise</code></td>
<td>	sigma of the electronic noise (in number of electrons) ; 0 means no electronic noise.
</td>
</tr>

<tr>
<td><code>cfg.das_gain</code></td>
<td>number of electrons collected for each 1 keV X-ray detected.
</td>
</tr>

<tr>
<td><code>cfg.das_lsb</code></td>
<td>least significant bit. The DAS will quantize the output based on this number. Use 0 to eliminate quantization.
</td>
</tr>

<tr><td><code>cfg.das_minvalue</code></td>
<td>Minimum value to truncate the DAS output. Use 0 to enforce positive numbers. Use for example -1e12 to avoid truncation.
</td>
</tr>

</table>


# 26.	Prep<br>

See the <code>cfg</code> variable summary in section [36.15](#3615-prep).<br>

The following variables specify the prep process.<br>

<table>
<tr>

<td><code>cfg.callback_pre_log</code></td>
<td>specifies the names of the post-processing routines to be applied before the log-conversion step
</td>
</tr>

<tr>
<td><code>cfg.callback_log_conversion</code></td>
<td>specifies the routine to do the log-conversion
</td>
</tr>

<tr>
<td><code>cfg.callback_post_log</code></td>
<td>specifies the names of the post-processing routines to be applied after the log-conversion step
</td>
</tr>

</table>

# 27.	Reconstruction<br>

See the <code>cfg</code> variable summary in section [36.17](#3617-reconstruction).<br>

The following variables specify the reconstruction process.<br>

<table>

<tr>
<td><code>cfg.recon_fov</code></td>
<td>reconstruction field of view.
</td>
</tr>

<tr>
<td><code>cfg.recon_size</code></td>
<td>size of reconstructed image (default = 512x512).
</td>
</tr>

<tr>
<td><code>cfg.recon_planes</code></td>
<td>number of “slices” (XY planes) in the z dimension.
</td>
</tr>

<tr>
<td><code>cfg.recon_slice_thickness</code></td>
<td>thickness of a slice during reconstruction.
</td>
</tr>

<tr>
<td><code>cfg.recon_xcenter</code></td>
<td>center of reconstruction in x dimension.
</td>
</tr>

<tr>
<td><code>cfg.recon_ycenter</code></td>
<td>center of reconstruction in y dimension.
</td>
</tr>

<tr>
<td><code>cfg.recon_zcenter</code></td>
<td>center of reconstruction in z dimension.
</td>
</tr>

<tr>
<td><code>cfg.recon_filter</code></td>
<td>filter used during reconstruction.
</td>
</tr>

<tr>
<td><code>cfg.recon_type</code></td>
<td>type of reconstruction algorithm.
</td>
</tr>

<tr>
<td><code>cfg.recon_mu</code></td>
<td>linear attenuation coefficient used in the conversion to Hounsfield units.
</td>
</tr>

<tr>
<td><code>cfg.recon_unit</code></td>
<td>specifies the unit in which reconstructed images are output (HU, 1/cm).
</td>
</tr>

<tr>
<td><code>cfg.recon_hu_offset</code></td>
<td>specifies the offset applied after normalization (typically 0 or -1000).
</td>
</tr>

<tr>
<td><code>cfg.recon_fbp3d_write_intermediate_results</code></td>
<td>1 = save a slice after backprojecting each view, & write to file.
</td>
</tr>

<tr>
<td><code>cfg.recon_fbp3d_intermediate_result_slice_index</code></td>
<td>slice for which to save intermediate results (0 = middle slice).
</td>
</tr>

</tr>

</table>

# 28.	Reading and displaying results<br>

The easiest way to display a resulting reconstruction is to use the command<br>
```
cattv test1.cfg;
```
or
```
img=cattv('test1.cfg',0.1,0.3);
```
The <code>cattv</code> command will read the reconstructed volume from file and display the central slice. The first argument is the filename. The second and third arguments are optional and specify the limits of the window level interval to use for displaying (in the same units as the reconstructed image).<br>

The user can also manually read results from file, provided he knows the data size and type. <br>
For example,<br>
```
sino=rawread('myfilename.prep',[888,984],'float');
```

will read a floating point sinogram of size 888x984 from the file <code>myfilename.prep</code>. This can then be displayed using<br>
```
figure(1);
DisplayImage(sino,0.0,8.0);
```

where the second and third arguments again (optionally) specify the limits of the window level interval to use for displaying.<br>

Similarly,
```
img=rawread('myfilename.recon',[512,512],'float');
```

would read a floating point image of size 512x512 from the file <code>myfilename.recon</code>, which can be displayed for example with<br>
```
DisplayImage(img,0.18,0.22);
```

# 29.	Scatter convolution in CatSim simulations<br>

See the <code>cfg</code> variable summary in section [36.18](#3618-scatter).<br>

The routine to add scatter to the simulation is defined by <br>
```
cfg.callback_scatter = 'Scatter_ConvolutionModel';
```

If <code>cfg.callback_scatter</code> is empty (<code>[]</code>), no scatter will be simulated. <code>ScatterConvolutionModel</code> uses a simple sinogram-based scatter estimation and requires the following parameters :
```
cfg.scatter_level = 0.001;
cfg.scatter_smoothing = 10;
```

<code>cfg.scatter_level</code> is the scatter fraction relative to the airscan, i.e., scatter-to-air ratio (SAR), NOT scatter-to-primary ratio (SPR). Using 0.0 will eliminate scatter.<br>

SAR should be on the order of 0.001 or so. The reason it was not defined by SPR is that it was not completely obvious how to define the primary level.<br>

<code>cfg.grid_height</code> specifies the height of anti-scatter grid. This is only used for Monte Carlo reconstruction.

# 30.	CatScatter<br>

Besides the convolution-based scatter simulation above, CatSim also provides two more accurate scatter simulators: CatScatter and CatMC. CatScatter uses a hybrid method (semi-Monte Carlo, semi-deterministic) to simulate scatter; while CatMC is a pure Monte Carlo simulation (for both primary and scatter).<br>

We validated the CatScatter simulation by comparing to a full Monte Carlo method. Below we show a scatter profile for a 35 cm water phantom for a 40mm z-coverage for full Monte Carlo simulations (red dots) and CatSim CatScatter simulations (green solid line). The Monte Carlo simulation is very noisy since it simulates photon per photon. The CatSim CatScatter simulation not only eliminates the effect of noise but is also several orders of magnitude faster.
<br>

<p align="center" width=100%>
<img width=75% src="https://github.com/xcist/documentation/blob/master/images/CatSim_Manual_Figure_19.png"><br>
<b>Figure 19: CatScatter results</b>
</p>

# 31.	CatDose<br>

CatSim also includes a Monte Carlo dose simulation tool (CatDose), which is also based on voxelized objects. Below we show a dose map for a thorax region based on a real CT image (voxelized object).<br>

<p align="center" width=100%>
<img width=40% src="https://github.com/xcist/documentation/blob/master/images/CatSim_Manual_Figure_20.jpg"><br>
<b>Figure 20: Dose Map</b>
</p>


# 32.	Dose Reconstruction<br>

Dose Reconstruction is a new method for volumetrically reconstructing absorbed dose on a per-voxel basis, directly from the actual CT images.<br>

The interface of Dose Recon function is very similar as CatDose.<br>

The main function is <code>catdoserecon.m</code>:<br>
```
function [dosevol] = catdoserecon(configfilename, cfg, adjust, preadjust, silent)
```

The <code>cfg</code> variables are:
```
cfg.doserecon_n_voxel = cfg.recon_size;		  % size of the volume for dose recon
cfg.doserecon_xoffset = 0;			  % patient x offset from iso-center
cfg.doserecon_yoffset = 0; 			  % patient x offset from iso-center
cfg.doserecon_zoffset = 0; 			  % patient x offset from iso-center
cfg.doserecon_Mu_water = 0.2; 			  % effective Mu according to spectral cal
cfg.doserecon_Mu_bone = 0.75; 			  % effective Mu according to spectral cal
cfg.doserecon_do_convol = 0; 			  % do convolution or not (1/0)
cfg.doserecon_phantom_material = 'polyethylene';  % if phantom material is known ...
```

* How to use:<br>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;I. Generate the CT image. <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;II. Call <code>catdoserecon</code> function.<br>

For example, with catsim and catsimrecon:
```
catsim xxx.cfg;
catsimrecon xxx.cfg;
catdoserecon xxx.cfg;
```

# 33.	Spatial resolution validation<br>

We validated the spatial resolution modeling capability of CatSim by simulating and measuring a 50 micron diameter tungsten wire on a GE Lightspeed VCT geometry, and reconstructing using FBP with a standard reconstruction kernel. Below we show plots of the modulation transfer function obtained with the simulation and the measurement respectively. The MTF was computed based on a 50 micron tungsten wire reconstructed with FBP using a standard reconstruction filter. The solid and dashed lines represent the measurement results. The circles represent the simulation results. Visually, there is a perfect agreement between the simulations and the measurements. The 10% and 50% cutoff frequencies are identical to within 1%.<br>

<p align="center" width=100%>
<img width=50% src="https://github.com/xcist/documentation/blob/master/images/CatSim_Manual_Figure_21.png"><br>
<b>Figure 21: Spatial resolution</b>
</p>

# 34.	Variable kVp & mA simulation<br>

With this new feature in Release 6.0, CatSim can simulate a scan which has variable kVp and mA for each view. The user needs to define the kVp and mA values for each view. <br>
The <code>cfg</code> variables are:<br>
```
cfg.variable_kV_mA_sim = 1;			                             % flag, 1: on, others: off
cfg.Ebin_sampling_factor = 1;			                             % spectral oversampling, should be the same for all kVps
cfg.spectrum_base_filename = '../../VCT/spectrum/xspect_tar7_%d_filt.dat';
cfg.kV_profile = 120*ones(cfg.total_n_views,1);		                     % kVp for each view
cfg.mA_profile = cfg.mA*ones(cfg.total_n_views,1);	                     % mA for each view
```

# 35.	Duty Ratio mode and GSI<br>

This feature enables CatSim to simulate pulsing acquisition and GSI mode, i.e. the tube can switch between on/off or different  kVps in one view.<br>

<p align="center" width=100%>
<img width=25% src="https://github.com/xcist/documentation/blob/master/images/CatSim_Manual_Figure_22.png"><br>
<b>Figure 22: Duty Ratio Mode</b>
</p>

The main function is <code>catsim.m</code>.
The <code>cfg</code> variables for Duty Ratio mode are:
```
cfg.duty_ratio		% defines duty ratio
cfg.start_time		% it’s the original start time plus phase offset
```

<p align="center" width=100%>
<img width=50% src="https://github.com/xcist/documentation/blob/master/images/CatSim_Manual_Figure_23.png"><br>
<b>Figure 23: GSI Mode</b>
</p>

The main function of GSI is <code>catsimGSI.m</code>:
```
function [cfg] = catsimGSI(configfilename, cfg, adjust, preadjust, silent)
```

The <code>cfg</code> variables for GSI are:<br>
```
% Define duty cycles in a view
cfg.kVp_cycle_per_view = [100,120,90,80];        % kVp of each sub-phase in a view
cfg.mA_cycle_per_view = [100,500,100,300];	 % mA of each sub-phase in a view
cfg.duty_cycle_per_view = [0.1,1.2,0.2,0.9];	 % duty ratio of each sub-phase in a view
cfg.subphase_grouping = {[1,2,3],[4]};		 % group sub-phases into phases
cfg.convert_to_prep_per_phase = 0;		 % flag, 1: convert to prep for each phase, others: not
```

# 36.	Summary of cfg structure parameters<br>

In the following tables, <b>Severity Level (SL)</b> indicates how important it is to have a value specified in the configuration file. Some parameters are almost always set to the default value and it is therefore less troubling if these are left unspecified. Others are more important. CatSim takes the following actions when parameters with these severity levels are unspecified in the configuration file and a default value is used:<br>

<ul>
0 - Nothing is printed out since this parameter is rarely specified in the configuration file.<br>
1 - An informational (FYI) message is produced, since this value is typically set to the default value.<br>
2 - A warning message is produced, since this value is usually specified in the configuration file.<br>
3 - An error message is produced, since this value must be specified in the configuration file.
</ul>



## 36.1 Console output<br>
<b>See section [9.2](#92level-2-configuring-a-catsim-simulation)</b>

<code>
<table>
<tr><td><b>Variable name</b></td><td><b>Supported values</b></td><td><b>Default value</b></td><td><b>SL</b></td></tr>
<tr><td>cfg.verbose_default</td><td></td><td>0</td><td>0</td></tr>
<tr><td>cfg.verbose_main</td><td></td><td>cfg.verbose_default</td><td>0</td></tr>
<tr><td>cfg.verbose_loop</td><td></td><td>cfg.verbose_default</td><td>0</td></tr>
<tr><td>cfg.verbose_materials</td><td></td><td>cfg.verbose_default</td><td>0</td></tr>
<tr><td>cfg.verbose_source</td><td></td><td>cfg.verbose_default</td><td>0</td></tr>
<tr><td>cfg.verbose_spectrum</td><td></td><td>cfg.verbose_default</td><td>0</td></tr>
<tr><td>cfg.verbose_bowtie</td><td></td><td>cfg.verbose_default</td><td>0</td></tr>
<tr><td>cfg.verbose_filter</td><td></td><td>cfg.verbose_default</td><td>0</td></tr>
<tr><td>cfg.verbose_phantom</td><td></td><td>cfg.verbose_default</td><td>0</td></tr>
<tr><td>cfg.verbose_detector</td><td></td><td>cfg.verbose_default</td><td>0</td></tr>
<tr><td>cfg.verbose_gantry</td><td></td><td>cfg.verbose_default</td><td>0</td></tr>
<tr><td>cfg.verbose_projector</td><td></td><td>cfg.verbose_default</td><td>0</td></tr>
<tr><td>cfg.verbose_detection</td><td></td><td>cfg.verbose_default</td><td>0</td></tr>
<tr><td>cfg.verbose_recon</td><td></td><td>cfg.verbose_default</td><td>0</td></tr>
<tr><td>cfg.verbose_MC</td><td></td><td>cfg.verbose_default</td><td>0</td></tr>
<tr><td>cfg.verbose_dose</td><td></td><td>cfg.verbose_default</td><td>0</td></tr>
<tr><td>cfg.verbose_scatter</td><td></td><td>cfg.verbose_default</td><td>0</td></tr>

</table>

</code>


## 36.2	Simulation mode and name<br>
<b>See section [10](#10simulation-modes--output).</b>

<code>
<table>
<tr><td><b>Variable name</b></td><td><b>Supported values</b></td><td><b>Default value</b></td><td><b>SL</b></td></tr>
<tr><td>cfg.results_basename</td><td></td><td>'myfilename'</td><td>2</td></tr>
<tr><td>cfg.this_is_an_airscan</td><td></td><td>0</td><td>0</td></tr>
<tr><td>cfg.this_is_an_offsetscan</td><td></td><td>0</td><td>0</td></tr>
<tr><td>cfg.compute_airscan</td><td></td><td>1</td><td>1</td></tr>
<tr><td>cfg.compute_offsetscan</td><td></td><td>1</td><td>1</td></tr>
<tr><td>cfg.convert_to_prep</td><td></td><td>1</td><td>1</td></tr>
<tr><td>cfg.split_files_per_view</td><td></td><td>0</td><td>1</td></tr>


</table>

</code>



## 36.3 Projector<br>
<b>See section [11](#11projector).</b>

<code>
<table>
<tr><td><b>Variable name</b></td><td><b>Supported values</b></td><td><b>Default value</b></td><td><b>SL</b></td></tr>
<tr><td>cfg.callback_projector</td>
<td>'C_Projector_Analytic'
'C_Projector_NCAT'
'C_Projector_Polygon'
'C_Projector_Voxelized'</td><td>'C_Projector_Analytic’</td><td>1</td></tr>

<tr><td>cfg.callback_setMaterial</td><td>'C_Materials_Analytic_Set'
'C_Materials_NCAT_Set'
'C_Materials_Polygonal_Set'
'C_Materials_Voxelized_Set'</td>

<td>if cfg.callback_projector=='C_Projector_Analytic'
&nbsp;&nbsp;&nbsp;&nbsp;'C_Materials_Analytic_Set'
if cfg.callback_projector=='C_Projector_NCAT'
&nbsp;&nbsp;&nbsp;&nbsp;'C_Materials_NCAT_Set'
if cfg.callback_projector=='C_Projector_Polygon'
&nbsp;&nbsp;&nbsp;&nbsp;'C_Materials_Polygonal_Set'
if cfg.callback_projector=='C_Projector_Voxelized'
&nbsp;&nbsp;&nbsp;&nbsp;'C_Materials_Voxelized_Set'</td><td>0</td></tr>

<tr><td>cfg.callback_setSource</td>
<td>'C_Source_Analytic_Set'
'C_Source_NCAT'
'C_Source_Voxelized'</td>
<td>if cfg.callback_projector=='C_Projector_Analytic
&nbsp;&nbsp;&nbsp;&nbsp;'C_Source_Analytic_Set'
if cfg.callback_projector=='C_Projector_NCAT'
|| cfg.callback_projector=='C_Projector_Polygon'
&nbsp;&nbsp;&nbsp;&nbsp;'C_Source_NCAT_Set'
if cfg.callback_projector=='C_Projector_Voxelized'
&nbsp;&nbsp;&nbsp;&nbsp;'C_Source_Voxelized_Set'</td><td>0</td></tr>

<tr><td>cfg.callback_setDetector</td>
<td>'C_Detector Analytic_Set'
'C_Detector_NCAT_Set'
'C_Detector_Voxelized_Set '</td>
<td>if cfg.callback_projector=='C_Projector_Analytic'
&nbsp;&nbsp;&nbsp;&nbsp;'C_Detector_Voxelized_Set'
if cfg.callback_projector=='C_Projector_NCAT'
|| cfg.callback_projector=='C_Projector_Polygon'
&nbsp;&nbsp;&nbsp;&nbsp;'C_Detector_NCAT_Set' 
if cfg.callback_projector=='C_Projector_Voxelized'
&nbsp;&nbsp;&nbsp;&nbsp;'C_Detector_Voxelized_Set'</td><td>0</td></tr>

<tr><td>cfg.n_threads</td><td></td><td>1</td><td>2</td></tr>
<tr><td>cfg.detector_bounding_box_strategy</td><td></td><td>2</td><td>1</td></tr>
<tr><td>cfg. enough_memory_for_voxelized_phantom</td><td>logical</td><td>1</td><td>1</td></tr>

</table>

</code>


## 36.4 Geometry and Detector
<b>See sections [7.2](#72coordinate-system), [12](#12gantry-geometry) and [21](#21detector-and-detector-modules).</b>

<code>
<table>
<tr><td><b>Variable name</b></td><td><b>Supported values</b></td><td><b>Default value</b></td><td><b>SL</b></td></tr>
<tr><td>cfg.sid</td><td></td><td>541</td><td>2</td></tr>

<tr><td>cfg.sdd</td>
<td></td><td>if isfield(cfg,'did')
&nbsp;&nbsp;&nbsp;&nbsp;cfg.sid+cfg.did
else
&nbsp;&nbsp;&nbsp;&nbsp;949</td>
<td>2</td></tr>

<tr><td>cfg.did</td><td></td><td>cfg.sdd-cfg.sid</td><td>2</td></tr>
<tr><td>cfg.callback_detector</td><td></td><td>'Detector_ThirdgenCurved'</td><td>2</td></tr>
<tr><td>cfg.cols_per_mod</td><td></td><td>16</td><td>2</td></tr>
<tr><td>cfg.rows_per_mod</td><td></td><td>1</td><td>2</td></tr>
<tr><td>cfg.col_offset</td><td></td><td>0</td><td>2</td></tr>
<tr><td>cfg.row_offset</td><td></td><td>0</td><td>1</td></tr>
<tr><td>cfg.col_size</td><td></td><td>1.0239</td><td>2</td></tr>
<tr><td>cfg.row_size</td><td></td><td>1.0915</td><td>2</td></tr>
<tr><td>cfg.col_fillfraction</td><td></td><td>1</td><td>2</td></tr>
<tr><td>cfg.row_fillfraction</td><td></td><td>1</td><td>2</td></tr>
<tr><td>cfg.row_count</td><td></td><td>cfg.rows_per_mod</td><td>1</td></tr>
<tr><td>cfg.col_count</td><td></td><td>888</td><td>2</td></tr>
<tr><td>cfg.col_center</td><td></td><td>(1+cfg.col_count)/2.0-cfg.col_offset</td><td>0</td></tr>
<tr><td>cfg.row_center</td><td></td><td>(1+cfg.row_count)/2.0-cfg.row_offset</td><td>0</td></tr>
<tr><td>cfg.total_n_cells</td><td></td><td>cfg.col_count*cfg.row_count</td><td>0</td></tr>

</table>

</code>

## 36.5 Scan protocol
<b>See section [13](#13scan-protocol).</b>

<code>
<table>
<tr><td><b>Variable name</b></td><td><b>Supported values</b></td><td><b>Default value</b></td><td><b>SL</b></td></tr>
<tr><td>cfg.callback_gantry</td><td></td><td>'Gantry_Helical'</td><td>1</td></tr>
<tr><td>cfg.views_per_rotation</td><td></td><td>984</td><td>2</td></tr>
<tr><td>cfg.mA</td><td></td><td>500</td><td>2</td></tr>
<tr><td>cfg.disable_xray_noise</td><td>logical</td><td>0</td><td>1</td></tr>
<tr><td>cfg.seed</td><td></td><td>[ ]</td><td>1</td></tr>
<tr><td>cfg.callback_mA_modulation</td><td></td><td>[ ]</td><td>1</td></tr>
<tr><td>cfg.mA_modulation</td><td></td><td>0</td><td>1</td></tr>
<tr><td>cfg.rotation_period</td><td></td><td>0.35</td><td>2</td></tr>
<tr><td>cfg.start_time</td><td></td><td>0</td><td>1</td></tr>
<tr><td>cfg.start_z</td><td></td><td>0</td><td>2</td></tr>
<tr><td>cfg.table_speed</td><td></td><td>0</td><td>2</td></tr>
<tr><td>cfg.total_n_views</td><td></td>
<td>if isfield(cfg,'n_rotations')
cfg.n_rotations*cfg.views_per_rotation
else
cfg.views_per_rotation
</td><td>2</td></tr>
<tr><td>cfg.n_rotations</td><td></td><td>cfg.total_n_views/float(cfg.views_per_rotation)</td><td>2</td></tr>
<tr><td>cfg.tilt_angle</td><td></td><td>0</td><td>1</td></tr>
<tr><td>cfg.start_angle</td><td></td><td>0</td><td>1</td></tr>
<tr><td>cfg.rotation_direction</td><td>1, -1</td><td>1</td><td>1</td></tr>
<tr><td>cfg.start_view</td><td></td><td>1</td><td>1</td></tr>
<tr><td>cfg.stop_view</td><td></td><td>cfg.total_n_views</td><td>1</td></tr>
<tr><td>cfg.start_view</td><td></td><td>max([cfg.start_view,1])</td><td></td></tr>
<tr><td>cfg.stop_view</td><td></td><td>min([cfg.stop_view,cfg.total_n_views]</td><td></td></tr>
<tr><td>cfg.airscan_total_n_views</td><td></td><td>1</td><td>1</td></tr>
<tr><td>cfg.offsetscan_total_n_views</td><td></td><td>1</td><td>1</td></tr>
<tr><td>cfg.continue_incomplete_simulation</td><td>logical</td><td>0</td><td>0</td></tr>
<tr><td>prepfile</td><td></td><td>if (cfg.continue_incomplete_simulation)<br>[cfg.results_basename,'.prep']</td><td></td></tr>


</table>

</code>


## 36.6 Source & focal spot dimensions
<b>See section [14](#14x-ray-source-and-focal-spot).</b>

<code>
<table>
<tr><td><b>Variable name</b></td><td><b>Supported values</b></td><td><b>Default value</b></td><td><b>SL</b></td></tr>
<tr><td>cfg.callback_source</td>
<td>'Source_Uniform'
'Source_Gaussian'
'Source_Performix'</td><td>'Source_Uniform'</td><td>2</td></tr>


<tr><td>cfg.target_angle</td><td></td><td>7</td><td>2</td></tr>
<tr><td>cfg.fs_width</td><td></td><td>1</td><td>2</td></tr>
<tr><td>cfg.fs_thermal_length</td><td></td>
<td>if isfield(cfg,'fs_length')
&nbsp;&nbsp;&nbsp;&nbsp;abs(-cfg.fs_length/sin(cfg.target_angle*pi/180)
else
&nbsp;&nbsp;&nbsp;&nbsp;8</td><td>2</td></tr>



<tr><td>cfg.fs_length</td><td></td><td>cfg.fs_thermal_length*sin(cfg.target_angle*pi/180)</td><td>2</td></tr>
<tr><td>cfg.recompute_source</td><td>logical</td><td>0</td><td>1</td></tr>


</table>

</code>





## 36.7 Spectrum
<b>See section [15](#15spectrum).</b>

<code>
<table>
<tr><td><b>Variable name</b></td><td><b>Supported values</b></td><td><b>Default value</b></td><td><b>SL</b></td></tr>
<tr><td>cfg.callback_spectrum</td><td></td><td>'Spectrum'</td><td>1</td></tr>
<tr><td>cfg.spectrum_filename</td><td></td><td>'xspect_tar7_120_filt.dat'</td><td>3</td></tr>
<tr><td>cfg.number_Ebins</td><td></td><td>[ ]</td><td>2</td></tr>
<tr><td>cfg.spectrum_scale_mm</td><td>logical</td><td>0</td><td>1</td></tr>
<tr><td>cfg.spectrum_scale_mA</td><td>logical</td><td>1</td><td>1</td></tr>
<tr><td>cfg.spectrum_scale_correction_factor</td><td></td><td>1</td><td>1</td></tr>
<tr><td>cfg.recompute_spectrum</td><td>logical</td><td>0</td><td>1</td></tr>


</table>

</code>



## 36.8 Bowtie
<b>See section [16](#16bowtie-and-flat-filters).</b>
<code>
<table>
<tr><td><b>Variable name</b></td><td><b>Supported values</b></td><td><b>Default value</b></td><td><b>SL</b></td></tr>
<tr><td>cfg.callback_bowtie</td><td></td><td>'Bowtie'</td><td>1</td></tr>
<tr><td>cfg.bowtie_filename</td><td></td><td>'VCTair.txt'</td><td>3</td></tr>
<tr><td>cfg.recompute_bowtie</td><td>logical</td><td>0</td><td>1</td></tr>


</table>

</code>



## 36.9 Filtration
<b>See section [16](#16bowtie-and-flat-filters).</b>

<code>
<table>
<tr><td><b>Variable name</b></td><td><b>Supported values</b></td><td><b>Default value</b></td><td><b>SL</b></td></tr>
<tr><td>cfg.callback_filtration</td><td></td><td>'Filter_Flat'</td><td>1</td></tr>
<tr><td>cfg.flat_filters</td><td></td><td>{ }</td><td>1</td></tr>
<tr><td>cfg.cosineweight4filter</td><td></td><td>1</td><td>1</td></tr>
<tr><td>cfg.recompute_filtration</td><td>logical</td><td>0</td><td>1</td></tr>

</table>

</code>

## 36.10 Detector flux
<b>See section TBD.</b>

<code>
<table>
<tr><td><b>Variable name</b></td><td><b>Supported values</b></td><td><b>Default value</b></td><td><b>SL</b></td></tr>
<tr><td>cfg.callback_flux</td><td></td><td>'Detection_Flux'</td><td>1</td></tr>
<tr><td>cfg.recompute_detector_flux</td><td>logical</td><td>0</td><td>1</td></tr>


</table>

</code>

## 36.11 Input phantom and scale
<b>See section [18](#18phantom).</b>

<code>
<table>
<tr><td><b>Variable name</b></td><td><b>Supported values</b></td><td><b>Default value</b></td><td><b>SL</b></td>
<tr><td>cfg.callback_getphantom</td>
<td>'Phantom_Analytic'
'Phantom_NCAT'
'Phantom_Voxelized'</td>
<td>if cfg.callback_projector=='C_Projector_Analytic' 
|| cfg.callback_projector=='C_Projector_Polygon'
&nbsp;&nbsp;&nbsp;&nbsp;'Phantom_Analytic'
if cfg.callback_projector=='C_Projector_NCAT'
&nbsp;&nbsp;&nbsp;&nbsp;'Phantom_NCAT'
if cfg.callback_projector=='C_Projector_Voxelized'
&nbsp;&nbsp;&nbsp;&nbsp;'Phantom_Voxelized'</td><td>0</td></tr>

<tr><td>cfg.phantom_filename</td><td></td><td>'my_phantom.ppm'</td><td>3</td></tr>
<tr><td>cfg.phantom_scale</td><td></td><td>1</td><td>2</td></tr>
<tr><td>cfg.ncat_tolerances_tol1</td><td></td><td>0.001</td><td>1</td></tr>
<tr><td>cfg.ncat_tolerances_tol2</td><td></td><td>0.0001</td><td>1</td></tr>
<tr><td>cfg.ncat_tolerances_pad</td><td></td><td>0.02</td><td>1</td></tr>
<tr><td>cfg.dynamic_phantom</td><td>logical</td><td>0</td><td>1</td></tr>
<tr><td>cfg.phantom_filename_template</td><td></td><td>cfg.phantom_filename</td><td></td></tr>
<tr><td>cfg.phase_length</td><td></td><td>[1,1,1,1]</td><td>2</td></tr>
<tr><td>cfg.num_phases</td><td></td><td>length(cfg.phase_length)</td><td></td></tr>
<tr><td>cfg.current_phase</td><td></td><td>0</td><td></td></tr>


</table>

</code>

## 36.12 Oversampling parameters
<b>See section [23](#23sampling).

<code>
<table>
<tr><td><b>Variable name</b></td><td><b>Supported values</b></td><td><b>Default value</b></td><td><b>SL</b></td></tr>
<tr><td>cfg.focal_oversample_x</td><td></td><td>1</td><td>2</td></tr>
<tr><td>cfg.focal_oversample_y</td><td></td><td>1</td><td>2</td></tr>
<tr><td>cfg.col_oversample</td><td></td><td>1</td><td>2</td></tr>
<tr><td>cfg.row_oversample</td><td></td><td>1</td><td>2</td></tr>
<tr><td>cfg.subviews_per_view</td><td></td><td>1</td><td>2</td></tr>


</table>

</code>

## 36.13 Detection process
<b>See section [24](#24detection-process).</b>

<code>
<table>
<tr><td><b>Variable name</b></td><td><b>Supported values</b></td><td><b>Default value</b></td><td><b>SL</b></td></tr>
<tr><td>cfg.callback_detection</td><td></td><td>'Detection'</td><td>1</td></tr>
<tr><td>cfg.detector_prefilter</td><td></td><td>{ }</td><td>1</td></tr>
<tr><td>cfg.detector_material</td><td></td><td>'cesiumiodide'</td><td>1</td></tr>
<tr><td>cfg.detector_depth</td><td></td><td>1000</td><td>1</td></tr>
<tr><td>cfg.energy_weighting</td><td></td><td>1</td><td>1</td></tr>


</table>

</code>


### 36.13.1 Lag
<b>See section [24.4](#244lag) and [24.5](#245optical-crosstalk). </b>

<code>
<table>
<tr><td><b>Variable name</b></td><td><b>Supported values</b></td><td><b>Default value</b></td><td><b>SL</b></td></tr>
<tr><td>cfg.callback_lag</td><td></td><td>[ ]</td><td>2</td></tr>

</table>

</code>

### 36.13.2 Crosstalk
<b>See section [21](#21detector-and-detector-modules) and [24.5](#245optical-crosstalk).</b>

<code>
<table>
<tr><td><b>Variable name</b></td><td><b>Supported values</b></td><td><b>Default value</b></td><td><b>SL</b></td></tr>
<tr><td>cfg.col_crosstalk</td><td></td><td>0</td><td>2</td></tr>
<tr><td>cfg.row_crosstalk</td><td></td><td>0</td><td>2</td></tr>
<tr><td>cfg.callback_crosstalk_opt</td><td></td><td>[ ]</td><td>2</td></tr>
<tr><td>cfg.col_crosstalk_opt</td><td></td><td>if ~isempty(cfg.callback_crosstalk_opt) 0.0</td><td>2</td></tr>
<tr><td>cfg.row_crosstalk_opt</td><td></td><td>if ~isempty(cfg.callback_crosstalk_opt) 0.0</td><td>2</td></tr>


</table>

</code>


## 36.14 DAS
<b>See section [25](#25das).</b>

<code>
<table>
<tr><td><b>Variable name</b></td><td><b>Supported values</b></td><td><b>Default value</b></td><td><b>SL</b></td></tr>
<tr><td>cfg.callback_DAS</td><td></td><td>'Detection_DAS'</td><td>1</td></tr>
<tr><td>cfg.callback_DAS_air</td><td></td><td>cfg.callback_DAS</td><td>1</td></tr>
<tr><td>cfg.callback_DAS_offset</td><td></td><td>cfg.callback_DAS</td><td>1</td></tr>
<tr><td>cfg.das_offset</td><td></td><td>0</td><td>1</td></tr>
<tr><td>cfg.das_gain</td><td></td><td>17.3691</td><td>2</td></tr>
<tr><td>cfg.das_enoise</td><td></td><td>0</td><td>2</td></tr>
<tr><td>cfg.das_lsb</td><td></td><td>0</td><td>1</td></tr>
<tr><td>cfg.das_minvalue</td><td></td><td>0</td><td>1</td></tr>

</table>

</code>

## 36.15 Prep
<b>See section [26](#26prep).</b>

<code>
<table>
<tr><td><b>Variable name</b></td><td><b>Supported values</b></td><td><b>Default value</b></td><td><b>SL</b></td></tr>
<tr><td>cfg.callback_pre_log</td><td></td><td>{ }</td><td>1</td></tr>
<tr><td>cfg.callback_log_conversion</td><td></td><td>'Prep_LogConversion'</td><td>1</td></tr>
<tr><td>cfg.callback_post_log</td><td></td><td>{ }</td><td>1</td></tr>
<tr><td>cfg.EffectiveMu</td><td></td>
<td>if any(
&nbsp;&nbsp;&nbsp;&nbsp;strcmp('WaterBHCCorrect',cfg.callback_post_log))
&nbsp;&nbsp;&nbsp;&nbsp;0.2</td>
<td>3</td></tr>

</table>

</code>


## 36.16 Output
<b>See section TBD.</b>

<code>
<table>
<tr><td><b>Variable name</b></td><td><b>Supported values</b></td><td><b>Default value</b></td><td><b>SL</b></td></tr>
<tr><td>cfg.callback_output</td><td></td><td>'WriteRawView'</td><td>1</td></tr>

</table>

</code>


## 36.17 Reconstruction
<b>See section [27](#27reconstruction).</b>

<code>
<table>
<tr><td><b>Variable name</b></td><td><b>Supported values</b></td><td><b>Default value</b></td><td><b>SL</b></td></tr>
<tr><td>cfg.recon_fov</td><td></td><td>300</td><td>1</td></tr>
<tr><td>cfg.recon_size</td><td></td><td>512</td><td>1</td></tr>
<tr><td>cfg.recon_planes</td><td></td><td>1</td><td>1</td></tr>
<tr><td>cfg.recon_slice_thickness</td><td></td><td>1</td><td>1</td></tr>
<tr><td>cfg.recon_xcenter</td><td></td><td>0</td><td>1</td></tr>
<tr><td>cfg.recon_ycenter</td><td></td><td>0</td><td>1</td></tr>
<tr><td>cfg.recon_zcenter</td><td></td><td>0</td><td>1</td></tr>
<tr><td>cfg.recon_type</td>
<td>'fbp2d'
'fbp3d'</td>
<td>if (cfg.row_count>1)
&nbsp;&nbsp;&nbsp;&nbsp;'fbp3d'
else
&nbsp;&nbsp;&nbsp;&nbsp;'fbp2d'</td>
<td>1</td></tr>

<tr><td>cfg.recon_filter</td><td></td><td>'ideal'</td><td>1</td></tr>
<tr><td>cfg.recon_unit</td><td></td><td>'mm'</td><td>1</td></tr>
<tr><td>cfg.recon_mu</td><td></td><td>0.2</td><td>1</td></tr>
<tr><td>cfg.recon_ext</td><td></td><td>''</td><td>0</td></tr>
<tr><td>cfg. recon_hu_offset</td><td></td><td>0</td><td>0</td></tr>
<tr><td>cfg. recon_fbp3d_write_intermediate_results</td><td>logical</td><td>0</td><td>0</td></tr>
<tr><td>cfg. recon_fbp3d_intermediate_result_slice_index</td><td></td><td>0</td><td>0</td></tr>


</table>

</code>

## 36.18 Scatter
<b>See section [29](#29scatter-convolution-in-catsim-simulations).</b>

<code>
<table>
<tr><td><b>Variable name</b></td><td><b>Supported values</b></td><td><b>Default value</b></td><td><b>SL</b></td></tr>
<tr><td>cfg.callback_scatter</td><td></td><td>[ ]</td><td>1</td></tr>
<tr><td>cfg.scatter_level</td><td></td><td>if ~isempty(cfg.callback_scatter)
&nbsp;&nbsp;&nbsp;&nbsp;0</td><td>2</td></tr>

<tr><td>cfg.scatter_smoothing</td><td></td><td>if ~isempty(cfg.callback_scatter)
&nbsp;&nbsp;&nbsp;&nbsp;20</td><td>2</td></tr>

<tr><td>cfg.grid_height</td><td></td><td>if isset('catdose_or_catscatter')
&nbsp;&nbsp;&nbsp;&nbsp;0</td><td>2</td></tr>

<tr><td>cfg.phantom_samples_xy</td><td></td><td>if isset('catdose_or_catscatter')
&nbsp;&nbsp;&nbsp;&nbsp;270</td><td>2</td></tr>

<tr><td>cfg.phantom_samples_z</td><td></td><td>if isset('catdose_or_catscatter')
&nbsp;&nbsp;&nbsp;&nbsp;20</td><td>2</td></tr>

<tr><td>cfg.phantom_samples_voxelsize</td><td></td><td>if isset('catdose_or_catscatter')
&nbsp;&nbsp;&nbsp;&nbsp;2</td><td>2</td></tr>

<tr><td>cfg.scatter_event_count</td><td></td><td>if isset('catdose_or_catscatter')
&nbsp;&nbsp;&nbsp;&nbsp;10000</td><td>2</td></tr>

<tr><td>cfg.scatter_decimation_detector_columns</td><td></td><td>if isset('catdose_or_catscatter')
&nbsp;&nbsp;&nbsp;&nbsp;20</td><td>2</td></tr>

<tr><td>cfg.scatter_decimation_detector_rows</td><td></td><td>if isset('catdose_or_catscatter')
&nbsp;&nbsp;&nbsp;&nbsp;20</td><td>2</td></tr>

<tr><td>cfg.scatter_decimation_viewangles</td><td></td><td>if isset('catdose_or_catscatter')
&nbsp;&nbsp;&nbsp;&nbsp;20</td><td>2</td></tr>

<tr><td>cfg.collimator_type</td><td></td><td>if isset('catdose_or_catscatter')
&nbsp;&nbsp;&nbsp;&nbsp;1</td><td>1</td></tr>

<tr><td>cfg.dose_decimation_viewangles</td><td></td><td>if isset('catdose_or_catscatter')
&nbsp;&nbsp;&nbsp;&nbsp;50</td><td>2</td></tr>

<tr><td>cfg.dose_event_count_per_view</td><td></td><td>if isset('catdose_or_catscatter')
&nbsp;&nbsp;&nbsp;&nbsp;100000</td><td>2</td></tr>

</table>

</code>

## 36.19 CatVoxel
<b>See section [19](#19catvoxel).</b>

<code>
<table>
<tr><td><b>Variable name</b></td><td><b>Supported values</b></td><td><b>Default value</b></td><td><b>SL</b></td></tr>
<tr><td>cfg.material_volumes</td><td>logical</td><td>0</td><td>1</td></tr>
<tr><td>cfg.make_img_kv</td><td></td><td>70</td><td>1</td></tr>
<tr><td>cfg.vol_os</td><td></td><td>11</td><td>1</td></tr>
<tr><td>cfg.write_vp</td><td>logical</td><td>1</td><td>1</td></tr>

</table>

</code>


# 37.	Unit test framework<br>

## 37.1	Subdirectories structure<br>

CatSim unit test utility consists of 3 subdirectories:<br>

<catsim_base>/mfiles/test_util – contains unittest framework .m files<br>
<catsim_base>/mfiles/unittest – contains user defined test .m files<br>
<catsim_base>/mfiles/test_data – contains input and output data for the tests. This subdirectory should be current when running tests<br>

## 37.2	How to run<br>

From <code><catsim_base>/mfiles/test_data:</code><br>

<code>run_tests('test_list_file');<br>
test_list_file</code> is the text file contains list of the tests to be executed<br>

Lines with test description looks like:<br>
<code>"alg_name" "Alg_input.mat" "Alg_expected_output.mat"</code><br>

•	alg_name – name of tested function<br>
•	Alg_input.mat – file with function inputs<br>
•	Alg_expected_output.mat – file with expected function outputs and comparison parameters<br>

Lines that started with <code>%</code> are the comment<br>

Example:<br>
```
%detection simple case: no noise, no afterglow, no crosstalk, no prefilter
"DetectionDefault" "Alg_in_DetectionDefault.mat" "Alg_out_DetectionDefault.mat"

% source structure test: 2 samples in x direction, 1 sample in y direction
"SourceUniform" "Alg_in_SourceUniform.mat" "Alg_out_SourceUniform.mat"
```

## 37.3	Algorithm Input<br>
<code>Alg_input.mat</code>  is a file with algorithm input parameters<br>

All inputs should be prepared by user and then input file can be created by following command:<br>
```
create_and_save_alg_input(’alg_name’, param1, param2, ...);
```

File <code>Alg_in_alg_name.mat</code> will be created.<br>

## 37.4	Algorithm Output<br>
<code>Alg_expacted_output.mat</code>  is a file with algorithm expected output and comparision parameters<br>

All outputs should be prepared by user and then input file can be created by following command:<br>
```
create_and_save_alg_output(’alg_name’, ...
	cmp_flag, ...     % a flag how to compare output pair
	cmp_tol, ...      % tolerance
	cmp_region, ...   % limits for numeric output to be in
	cmp_sgn, ...      % close/open sections as range
	cmp_func, ...     % function handle for user defined comparison
	out_err_flg, ...  % flag for expected error from the algorithm
	out_err_msg, ...  % the algorithm crash error message
	expOutput1, expOutput2, ...);
```
File <code>Alg_out_alg_name.mat</code> will be created.



## 37.5	Comparison parameters<br>

<code>cmp_flag</code>   - explains how to compare the expected output to the actual output of the algorithm. The following comparison options are allowed:<br>


0 – Exact comparison.<br>
1 – Default tolerance (5%) between the expected output and the real one; applied only to numeric output.<br>
2 – Specified in <code>cmp_tol</code> tolerance (in %) between the expected output and the real one; applied only to numeric output.<br>
3 – Output should be inside a limits specified in <code>cmp_region</code> and <code>cmp_sgn</code> parameters; applied only to numeric output.<br>
4 – The output is unknown. Test only that the algorithm doesn't crash.<br>
5 – The user defines the function with which the outputs should be compared. In this case, a function handle should be supplied in the field <code>cmp_func</code>.<br>

If <code>cmp_flag</code> is 0, 1, or 2 at least one expected output should be supplied<br>

<code>cmp_tol</code> - tolerance (in %) between the expected output and the real one. Is used only in case of <code>cmp_flag</code> is 2<br>
<code>cmp_region</code> – limits (min and max value) for algorithm output in case of <code>cmp_flag</code> is 3.<br>
<code>cmp_sgn</code> – type of comparison between algorithm output and limits:<br>

1 – min_limit < out_value < max_limit<br>
2 – min_limit <= out_value < max_limit<br>
3 – min_limit < out_value <= max_limit<br>
4 – min_limit <= out_value <= max_limit<br>

For example, if you think the output should be positive, <br>
set <code>cmp_region = [0, inf]; cmp_sgn = 1;</code><br>
For non-negative set <code>cmp_sgn = 2;</code><br>

<code>cmp_func</code> – handle of user defined comparison function (in case of  <code>cmp_flag</code> is 5). Function should return 1 on success and 0  on failure.
<code>out_err_flag</code> – if it is set to 1 expected failure of algorithm (for  example for error handling test). In normal cases should be 	set to 0.
<code>out_err_msg</code> – should be supplied in case of <code>out_err_flag</code> is set to  1. Should contain  a single string as the expected output  error. The string in "out_err_msg" will NOT be compared to the actual error received but both will be written to the log file.


## 37.6	Test results<br>

Unittest utility creates two files with test results:<br>

* <code>log_results.txt</code> - contains results for each test in the following form:
	PASS/FAIL      Algorithm_name
* <code>log_details.txt</code> - contains detailed information about each test:

     * Name of the algorithm<br>
     * Each input type and size<br>
     * Type of comparison<br>
     * Number of expected outputs<br>
     * Results of comparison for each output<br>
     * Final test result (Success or Failure)<br>

# 38. References<br>
[1] B. De Man, S. Basu, N. Chandra, B. Dunham, P. Edic, M. Iatrou, S. McOlash, P. Sainath, C. Shaughnessy, B. Tower, E. Williams, CATSIM : a new Computer Assisted Tomography SIMulation environment, SPIE, 2007, San Diego, CA.



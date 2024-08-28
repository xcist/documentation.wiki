# Define a simulation experiment


The simulation is defined in a Python script, which is the primary input to CatSim, whether running the executable or running from within Python.
Sample scripts are included in the release; users can revise to create their own.
We recommend to use filename Sim_name.py for all simulation experiments.
The script should contain the following elements.

**Step 1:** Define simulation parameters in configuration files in the cfg folder.

**Step 2:** Initialize the simulation class and assign it the right configuration names. _For example,_

```
ct = xc.CatSim("Phantom_Sample", "Scanner_Samplegeneric", "Protocol_Sampleaxial")
```

**Step 3:** Choose a name for the simulation experiment, which will be used to write the results

```
ct.resultsName = "test"
```
**Step 4:** _If desired,_ over-ride selected predefined parameters directly from within the script. _For example,_

```
ct.protocol.mA = 200
ct.protocol.enableQuantumNoise = 1
```

**Step 5:** Run the desired scans

```
ct.run_all()
```

# Simulation modes & output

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

# Running XCIST from the python command line

# Running the Windows executable


After downloading the .zip file, un-zip it to a folder of your choice (e.g. I put it directly in C:). Please rename the top-level extracted folder to simply CatSim (it might be named main-master, or main-master (1), or the like). 

Browse to that folder, browse to the EXE subdirectory, and double-click on catsim.exe. This should open a command window and run an example simulation. However, if an error occurs, the command window might automatically close. And even when successful, the command window will close when complete.

Therefore, it's preferable to first open a command window, then run the executable.
1. Type "command" into Windows search, then pin "Command prompt" to your Start menu and/or Taskbar, as you prefer.
1. Click the "Command prompt" icon to open a command window.
1. Change directory to the path for the Windows executable (example below).
1. Type "catsim" (the filename of the executable).
1. There will be a pause for several seconds as the code initializes, then the simulation should run (example output below).
1. If you receive a warning message about "The MATPLOTLIBDATA environment variable...", it can safely be ignored.
1. When the simulation is complete, a plot should open.
1. Close the plot, and press a key when prompted. After several seconds (while the executable cleans up and closes), you should get a command prompt.

Example:

>Note that your command prompt, to the left of the '>', will be different from mine, shown in this example.
>Also, the path to the executable (to the right of the '>' in the first line), depends on where you unzipped the executable code that you downloaded.

    C:\Users\200003237>cd C:\Catsim\main-master\EXE

    C:\Catsim\main-master\EXE>catsim
    Airscan
    Loading GEANT4/EDLP97 cross section database...compton..rayleigh..photo..scatter..form..done
    Scan sim time: 4.5 s
    Offset scan
    Scan sim time: 0.3 s
    Phantom scan
    in C> Preparing to allocate memory for material volume data...
    in C> Allocated memory for image volume for material  1
    in C> Copying data for material  1 into C memory...in C>  done.
    in C> Allocated memory for image volume for material  2
    in C> Copying data for material  2 into C memory...in C>  done.
    in C> Allocated a total of      2 MB.
    Simulated view 80/800, time: 10.8 s
    Simulated view 160/800, time: 21.4 s
    Simulated view 240/800, time: 32.5 s
    Simulated view 320/800, time: 43.1 s
    Simulated view 400/800, time: 53.5 s
    Simulated view 480/800, time: 64.1 s
    Simulated view 560/800, time: 74.6 s
    Simulated view 640/800, time: 85.8 s
    Simulated view 720/800, time: 96.5 s
    Simulated view 800/800, time: 107.0 s
    Scan sim time: 107.0 s
    Prep view
    Simulation is done
    
    Press any key to continue . . .
    
    C:\Catsim\main-master\EXE>

---

> **Once complete, you may ask: What happened? What were the inputs and outputs? How do I know it really worked?**
>
> You can find answers to those questions and more here: [Viewing XCIST image files using ImageJ](#Viewing-XCIST-image-files-using-ImageJ).




# Software architecture

CatSim is written in Python (py-files) and C (c-files)<br>

The intersection lengths <i>l<sub>iso</i> are computed in the projector. This is CatSim’s engine and it is written in C for efficiency. In the case of analytic objects, all object intersections for a given line are sorted and the incremental path lengths are computed. For voxelized objects, path lengths are computed using the Distance Driven Projector. The Monte Carlo scatter and dose simulations also support voxelized objects. <br>

The CT architecture, physics and acquisition are written in Python. The design is highly modular, so that – for example – different detector models can be readily applied to the spectrum present at the surface of the detector. In particular, CatSim uses the notion of "callbacks", which are user-provided scripts that can be inserted into the processing chain. These callbacks allow CatSim to simulate any acquisition geometry of interest, as well as to model any focal spots, detector geometries, etc.

The two levels (Python and C-code) are talking to each other through a clearly defined interface, which makes it straightforward to plug in new phantom types and the corresponding projector. 



# File types and directories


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

#  Units and conventions

## Units<br>

Unless specified otherwise, the standard units in CatSim are<br>
•	mm for length<br>
•	s for time<br>
•	degrees for angles<br>

## Coordinate system<br>
Figure 1 shows CatSim’s coordinate system, as viewed from the back of the gantry. Note that we use a left-handed system!

<p align="center" width="100%">
<img width="50%" src="https://github.com/xcist/documentation/blob/master/images/CatSim_Manual_Figure_2.png"><br>
<b>Figure 1: Schematic of CatSim coordinate system and conventions</b><br>
</p>




The Z axis is defined as the axis of rotation of the source-detector assembly, or the axis of rotation of the subject. The "central ray" is defined as the ray originating at the source (the center of the x-ray focal spot) and perpendicular to the Z axis. The origin of the coordinate system is defined as the intersection of the Z axis and the central ray. This is often referred to as "isocenter". The distance from the x-ray source to the origin is defined as the Source to-Isocenter Distance, (SID). The intersection of the central ray and the detector surface is defined as the "pierce point", and the distance from the origin to the pierce point is defined as the Detector-to-Isocenter Distance (DID). The distance from the source to the pierce point is defined as the Source-to-Detector Distance (SDD). SDD = SID + DID.<br>

The patient table, when withdrawn from the scanner, lies along the positive Z axis.<br>

The view angle is the angle from the positive Y axis to the central ray. Therefore, for a view angle of 90°, the source is at <br>(X = -SID, Y = 0).

## Data storage within Matlab variables
We feel that the convention described below makes things conceptually easier when programming within Matlab, because the direction of the indices is the same as the direction of the coordinates. However, this does cause some issues.

### Projection images
From Figure 1, we can see that detector rows are numbered in the same direction as the Z coordinates, and, when the source is at 0°, the detector columns are numbered in the same direction as the X axis. When projection data are produced in CatSim, these data are stored in internal Matlab matrices.

<p align="center" width="100%">
<img width="50%" src="https://github.com/xcist/documentation/blob/master/images/CatSim_Manual_Figure_3.png"><br>
<b>Figure 2: CatSim's "internal" projection image data storage</b><br>
</p>


From inside Matlab, we reference the pixels within a projection image matrix by applying the pixel’s indices in the order (DetectorColumn, DetectorRow). Be careful to distinguish between this and the Matlab concept of referencing by (row, column). A Matlab “row” corresponds to a CatSim DetectorColumn index, and a Matlab “column” corresponds to a CatSim DetectorRow index. Therefore, a “row” of pixels in Figure 3 is <u>**not**</u> a Matlab “row”!!! This is confusing but correct, and necessary. The reason for this is that we want our data to be stored (in computer memory) in “DetectorRow major” order, i.e. we want data to be stored in memory such that the fastest-changing dimension of our array to be the DetectorColumn dimension.<br>

Within the Matlab level of CatSim, one should <i>**primarily**</i> think in terms of Figure 3, and reference matrices using the convention:<br>
```
PixelValue = DetectorProjection(DetectorColumn, DetectorRow);
```

However, for some functions, it’s more efficient to operate on the transform, so <u>be aware of situations where the detector projection is transformed!</u>

### Image volumes
When a phantom is defined, the orientation of the phantom within the system is determined by the coordinate system shown in Figure 1. If the phantom is voxelized, then the ordering of the elements in the voxelized matrix is also determined by this system: increasing matrix indices correspond to increasing voxel coordinates, as shown in Figure 3. The same convention also applies to images produced using CatSimRecon. The actual coordinate of each voxel is determined by the voxel’s indices, combined with variables that define the origin and voxel size in each dimension.

<p align="center" width="100%">
<img width="50%" src="https://github.com/xcist/documentation/blob/master/images/CatSim_Manual_Figure_4.png"><br>
<b>Figure 3: CatSim's "internal" image volume data storage</b><br>
</p>


From inside Matlab, we reference the voxels within an image volume matrix by applying the voxel’s indices in the order (X, Y, Z). Be careful to distinguish between this and the Matlab concept of referencing by (row, column). A Matlab “row” corresponds to a CatSim X index, and a Matlab “column” corresponds to a CatSim Y index. Therefore, a “row” of voxels in Figure 3 is <b><u>not</u></b> a Matlab “row”!!! This is confusing but correct, and necessary. The reason for this is that we want our data to be in “Z major, X minor” order, i.e. we want data to be stored in memory such that the fastest-changing dimension of our array to be the X dimension, and the slowest-changing to be the Z dimension. Mathematically stated, we want the data to be stored (in computer memory) in the sequence:



![](https://github.com/xcist/documentation/blob/master/images/CatSim%20Manual%20Section%207.3.2%20Slice%20Description.PNG)

In this way, we can reference a single image “slice” (an XY plane at constant Z) using the Matlab syntax:
```
ImageXYPlane = ImageVolume(:,:,k);
```

We can pass this image to another Matlab function or to a C function by reference, and the entire image slice will be stored in contiguous memory.
For some CatSim functions, in particular C functions that use the Distance-Driven concept for forward or back-projection, it’s more efficient to operate on each XZ plane, rather than XY planes. In that case, the matrix must be reordered to be in Y-major, Z-minor order. This reordering is performed in the Matlab functions that act as “wrappers” to the C functions. Therefore, this housekeeping is generally transparent at the Matlab level; mention is made here primarily for informational purposes. Within the Matlab level of CatSim, one should think in terms of Figure 3, and reference matrices using the convention:
```
VoxelValue = ImageVolme(X, Y, Z)
```

## Data storage in files
A long-standing convention in image display is to write from the top left corner of the display – the display columns are therefore written from left to right (like Figure 2), but the display rows are written from top to bottom (unlike Figure 2). Television works this way, and therefore a great number of image display software standards assume this format by default (such as the DICOM standard, and commonly-used utilities like ImageJ). Therefore, if we write data to files in the CatSim’s “internal” format as defined above, the lowest index (and therefore lowest coordinate) gets written first. When such a files is displayed, the lowest index (coordinate) gets written first, at the top of the display. Therefore, the image appears to be flipped top-to-bottom.<br>

Fortunately, the common display conventions are the same as CatSim’s conventions when it comes to which dimension is fastest-changing and which is slowest. In television “raster scanning” sweeps across all columns along a row (sweep X’s left to right, at constant Y) and then increments the row to create a 2D image. Subsequent images (in time) can be thought of as subsequent “slices”, or increasing Z. Therefore, our convention of “DetectorRow major” works out fine to display detector projections, and our convention of “Z major, X minor” works out fine to display image volumes.<br>

### Projection images
When CatSim writes projection images to file, they’re written in CatSim’s “internal” format. When displayed, these images appear as shown in Figure 4. <br>

We made this choice to be compatible with the format written by actual scanners, and because people who are familiar with working with projection images expect this format.

<p align="center" width="100%">
<img width="50%" src="https://github.com/xcist/documentation/blob/master/images/CatSim_Manual_Figure_5.png"><br>
<b>Figure 4: CatSim's "external" projection image data storage, as displayed</b><br>
</p>


# Key configuration parameter definitions

Simulation experiments are defined by five configuration files
* Scanner_name.cfg : configuration file that defines the scanner itself, including the geometry and some inherent parameters of the particular scanner
* Phantom_name.cfg : configuration file that defines the phantom to be 'scanned'
* Protocol_name.cfg : configuration file that defines the scan protocol, including scan technique, spectrum, filtration, etc.
* Physics_name.cfg : configuration file that defines the simulation-level parameters that determine the accuracy at which the simulation is performed
* Recon_name.cfg : configuration file that defines the reconstruction parameters

We recommend to stick to these configuration filename conventions and parameter grouping. This will allow for easily mix-and-matching phantoms, scanner models, etc.

The specific configuration parameters include :

#* Scanner geometry
scanner.detectorCallback = "Detector_ThirdgenCurved" # name of function that defines the detector shape and model
scanner.sid = 540.0                         # source-to-iso distance (mm)
scanner.sdd = 950.0                         # source-to-detector distance (mm)
scanner.detectorColsPerMod = 1              # number of detector columns per module
scanner.detectorRowsPerMod = 16             # number of detector rows per module
scanner.detectorColOffset = 0.0             # detector column offset relative to centered position (in detector columns)
scanner.detectorRowOffset = 0.0             # detector row offset relative to centered position (in detector rows)
scanner.detectorColSize = 1.0               # detector column pitch or size (mm)
scanner.detectorRowSize = 1.0               # detector row pitch or size (mm)
scanner.detectorColCount = 900              # total number of detector columns
scanner.detectorRowCount = scanner.detectorRowsPerMod     # total number of detector rows
scanner.detectorPrefilter = ['Al', 0.1, 'water', 2] # material file name(s) and material thickness(es) (mm)

#* X-ray tube
scanner.focalspotCallback = "Source_Uniform" # name of function that defines the focal spot shape and model
scanner.targetAngle = 7.0                   # target angle relative to scanner XY-plane (in degrees)
scanner.focalspotWidth = 1.0
scanner.focalspotLength = 1.0

#* Detector
scanner.detectorMaterial = "Lumex"          # detector sensor material
scanner.detectorDepth = 3.0                 # detector sensor depth (mm)
scanner.detectionCallback = "Detection_EI"  # name of function that defines the detection process (conversion from X-rays to detector signal)
scanner.detectionGain = 15.0                # factor to convert energy to electrons (electrons / keV)
scanner.detectorColFillFraction = 0.9       # active fraction of each detector cell in the column direction
scanner.detectorRowFillFraction = 0.9       # active fraction of each detector cell in the row direction
scanner.eNoise = 5000.0                     # standard deviation of Gaussian electronic noise (in electrons)

#* Photon counting CT
scanner.detectorMaterial = "CZT"            # detector sensor material
scanner.detectorDepth = 1.6                 # detector sensor depth (in mm)
scanner.detectionCallback = "Detection_PC"  # name of function that defines the detection process (conversion from X-rays to detector signal)
scanner.detectionResponseFilename = 'PC_spectral_response_CZT0.25x0.25x1.6.mat'   # name of the response data file
scanner.detectorBinThreshold = [20, 30, 40, 60, 80, 100, 160]  # energy thresholds (keV), n bins has n+1 thresholds; the first and last are the min and max energy thresholds.
scanner.detectorSumBins = 0                 # 1: sum all bins (gray scale output), data dim [view row col]; 0: output multiple bins [view row col bin]

#* simulations sequence
protocol.scanTypes = [1, 1, 1]              # flags for airscan, offset scan, phantom scan

#*  Table and gantry
protocol.scanTrajectory = "Gantry_Helical"	# name of the function that defines the scanning trajectory and model
protocol.viewsPerRotation = 1000		    # total numbers of view per rotation
protocol.viewCount = 1000                   # total number of views in scan
protocol.startViewId = 0		            # index of the first view in the scan
protocol.stopViewId = protocol.startViewId+protocol.viewCount-1 # index of the last view in the scan
protocol.airViewCount = 1		            # number of views averaged for air scan
protocol.offsetViewCount = 1		        # number of views averaged for offset scan
protocol.rotationTime = 1.0		            # gantry rotation period (in seconds)
protocol.rotationDirection = 1		        # gantry rotation direction (1=CW, -1 CCW, seen from table foot-end)
protocol.startAngle = 0		                # relative to vertical y-axis (n degrees)
protocol.tableSpeed = 0		                # speed of table translation along positive z-axis (mm/sec)
protocol.startZ = 0		                    # start z-position of table
protocol.tiltAngle = 0		                # gantry tilt angle towards negative z-axis (in degrees)
protocol.wobbleDistance = 0.0		        # focalspot wobble distance
protocol.focalspotOffset = [0, 0, 0]		# focalspot position offset

#* X-ray tube technique and filtration
protocol.mA = 200		                    # tube current (in mA)
protocol.spectrumCallback = "Spectrum"		# name of function that reads and models the X-ray spectrum
protocol.spectrumFilename = "tungsten_tar7_120_filt.dat" # name of the spectrum file
protocol.spectrumScaling = 1		        # scaling factor such that spectrum is in photons / mA / s / mm^2 at 1000 mm
protocol.bowtie = "medium"                  # name of the bowtie file (or [])
protocol.filterCallback = "Xray_Filter"     # name of function to compute additional filtration
protocol.flatFilter = ['Al',0.1]            # additional filtration - materials and thicknesses (mm)
protocol.dutyRatio = 1.0                    # tube ON time fraction (for pulsed tubes)

#* Phantom
phantom.callback = "Phantom_Voxelized"      # name of function that reads and models phantom
phantom.projectorCallback = "C_Projector_Voxelized" # name of function that performs projection through phantom
phantom.filename = 'BIG.json'               # phantom filename
phantom.centerOffset = [0, 0, 0]                  # offset of phantom center relative to origin (mm)

#* Geometric and energy sampling
physics.energyCount = 12
physics.monochromatic = -1 # monochromatic energy in kVp. if negative, means polychromatic.
physics.colSampleCount = 2
physics.rowSampleCount = 2
physics.srcXSampleCount = 2
physics.srcYSampleCount = 2
physics.viewSampleCount = 2

#* Flags to determine what has to be recalculated each view
physics.recalcDet = 0
physics.recalcSrc = 0
physics.recalcRayAngle = 0
physics.recalcSpec = 0
physics.recalcFilt = 0
physics.recalcFlux = 0
physics.recalcPht = 0
physics.recalcDet = 0

#* Noise on/off settings
physics.enableQuantumNoise = 1
physics.enableElectronicNoise = 1

#* Internal physics models
physics.rayAngleCallback = "Detector_RayAngles_2D"
physics.fluxCallback = "Detection_Flux"
physics.scatterCallback = ""
physics.prefilterCallback = "Detection_prefilter"
physics.crosstalkCallback = ""
physics.lagCallback = ""
physics.opticalCrosstalkCallback = ""
physics.DASCallback = "Detection_DAS"

#* I/O preferences
physics.outputCallback = "WriteRawView"

#* Reconstruction
recon.fov = 500.0           # diameter of the reconstruction field-of-view (mm)
recon.imageSize = 512       # number of columns and rows to be reconstructed (square)
recon.sliceCount = 1        # number of slices to reconstruct
recon.sliceThickness = 1.0  # reconstruction inter-slice interval (mm)
recon.centerOffset = [0.0,0.0,0.0] # reconstruction offset relative to center of rotation (mm)


# How to create new callback functions


# Viewing XCIST image files using ImageJ


## ImageJ

ImageJ is a widely-used image viewer. This page is intended for users who are unfamiliar with ImageJ, and to help all users understand the specifics related to XCIST image files. ImageJ can be downloaded from [here](https://imagej.net/).

## XCIST's image files

In XCIST, there are several types of image files:
* [Input data files (e.g. some phantom-related files)](#Input-image-files)
* [Projections (the result of the simulation phase using CatSim)](#Projections)
* [Reconstructed image files (the result of the reconstruction phase)](#Reconstructed-images)

### Input image files

#### Phantom files, Phantoms and projectors

The phantom used for a particular simulation is specified in Phantom.cfg. For example, see [Phantom.cfg](https://github.com/xcist/CatSim/blob/master/EXE/cfg/Phantom.cfg).

There are several different phantom types, including voxelized, analytic, polygonal, and NURBS. The latter three are specified in text files, and are not applicable to this discussion. For information about XCIST's phantom types, see [Phantoms and projectors](Phantoms-and-projectors).

For details about the file format for voxelized phantom files, see [Phantom files: Voxelized format](https://github.com/xcist/documentation/wiki/Phantom-files:-Voxelized-format).

There are several different phantom types/formats, including
* voxelized,
* analytic,
* polygonal, and
* NURBS (the format for files produced by XCAT software).

Each type requires its own projector because, as a ray is traced from the source to the detector, we need to determine the pathlength though each material in the phantom, as well as the volume fraction of that material. Determination of the pathlength and material properties depends on the phantom format, hence the need for projectors that can parse each format.

Voxelized files are specified as one or more 2D images. For details about the format, see
* [Phantom files: Voxelized format](https://github.com/xcist/documentation/wiki/Phantom-files:-Voxelized-format)

Because voxelized phantoms are specified as images, they can be visualized using an image viewer. For details about visualization using ImageJ, see
[Viewing image files using ImageJ](https://github.com/xcist/documentation/wiki/Viewing-XCIST-image-files-using-ImageJ).

The latter three phantom types are specified in text files, each with their own unique format. For details about those formats, see
* [Phantom files: Analytic format](https://github.com/xcist/documentation/wiki/Phantom-files:-Analytic-format)
* [Phantom files: Polygonal format](https://github.com/xcist/documentation/wiki/Phantom-files:-Polygonal-format)
* [Phantom files: NURBS format](https://github.com/xcist/documentation/wiki/Phantom-files:-NURBS-format)

These phantom types are difficult to visualize, because it would be necessary to parse the file and render an image of what it describes. At this time, no such utilities are provided with XCIST.

##### Viewing the file

In ImageJ,

1. Select File -> Import -> Raw, browse to one of the "density" files (location depends on your installation of XCIST, but they will be under Catsim\main-master\catsim\data\phantom), and click Open. For this example, we'll view **CatSim_logo.density_1**.

2. In the dialog box, enter the data (which you learned from the .json file discussed in [Phantom files: Voxelized format](https://github.com/xcist/documentation/wiki/Phantom-files:-Voxelized-format)) as shown, and click OK.

![](https://github.com/xcist/documentation/blob/master/images/ImageJ_001_01.PNG)

3. You should see an image that looks like this:

![](https://github.com/xcist/documentation/blob/master/images/ImageJ_001_02.PNG)

>Note that the image is rotated and flipped - that's because CatSim's image file format (column, row) is different from ImageJ's expectation.

4. Select Image -> Transform -> Rotate 90 degrees Right.

5. Select Image -> Transform -> Flip Horizontally. The image should now look like this:

![](https://github.com/xcist/documentation/blob/master/images/ImageJ_001_03.PNG)

##### Rotate-flip shortcuts
>
>**So that you can quickly do this rotate/flip when you load XCIST images, you can add shortcuts to ImageJ:**
>
>Plugins -> Shortcuts -> Add Shortcut, Dropdown F1, Dropdown "Rotate 90 Degrees Right", OK.
>
>Plugins -> Shortcuts -> Add Shortcut, Dropdown F2, Dropdown "Flip Horizontally", OK.

6. Select File -> Import -> Raw, browse to CatSim_logo.density_2 (location depends on your installation of XCIST), and click Open.

7. In the dialog box, the same data should be there - click OK.

8. Press F1, then F2. You should see this image:

![](https://github.com/xcist/documentation/blob/master/images/ImageJ_001_04.PNG)

You have now viewed the phantom files for input to CatSim. If you ran the example simulation that uses these, you can now view the results.

### Output files

#### Projections

##### File format

The output format depends on parameters that are specified in several configuration files (*.cfg). Four output files are produced by a typical scan:  *.offset, *.air, *.scan, and *.prep, where * is the resultsName specified in Protocol.cfg, [example here](https://github.com/xcist/CatSim/blob/master/EXE/cfg/Protocol.cfg).

> These files are always in "float" (32-bit) datatype.

*.offset and *.air are usually relatively simple, so we will focus on *.scan and *.prep. These files are "sinograms" - three-dimensional files of dimensions (NumRows, NumColumns, NumViews). *.scan files can have a very wide dynamic range, so they're generally difficult to visualize. *.prep files are usually "post-log", i.e., contain the log of the data from *.scan files. Therefore, they're easier to visualize.

Assuming that you've run the example simulation, you should find the output files in CatSim\main-master\catsim\data\phantom (below wherever you installed the code).

In [Scanner.cfg](https://github.com/xcist/CatSim/blob/master/EXE/cfg/Scanner.cfg), you can find the number of rows and columns:

    scanner.detectorColsPerMod = 1                            # number of detector columns per module
    scanner.detectorRowsPerMod = 16                           # number of detector rows per module
    scanner.detectorColCount = 900                            # total number of detector columns
    scanner.detectorRowCount = scanner.detectorRowsPerMod     # total number of detector rows

In [Protocol.cfg](https://github.com/xcist/CatSim/blob/master/EXE/cfg/Protocol.cfg), you can find the number of views per rotation, and the total number of views (which implies number of rotations):

    protocol.viewsPerRotation = 800		              # total numbers of view per rotation
    protocol.viewCount = 800                                  # total number of views in scan

So for this example, the file dimensions (NumRows, NumColumns, NumViews) = (16, 900, 800).

##### Viewing the file

In ImageJ,

1. Select File -> Import -> Raw, browse to the output files (location depends on your installation of XCIST, but they will be under CatSim\main-master\EXE\results). For this example, select **simulation_test.prep**, and click Open.

2. In the dialog box, enter the data (which you learned from the *.cfg files above) as shown, and click OK.

![](https://github.com/xcist/documentation/blob/master/images/ImageJ_002_01.PNG)

3. You should see this image:

![](https://github.com/xcist/documentation/blob/master/images/ImageJ_002_02.PNG)

> You are now looking at a projection of the phantom from one angle (looking through the phantom edgewise). The vertical lines are because the phantom is constant in the Z direction; the variation in the X direction is due to the various path lengths through the features in the phantom.

5. You can quickly zoom in in the image by pressing control-+. Do this five times and you should see:

![](https://github.com/xcist/documentation/blob/master/images/ImageJ_002_03.PNG)

6. ImageJ automatically chooses a window/level. You can change it by selecting Image -> Adjust -> Window/Level. You should see this:

![](https://github.com/xcist/documentation/blob/master/images/ImageJ_002_04.PNG)

7. click "Set", enter these, and press "OK":

![](https://github.com/xcist/documentation/blob/master/images/ImageJ_002_05.PNG)

8. You should see:

![](https://github.com/xcist/documentation/blob/master/images/ImageJ_002_06.PNG)

and the image should look like this:

![](https://github.com/xcist/documentation/blob/master/images/ImageJ_002_07.PNG)

> With this relatively narrow window, you can see that there is some variability along each column in the image; this is due to the noise introduced by the simulated X-ray and detector physics.
>
>You can move the "Level" slider in the "W&L" dialog box to vary the brightness - this will allow viewing the noise along each column.

9. Until now, you have been looking at one projection from an angle midway through the scan. To review other projections, move the slider at the bottom of the image window.

10. You can save a video of the projections: File -> Save as -> AVI. Here is the [video](https://github.com/xcist/documentation/blob/master/images/ImageJ_002_08.AVI) I saved. You should be able to download it and view it with your computer's video viewer.

As you can see, it saved the entire un-zoomed images - not very interesting, because the pixels are too small.

11. So, you can crop the entire stack of projections. First, drag a rectangle over the zoomed image (note the yellow boundary in this image:

![](https://github.com/xcist/documentation/blob/master/images/ImageJ_002_09.PNG)

Then select Image -> Crop.

12. Make another video, but use a faster playback speed:

![](https://github.com/xcist/documentation/blob/master/images/ImageJ_002_10.PNG)

[Here's what I got.](https://github.com/xcist/documentation/blob/master/images/ImageJ_002_11.avi) Voila!

### Output files

#### Reconstructed images

##### File format

> These files are always in "float" (32-bit) datatype.

In XCIST, reconstructed images are stored individually; therefore, only the XY matrix size is required to view the images. However, it is often helpful to review an entire image "stack" and scroll through the slices. Therefore, to read in a reconstructed dataset, we want to know the XY matrix size and the number of slices.

In the XY direction, the standard matrix size for reconstructed diagnostic clinical CT images is 512 x 512 pixels. However, for other types of CT systems (e.g., micro-CT, breast CT, and non-destructive testing), other matrix sizes are commonly used. In the Z direction, the number of slices varies widely, depending on number of detector rows (typically 16 to 256 in modern clinical CT systems) and scan type (e.g., single-rotation axial, step-and-shoot axial, "cine" axial, and helical). Therefore, these parameters must be specified at reconstruction time and known when reading a reconstructed dataset.

Once we read in images, most visualization tools (including ImageJ) permit scaling to the actual voxel size. For a reconstructed image, the voxel size in the XY (in-plane) direction is determined by the reconstructed field of view (FOV) divided by the matrix size. In the Z direction, the voxel size (slice thickness) is specified directly. These parameters are specified in [Recon.cfg](https://github.com/xcist/CatSim/blob/master/EXE/cfg/Recon.cfg):

    recon.fov = 300.0                # diameter of the reconstruction field-of-view (in mm)
    recon.imageSize = 512            # number of columns and rows to be reconstructed (square)
    recon.sliceCount = 1             # number of slices to reconstruct
    recon.sliceThickness = 1.0       # reconstruction inter-slice interval (in mm)

> Background information: The detector's pixel dimensions are specified at the detector. At isocenter (the center of rotation of the scanner), the resulting "native" voxel size is determined by the scanner's geometric magnification, which is the source-to-detector distance (SDD) divided by the source-to-isocenter distance (SID). All the relevant parameters are specified in [Scanner.cfg](https://github.com/xcist/CatSim/blob/master/EXE/cfg/Scanner.cfg):

    scanner.sid = 540.0              # source-to-iso distance (in mm)
    scanner.sdd = 950.0              # source-to-detector distance (in mm)
    scanner.detectorColSize = 1.0    # detector column pitch or size (in mm)
    scanner.detectorRowSize = 1.0    # detector row pitch or size (in mm)

>The "native" voxel dimensions at isocenter are the pixel dimensions at the detector divided by the geometric magnification. For this example, M = SDD/SID = 950 mm/540 mm = 1.76, and the "native" voxel dimensions at isocenter are 1.0 mm/1.76 = 0.57 mm.
>
>A reconstruction can be done using the native voxel size, but it doesn't necessarily need to be that, and a slightly larger voxel size could be chosen  to maintain the scanner's native 500-mm FOV (the native FOV is determined by the detector geometry and the SDD, and is 500 mm for this example scanner).
>However, for this recon, a 300-mm FOV was chosen, to zoom in on the phantom, which is approximately 220 mm in diameter. The resulting pixel size in the reconstructed image is 300 mm / 512 pixels = 0.586 mm/pixel.

XCIST's reconstruction tools have been implemented, but we are currently in the process of integrating and testing these. Therefore, The example that you ran did not produce reconstructed images. However, we provided an example image for review (reconstructed by Mingye, using the projections that you reviewed and a "manual" reconstruction tool).

##### Viewing the file

In ImageJ,

1. Select File -> Import -> Raw, browse to the output files (location depends on your installation of XCIST, but they will be under CatSim\EXE\results). For this example, select **simulation_test_512r512s16.raw**, and click Open

2. In the dialog box, enter the data (which you learned from the *.cfg files above) as shown, and click OK.

![](https://github.com/xcist/documentation/blob/master/images/ImageJ_003_01.PNG)

3. Assuming that you installed the [ImageJ rotate-flip shortcuts](https://github.com/xcist/documentation/wiki/Viewing-XCIST-image-files-using-ImageJ/#Rotate-flip-shortcuts), press F1, then F2. You should see this image:

![](https://github.com/xcist/documentation/blob/master/images/ImageJ_003_02.PNG)

> Note that the size of the CatSim logo appears to be smaller than that of the original phantom in the above figures. That is due to the choice of a 300-mm FOV. If a 220-mm FOV had been specified, they should have appeared identical in size. However, the choice of a 300-mm FOV provides the opportunity to evaluate the geometric scaling of the entire simulation & reconstruction process.

4. Using ImageJ, you can compare the size of the logo in the original phantom with the size of the logo in the reconstructed image by scaling both images to mm using Image -> Properties. You can then measure the same feature in each image using ImageJ's line tool. I found the images to be in close agreement (below). This isn't perfectly precise due to the manual line drawing, but it's reasonable confirmation that the entire simulation chain is working correctly from a geometric perspective.

![](https://github.com/xcist/documentation/blob/master/images/ImageJ_003_03.PNG)

### You have now reviewed images from XCIST's entire image chain. Congratulations!



# How to add large phantom files to LFS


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



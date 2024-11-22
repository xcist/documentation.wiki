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

# Software architecture

CatSim is written in Python (py-files) and C (C files)<br>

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

# Key configuration parameter definitions

Simulation experiments are defined by five configuration files
* <b>Scanner_name.cfg</b>: configuration file that defines the scanner itself, including the geometry and some inherent parameters of the particular scanner
* <b>Phantom_name.cfg</b>: configuration file that defines the phantom to be 'scanned'
* <b>Protocol_name.cfg</b>: configuration file that defines the scan protocol, including scan technique, spectrum, filtration, etc.
* <b>Physics_name.cfg</b>: configuration file that defines the simulation-level parameters that determine the accuracy at which the simulation is performed
* <b>Recon_name.cfg</b>: configuration file that defines the reconstruction parameters

We recommend sticking to these configuration filename conventions and parameter grouping. This will allow for easily mix-and-matching phantoms, scanner models, etc.

The specific configuration parameters include:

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

<b>Example:</b><br>
Note that your command prompt, to the left of the '>', will be different from mine, shown in this example.<br>
Also, the path to the executable (to the right of the '>' in the first line), depends on where you unzipped the executable code that you downloaded.


```
C:\Users\user_name>cd C:\Catsim\main-master\EXE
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
```


Once complete, you may ask: What happened? What were the inputs and outputs? How do I know it really worked?<br>
You can find answers to those questions and more here: [Viewing XCIST image files using ImageJ](#Viewing-XCIST-image-files-using-ImageJ).







# How to create new callback functions




# How to add large phantom files to LFS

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



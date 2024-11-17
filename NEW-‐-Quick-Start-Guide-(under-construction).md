# Getting started
The gecatsim/examples directory contains several sample programs that you can experiment with. These files are designed to facilitate the execution of simulation experiments. You can utilize these scripts as a starting point for your experiments, taking advantage of predefined elements and structures. (For more details on how to define the simulation experiments, see the next section below.) To run any of them, you can 
* Double-click on the icon. Alternatively, right click on the icon and choose Run.
* To run from the command line, you can specify the name of the program, e.g.:
```
python Sim_Recon_Sample.py
```
You may find all the examples in gecatsim/examples. <br>

# Usage Overview
XCIST will be downloadable as a straighforward, ready-to-use, GUI-driven Python application that will run under both Linux and Windows. (The compute-intensive work will be done in run-time-linked binary libraries.) To perform a simulation, users will need to install CatSim: 

## How to install CatSim:
* [Setup Python environment](https://github.com/xcist/documentation/wiki/NEW-%E2%80%90-Installation-Guide-(under-construction)#python-environment-setup)
* [Install CatSim Python package](https://github.com/xcist/documentation/wiki/NEW-%E2%80%90-Installation-Guide-(under-construction)#how-to-install-catsim-python-package)
* (Optional) [Setup Python IDE](https://github.com/xcist/documentation/wiki/NEW-%E2%80%90-Installation-Guide-(under-construction)#catsim-python-ide-setup)

Then, using either our GUI or simple configuration files, you will simply need to
1. Select an imaging system configuration from a pre-defined standard system with or without variations based on several available component models (or advanced users can develop their own models).
2. Select a scan protocol from several pre-defined protocols and multiple user-selectable variations such as kVp, mA, rotation time, focal spot, bowtie, etc.
3. Select simulation options from several pre-defined configurations and multiple user-selectable variations including oversampling, with or without quantum and/or electronic noise, etc.
4. Select a subject to be scanned (i.e a numerical phantom) from a rich library of geometric phantoms and virtual patient models with and without tumors (or advanced users can develop their own phantoms).
5. Select a reconstruction algorithm from several pre-defined options (or advanced users can develop their own reconstruction).
6. Launch your simulation.
7. Review the results! (available as simple binary files and/or in DICOM format)

**The code repository is [here](https://nam10.safelinks.protection.outlook.com/?url=https%3A%2F%2Fgithub.com%2Fxcist%2Fmain&data=05%7C02%7Cmahonym%40gehealthcare.com%7C87d9b53d02b647727e7308dcfad4514b%7C9a309606d6ec4188a28a298812b4bbbf%7C0%7C0%7C638661037006351186%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C0%7C%7C%7C&sdata=WDMk2X0fRvd2cQMtboig%2BCdYUyV9IZiMNXCQbjYqSmA%3D&reserved=0).**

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


# Simulation results explained

The output/results of CatSim are binary data in float32. <br>
cfg.resultsName defines the basename of the result files, which can be full path and name or just the name. <br>
The result files are:
<ul> [basename].air - air scan data, dim: [Ebin, column, row, view_air]<br>
[basename].offset - offset scan data (X-ray off), dim: [Ebin, column, row, view_offset]<br>
[basename].scan - phantom scan data, dim: [Ebin, column, row, view] <br>
[basename].prep - prep data, dim: [Ebin, column, row, view] <br>
[basename]_512x512x4.raw - reconstructed image, dim: [recon.imageSize, recon.imageSize, recon.sliceCount], here is 512x512x4 <br>
</ul>

where
<ul> Ebin is the energy bin, for energy integration CT, it's 1. <br>
Column and row are detector pixels in x and z direction. <br>
View is the scan views, view_air and view_offset are 1 by default. <br> 
</ul>




[Back to Main menu](https://github.com/xcist/documentation/wiki)
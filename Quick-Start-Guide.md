## Usage Overview
XCIST is a Python application (the compute-intensive work are written in C/C++) that runs on Linux, Windows, and MacOS. To perform a simulation, users can simply run the executable or install CatSim in their Python environment.

## How to run a simulation
The gecatsim/examples directory contains several sample programs that you can experiment with. You can utilize these scripts as a starting point for your experiments, taking advantage of predefined elements and structures. <br>
You can run a testing simulation with:
```
python Sim_Recon_Sample.py
```
Then, using either our GUI or simple configuration files, you will simply need to
1. Select an imaging system configuration from a pre-defined standard system with or without variations based on several available component models (or advanced users can develop their own models).
2. Select a scan protocol from several pre-defined protocols and multiple user-selectable variations such as kVp, mA, rotation time, focal spot, bowtie, etc.
3. Select simulation options from several pre-defined configurations and multiple user-selectable variations including oversampling, with or without quantum and/or electronic noise, etc.
4. Select a subject to be scanned (i.e a numerical phantom) from a rich library of geometric phantoms and virtual patient models with and without tumors (or advanced users can develop their own phantoms).
5. Select a reconstruction algorithm from several pre-defined options (or advanced users can develop their own reconstruction).
6. Launch your simulation.
7. Review the results! (available as simple binary files and/or in DICOM format)

**The code repository is [here](https://nam10.safelinks.protection.outlook.com/?url=https%3A%2F%2Fgithub.com%2Fxcist%2Fmain&data=05%7C02%7Cmahonym%40gehealthcare.com%7C87d9b53d02b647727e7308dcfad4514b%7C9a309606d6ec4188a28a298812b4bbbf%7C0%7C0%7C638661037006351186%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C0%7C%7C%7C&sdata=WDMk2X0fRvd2cQMtboig%2BCdYUyV9IZiMNXCQbjYqSmA%3D&reserved=0).**

## Simulation modes & output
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


## Simulation results explained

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


* [Viewing XCIST image files using ImageJ](https://github.com/xcist/documentation/wiki/Viewing-XCIST-image-files-using-ImageJ): describes how to use the ImageJ application to view simulation results.

[Back to Main menu](https://github.com/xcist/documentation/wiki)
# CatSim Reconstruction Background<br>

XCIST code is a hybrid of Python and C/C++. The high-level functions that define models and control program flow are written in Python; computationally intensive operations such as the projection and backprojection operations are performed in C/C++. All code is maintained as an open-access project on this GitHub.<br>

The high-level code structure is shown in Figure 1.

<p align="center" width="100%">
    <img width="60%" src="https://github.com/xcist/documentation/blob/master/images/CatSim_Manual_High_Level_Code_Structure.PNG"><br>
<b>Figure 1: High-level code structure</b>
</p>


The hierarchical relationship between XCIST’s files is shown in figure 2. The configuration files specify the phantom, model, simulation, and <b>reconstruction</b> parameters. Users can modify an existing configuration file or create a new one. Input data files are in simple text format. XCIST’s output includes projection data and images and reconstructed images. Output files are in the users’ choice of DICOM or simple binary format. <br>

Figure 2 below shows the hierarchical relationships between XCIST’s files. The main Experiment file contains references to configuration files and contains (optional) overrides to values in the configuration files. It also initiates the simulation, and can be used to loop through variable parameters, to create a record of  multiple-simulation experiments. The configuration files (CFG) contain simple data and specifications to other files, including Python functions that implement each model. Material data (Materials DAT) is used by nearly every model.<br>

Reconstruction configuration parameter details (i.e., "Recon CFG" in the figure) can be found at the [Reconstruction](https://github.com/xcist/documentation/wiki/Manual#27reconstruction) section of the Wiki manual.

<p align="center" width="100%">
    <img width="60%" src="https://github.com/xcist/documentation/blob/master/images/CatSim_Manual_Recon_Hierarchical_Software_architecture.PNG"><br>
<b>Figure 2: Software files hierarchical relationships</b>
</p>


Third-generation clinical CT scanners employ a fan-beam or cone-beam geometry with a curved detector (figure 3, left-hand diagram), whereas projection x-ray systems (i.e. for radiography, diagnostic/interventional cardiology and neuroradiology, and mammography including 3D tomographic mammography), preclinical micro-CT and cone-beam CT (CBCT) scanners employ flat-panel detectors (figure 3, right-hand diagram). XCIST supports simulation of systems using either geometry, and reconstruction of projections from CT systems using either geometry. State-of-the-art CT scanners use multi-row detectors; the resulting cone-beam geometry requires 3D reconstruction. <br>

<p align="center" width="100%">
    <img width="60%" src="https://github.com/xcist/documentation/blob/master/images/CatSim_Manual_Recon_Detector_Based__Coors.PNG"><br>
<b>Figure 3: CatSim Detector-Based Coordinate Systems</b>
</p>

Tang’s 3D weighting algorithm [[1]](#references) is an improved version of the classical Feldkamp-type cone-beam algorithm [[2,3]](#references). This approximate yet practical algorithm is well tested on 16- and 64-slice CT scanners, offering a balanced combination of low cone-beam artifacts with good noise and spatial resolution performance. While its general formulation applies to helical cone-beam CT, it extrapolates well to the case of axial cone-beam scanning. Axial FDK-based algorithms are very popular and widely applied in clinical and preclinical applications. We include a few sample reconstruction kernels including ‘soft’, ‘standard’, and ‘bone’, which represent typical clinical reconstruction kernels. The modular design enables users to use custom kernels. Parker weighting [[4]](#references) is used for short-scan simulations



# UML Reconstruction

**Prerequisites:**
Install XCIST using pip install gecatsim.

****How the recon code works:****
The XCIST reconstruction code utilizes the FDK-type algorithm and supports both axial and helical scan modes. Implemented in C/C++ for enhanced performance, it can be accessed via a Python interface. In axial reconstruction, a ramp filter is applied first, followed by back projection. For helical reconstruction, the process involves fan-to-parallel rebinning of the sinogram data, followed by ramp filtering and then back projection. For further details, please refer to references shown below [[5,6]](#references).

**Tunable Parameters:**
The following parameters can be specified in XCIST to control the reconstruction process:<br>
```
recon.fov = 400.0                       # diameter of the reconstruction field-of-view (in mm)<br>
recon.imageSize = 512                   # number of column/row pixels to be reconstructed (currently only square is supported)<br>
recon.sliceCount = 1                    # number of slices to reconstruct<br>
recon.sliceThickness = 0.625            # reconstruction slice thickness AND inter-slice interval (in mm)<br>
recon.centerOffset = [0.0, 0.0, 0.0]    # reconstruction offset relative to center of rotation (in mm)<br>
recon.reconType = 'fdk_equiAngle'       # Name of the recon function to call, can be fdk_equiAngle for axial scan or helical_equiAngle for helical scan<br>
recon.kernelType = 'standard'           # reconstruction kernels. 'R-L' for the Ramachandran-Lakshminarayanan (R-L) filter, rectangular window function,'S-L' for the Shepp-Logan (S-L) filter, sinc window function, 'soft', 'standard', 'bone' for kernels similar to those on clinical scanners<br>
recon.startAngle = 0                    # in degrees; 0 is with the X-ray source at the top<br>
recon.unit = 'HU'                       # unit of recon images, can be '/mm', '/cm', or 'HU'<br>
recon.mu = 0.02                         # mu in /mm to convert recon to HU; typically around 0.02/mm<br>
recon.huOffset = -1000                  # unit is HU, -1000 HU by definition but sometimes something else is preferable<br>
recon.printReconParameters = False      # Flag to print the recon parameters<br>
recon.saveImageVolume = True            # Flag to save all recon slices as one big file<br>
recon.saveSingleImages = False          # Flag to save recon results as individual images<br>
recon.printReconParameters = False      # Flag to print the recon parameters<br>
recon.displayImagePictures = False      # Flag to display the recon results as .png images<br>
recon.saveImagePictureFiles = False     # Flag to save the recon results as .png images<br>
recon.displayImagePictureAxes = False   # Flag to display the axes on the .png images<br>
recon.displayImagePictureTitles = False # Flag to display the titles on the .png images<br>
```

**How to run recon in python:**
Here is an example Python script to run the reconstruction, assuming the desired sinogram file “{ct.resultxName}.prep” is already in the same folder. The “{ct.resultxName}.prep” file should contain binary float32 data in little endian format with dimensions [number of views, number of detector rows, number of detector columns]. Example configuration files can be downloaded from: https://github.com/xcist/example/tree/main/AAPM_datachallenge/simulation_scripts.<br>

```
import gecatsim as xc
from gecatsim.reconstruction.pyfiles import recon
# import cfg files
ct = xc.CatSim("AAPM_MAR_phantom",
                         "AAPM_MAR_protocol",
                         "AAPM_MAR_physics",
                         "AAPM_MAR_scanner",
                         "AAPM_MAR_recon")
ct.resultsName = "out"

# reconstruction
cfg = ct.get_current_cfg();
# so xcist knows we are doing recon
cfg.do_Recon = 1

# run recon
recon.recon(cfg)

```
## References:<br>
[1] Tang X et al 2006 "A three-dimensional-weighted cone beam filtered backprojection (CB-FBP) algorithm for image reconstruction in volumetric CT-helical scanning." Phys. Med. Biol. 51 855–74<br>
[2] Feldkamp L A, Davis L C and Kress J W 1984 "Practical cone-beam algorithm J. Opt. Soc. Am." A 1 612<br>
[3] Wang G, Ye Y and Yu H 2007 "Approximate and exact cone-beam reconstruction with standard and non-standard spiral scanning." Phys. Med. Biol. 52 R1–13 <br>
[4] Parker D 1982 "Optimal short scan convolution reconstruction for fanbeam CT" Med. Phys. 9 254–7<br>
[5] Wu, Mingye, et al. "Xcist—an open access x-ray/ct simulation toolkit." Physics in Medicine & Biology 67.19 (2022): 194002.<br>
[6] Tang, Xiangyang, et al. "A three-dimensional-weighted cone beam filtered backprojection (CB-FBP) algorithm for image reconstruction in volumetric CT—helical scanning." Physics in Medicine & Biology 51.4 (2006): 855.

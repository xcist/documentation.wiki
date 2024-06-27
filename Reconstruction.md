# UML Reconstruction

**Prerequisites:**
Install XCIST using pip install gecatsim.

****How the recon code works:****
The XCIST reconstruction code utilizes the FDK-type algorithm and supports both axial and helical scan modes. Implemented in C/C++ for enhanced performance, it can be accessed via a Python interface. In axial reconstruction, a ramp filter is applied first, followed by back projection. For helical reconstruction, the process involves fan-to-parallel rebinning of the sinogram data, followed by ramp filtering and then back projection. For further details, please refer to references shown below [1,2].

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
**References:** <br>
[1] Wu, Mingye, et al. "Xcist—an open access x-ray/ct simulation toolkit." Physics in Medicine & Biology 67.19 (2022): 194002.<br>
[2] Tang, Xiangyang, et al. "A three-dimensional-weighted cone beam filtered backprojection (CB-FBP) algorithm for image reconstruction in volumetric CT—helical scanning." Physics in Medicine & Biology 51.4 (2006): 855.

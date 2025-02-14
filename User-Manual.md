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

The following describe the different subsystem models in more detail:
#### Conventions and architecture
* [Units and conventions](https://github.com/xcist/documentation/wiki/Units-and-Conventions): describes the simulator's coordinate system and how data is stored.
* [Simulation Models and Software Architecture](https://github.com/xcist/documentation/wiki/Simulation-Models-and-Software-Architecture): defines the simulator model and software architecture.

#### Databases
* [Material files](https://github.com/xcist/documentation/wiki/Materials)
* [Phantom files](https://github.com/xcist/documentation/wiki/Phantom-files)
* [Spectrum files](https://github.com/xcist/main/tree/master/gecatsim/spectrum)

#### X-ray source and filtration
* [X-ray source and focal spot](https://github.com/xcist/documentation/wiki/X-ray-source-and-focal-spot)
* [Spectrum](https://github.com/xcist/documentation/wiki/Spectrum)
* [Bowtie and flat filters](https://github.com/xcist/documentation/wiki/Bowtie-and-flat-filters)
#### X-ray Transportation
* [Phantoms and projectors](https://github.com/xcist/documentation/wiki/Phantoms-and-projectors)
* [Sampling](https://github.com/xcist/documentation/wiki/Sampling)
* [Scatter](https://github.com/xcist/documentation/wiki/Scatter) (convolution model)
#### Detector and Detection
* [Detector and detector modules](https://github.com/xcist/documentation/wiki/Detector-and-detector-modules)
* [Detection Process](https://github.com/xcist/documentation/wiki/Detection-Process)
#### CT System
* [Gantry geometry](https://github.com/xcist/documentation/wiki/Gantry-geometry)
* [Scan protocol](https://github.com/xcist/documentation/wiki/Scan-protocol)
#### Data Processing
* [Prep](https://github.com/xcist/documentation/wiki/Prep)
* [Reconstruction](https://github.com/xcist/documentation/wiki/Reconstruction)
#### Dose Estimation
* [Dose Reconstruction](https://github.com/xcist/documentation/wiki/Dose-Reconstruction)

<br>


[Back to Main menu](https://github.com/xcist/documentation/wiki)
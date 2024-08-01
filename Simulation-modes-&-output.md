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

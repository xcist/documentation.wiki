## Welcome to the XCIST Wiki!
* [Acknowledgements](https://github.com/xcist/documentation/wiki#Acknowledgements)
* [The software license](https://github.com/xcist/code/blob/master/LICENSE)
* [What is XCIST ? What is CatSim ?](https://github.com/xcist/documentation/wiki#what-is-xcist--what-is-catsim-)
* [Software release note](Release-Note)
* [How to install CatSim](https://github.com/xcist/documentation/wiki#how-to-install-catsim)
* [How to run a simulation](https://github.com/xcist/documentation/wiki#how-to-run-a-simulation)
* [About us](https://xcist.github.io/documentation/Developers.html)
* [Publications and citing](https://xcist.github.io/documentation/Publications-about-XCIST-and-citing-XCIST.html)

***

## Acknowledgements
The X-ray-based cancer imaging simulation toolkit (XCIST) project is supported by the National Cancer Institute of the National Institutes of Health under Award Number U01CA231860 (ITCR grant).

This toolkit includes software developed by Members of the Geant4 Collaboration ( http://cern.ch/geant4 ). Specifically it builds on the X-ray attenuation cross-sections produced by Geant4.

## What is XCIST ? What is CatSim ?
The open-source XCIST project for X-ray-based cancer imaging aims to develop a simulation tool (CatSim) for accurate simulation of the X-ray and CT imaging process, including state-of-the-art CT reconstruction algorithms, detailed and realistic digital representations of patients (“phantoms”) with and without realistic tumors, and a dose estimation tool.

The simulation software contained within XCIST is a new, Python version of CatSim. CatSim stands for “computer assisted tomography simulator”. CatSim is software for simulating X-ray projections, including those for computed tomography (CT). CatSim is a simple customizable set of functions that incorporates many of the physical phenomena underlying X-ray projection formation. Its flexibility allows the user to define new features and components, resulting in an improvement and enlargement of its main purposes.
The reconstruction software is developed by Dr. Hengyong Yu and team (University of Massachusetts Lowell).
The realistic antropomorphic xCAT phantoms and tumor models are developed by Dr. Paul Segars and team (Duke University).
The flat-panel-based imaging system models are developed by Dr. Web Stayman and team (Johns Hopkins University)

XCIST represents an important first step toward the creation of a virtual platform from which to conduct imaging trials efficiently and realistically, accelerating development and clinical translation of new cancer imaging technologies. As a foundation, XCIST is designed to incorporate fundamental capabilities that apply to all X-ray-based modalities and includes key models to allow researchers to immediately begin simulating X-ray/CT images. It will also enable researchers to develop their own models of CT, X-ray and mammographic systems utilizing the underlying capabilities of XCIST.

## How to install CatSim
### Download the executable version

You can download the software as a zip file from [here](https://github.com/xcist/CatSim/archive/master.zip), including an executable file and configuration files. _(Supported OS: Windows 7 and Windows 10 64-bit.)_ After downloading, extract the Zip file to a location of your choice - directly under C:\ might be easiest. Please rename the top-level extracted folder to simply CatSim (it might be named CatSim-master, or CatSim-master (1), or the like). For information about running the executable, see [Tips and tricks: Running the Windows executable](Running-the-Windows-executable)

### Download the Python code
You can download the software as Python code and associated data files, via git. _(Supported OS: Windows 7 and Windows 10 64-bit; Linux 64-bit)._

If you're familiar with git, use:
```
git clone https://github.com/xcist/CatSim.git
```

If you're unfamiliar with git, you might find the [GitHub Desktop](Installing-GitHub-Desktop-for-Windows) helpful.

#### Python setup _(not required if you only use the executable version)_

**Minimum needs:** A Python 3 distribution, such as Miniconda, download from [here](https://docs.conda.io/en/latest/miniconda.html).
_Additional Python libraries will be installed with CatSim (next step)._

**Advanced:** A Python development environment, such as PyCharm, download from [here](https://www.jetbrains.com/pycharm/).

#### CatSim installation _(not required if you only use the executable version)_

In a Python command window, navigate to the CatSim directory and type:
```
pip install .
```
If you don't have administrator rights on the account, you can try:
```
pip install . --user
```

## How to run a simulation
You will need a top-level Python script that specifies your simulation experiment. In the following examples, the file is named my_experiment.py. (You can create multiple uniquely-named scripts and invoke them as below). For more details, please see:
* [Define a simulation experiment](https://github.com/xcist/documentation/wiki/Define-a-simulation-experiment)
* [Configuration parameter definitions](https://github.com/xcist/documentation/wiki/Configuration-parameter-definitions)

To run the experiment using the CatSim executable (on Windows only), see [Tips and tricks: Running the Windows executable](Running-the-Windows-executable).

To run the experiment using the installed Python version of CatSim, type (in a Python command window):
```
Python my_experiment.py
```

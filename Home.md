## Welcome to the XCIST wiki!
* [What XCIST is, what CatSim is](https://github.com/xcist/documentation/wiki#what-xcist-is-what-catsim-is)
* [Software release note](Release-Note)
* [How to install CatSim](https://github.com/xcist/documentation/wiki#how-to-install-catsim)
* [How to run a CT simulation](https://github.com/xcist/documentation/wiki#how-to-run-a-ct-simulation)
* [The software license](https://github.com/xcist/code/blob/master/LICENSE)
* [About us](https://xcist.github.io/documentation/Developers.html)
* [Publications and citing](https://xcist.github.io/documentation/Publications-about-XCIST-and-citing-XCIST.htmlt)

***

## What XCIST is, what CatSim is
The X-ray-based cancer imaging simulation toolkit (XCIST) is an open-access X-ray/CT simulation environment. XCIST includes detailed and realistic digital representations of patients (“phantoms”) with and without realistic tumors, accurate simulation of the X-ray imaging process, state-of-the-art image reconstruction algorithms, and a dose estimation tool. 

A new, Python version of CatSim is the simulation software contained within XCIST. CatSim stands for “computer assisted tomography simulator”. CatSim is software for simulating x-ray projections, including those for computed tomography (CT). CatSim is a simple customizable set of functions that incorporates many of the physical phenomena underlying x-ray projection formation. Its flexibility allows the user to define new features and components, resulting in an improvement and enlargement of its main purposes.

XCIST represents an important first step toward the creation of a virtual platform from which to conduct imaging trials efficiently and realistically, accelerating development and clinical translation of new cancer imaging technologies. As a foundation, XCIST is designed to incorporate fundamental capabilities that apply to all X-ray-based modalities and includes key models to allow researchers to immediately begin simulating X-ray/CT images. It will also enable researchers to develop their own models of CT, X-ray and mammographic systems utilizing the underlying capabilities of XCIST.


## How to install CatSim
### Download CatSim

You can download the software as a zipped executable [zip file](https://github.com/xcist/code/archive/master.zip)

or you can download the software as Python code and associated data files, via git:
```
git clone https://github.com/xcist/code.git
```
   
**_You can skip the Python environment setup and CatSim installation if you only use the executable version._**

### Python environment setup _(not required if you only use the executable version)_

**Minimum needs:** A Python distribution, such as Anaconda; you can download the Anaconda individual free version [here](https://www.anaconda.com/products/individual).

**Advanced:** A Python development environment; installation guidance [here](https://github.com/xcist/documentation/wiki/Installing-Python).

### CatSim installation _(not required if you only use the executable version)_

Supported OS: Windows 7 and Windows 10 64-bit; Linux 64-bit.

In an Anaconda command window, navigate to the CatSim directory and type:
```
pip install .
```
If you don't have administrator rights on the account, you can try:
```
pip install . --user
```

## How to run a simulation
To run the executable, type (in a Windows command window):
```
WhatDoIType
```

Or to run the installed Python version, type (in a Python command window):
```
Python my_experiment.py
```

The file my_experiment.py defines the scans you want to simulate. It has two parts:
1. Specifying the configuration parameters that define the imaging system, scan protocols, phantom, and so forth.
2. Calling the functions that run the scan simulation.

For more details, please see:
* [Configuration parameter definitions](https://github.com/xcist/documentation/wiki/Configuration-parameter-definitions)
* [Define your experiment using a Python script](https://github.com/xcist/documentation/wiki/Define-a-simulation-experiment)

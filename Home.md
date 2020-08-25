## Welcome to the XCIST wiki!
* [What XCIST is, what CatSim is](https://github.com/xcist/documentation/wiki#what-xcist-is-what-catsim-is)
* [Software release note](Release-Note)
* [How to install CatSim](https://github.com/xcist/documentation/wiki#how-to-install-catsim)
* [How to run a CT simulation](https://github.com/xcist/documentation/wiki#how-to-run-a-ct-simulation)
* [The software license](https://github.com/xcist/documentation/wiki#the-software-license)
* [About us](https://github.com/xcist/documentation/wiki#about-us)
* [Contacts](https://github.com/xcist/documentation/wiki#contacts)
* [How to reference XCIST](https://github.com/xcist/documentation/wiki#how-to-reference-xcist)

***

## What XCIST is, what CatSim is
The X-ray-based Cancer Imaging Simulation Toolkit (XCIST) is an open-access X-ray/CT simulation environment. XCIST includes detailed and realistic digital representations of patients (“phantoms”) with and without realistic tumors, accurate simulation of the X-ray imaging process, state-of-the-art image reconstruction algorithms, and a dose estimation tool. 

CatSim is the simulation software under XCIST. It is the Python version of CatSim. CatSim stands for “Computer Assisted Tomography SIMulator”. CatSim is a software for simulating Computed Tomography (CT) projection images. It is a simple and, more importantly, customizable set of functions that incorporates many of the physical phenomena underlying CT image acquisition. Its flexibility allows the user to define new features and components, resulting in an improvement and enlargement of its main purposes.

XCIST represents an important first step toward the creation of a virtual platform from which to conduct imaging trials efficiently and realistically, accelerating development and clinical translation of new cancer imaging technologies. As a foundation, XCIST is designed to incorporate fundamental capabilities that apply to all X-ray based modalities and will include key models to allow researchers to immediately begin simulating X-ray/CT images. It will also enable researchers to develop their own models of CT, X-ray and mammographic systems utilizing the underlying capabilities of XCIST.


## How to install CatSim
### Download CatSim
You can download the software via git, or you can download the software as a [zip file](https://github.com/xcist/code/archive/master.zip) 
```
git clone https://github.com/xcist/code.git
```
   

_You can skip the Python environment setup and CatSim installation if you only use the executable version._
### Python Environment Setup
Minimum needs: Python Distribution, such as Anaconda, you can download Anaconda individual free version [here](https://www.anaconda.com/products/individual)

Advanced: Python development environment, installation refers [here](https://github.com/xcist/documentation/wiki/Installing-Python)

### CatSim Installation
Supported OS: Windows 7/10 64-bit, Linux 64-bit.

In Anaconda command window, navigate to the CatSim directory and typing:
```
pip install .
```
If you don't have administrator rights on the account, you can try:
```
pip install . --user
```

## How to run a CT simulation
The simulation software CatSim was developed on Python (3.0 and up), you can run the executable or in a Python command window, type
```
Python my_experiment.py
```

The file my_experiment.py defines the CT scans you want to simulate. It has two parts:
1. Souring the configuration parameters that define the CT system, scan protocols, phantom, and so forth.
2. Calling the functions that run the scan simulations.

For more details, please refer:
* [Configuration parameter definitions](https://github.com/xcist/documentation/wiki/Configuration-parameter-definitions)
* [Define your experiment using Python script](https://github.com/xcist/documentation/wiki/Define-a-simulation-experiment)

## The software license
??

## About us
PI: Bruno De Man, GE Research

Developers:
* Simulation software: Mingye Wu, Paul Fitzgerald, Brion Sarachan, GE Research
* Reconstruction software: Hengyong Yu, Yongshun Xu, UMass Lowell
* Digital phantom: Paul Segars, Ehsan Samei, Duke University
* Mammo model: Web Stayman, Johns Hopkins University


## Contacts
Bruno De Man, deman@ge.com


## How to reference XCIST
???
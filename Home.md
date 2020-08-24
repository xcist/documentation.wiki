## Welcome to the XCIST wiki!
* [What XCIST is](https://github.com/xcist/documentation/wiki#what-xcist-is)
* [Software release note](Release-Note)
* [How to install XCIST](https://github.com/xcist/documentation/wiki#how-to-install-xcist)
* [How to use XCIST](https://github.com/xcist/documentation/wiki#how-to-use-xcist)
* [How to run a simulation](https://github.com/xcist/documentation/wiki#how-to-run-a-simulation)
* [The software license](https://github.com/xcist/documentation/wiki#the-software-license)
* [About us](https://github.com/xcist/documentation/wiki#about-us)
* [Contacts](https://github.com/xcist/documentation/wiki#contacts)
* [How to reference XCIST](https://github.com/xcist/documentation/wiki#how-to-reference-xcist)

***

## What XCIST is
The X-ray-based Cancer Imaging Simulation Toolkit (XCIST) is an open-access X-ray/CT simulation environment. XCIST includes detailed and realistic digital representations of patients (“phantoms”) with and without realistic tumors, accurate simulation of the X-ray imaging process, state-of-the-art image reconstruction algorithms, and a dose estimation tool. Furthermore, XCIST is designed to be modular and supports collaborative development and straightforward extension. XCIST represents an important first step toward the creation of a virtual platform from which to conduct imaging trials efficiently and realistically, accelerating development and clinical translation of new cancer imaging technologies. As a foundation, XCIST is designed to incorporate fundamental capabilities that apply to all X-ray based modalities and will include key models to allow researchers to immediately begin simulating X-ray/CT images. It will also enable researchers to develop their own models of CT, X-ray and mammographic systems utilizing the underlying capabilities of XCIST.

## How to install XCIST
### Download XCIST
You can download the software via git:
```
git clone https://github.com/xcist/code.git
```
Or, you can download the software as a [zip file](https://github.com/xcist/code/archive/master.zip) 
### Python Environment
Anaconda Python Distribution,
Individual free version download: https://www.anaconda.com/products/individual

### Installation


Supported OS: Windows 64-bit, Linux 64-bit


## How to use XCIST
Run executable


## How to run a simulation
Define your experiment using Python script

```
cfg = source_cfg("../xcist/cfg/default.cfg")
ct = xc.CatSim(cfg)
ct.recon()
```

Run a CT simulation

```
xcist my.exp
```

Manage your simulation configuration



## The software license


## About us
PI

Developers



## Contacts



## How to reference XCIST


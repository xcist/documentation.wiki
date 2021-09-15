ImageJ is a widely-used image viewer. This page is intended for users who are unfamiliar with ImageJ, and to help all users understand the specifics related to XCIST images. ImageJ can be downloaded from [here](https://imagej.nih.gov/ij/download.html).

In XCIST, there are several types of image files:
- Input data files (e.g. some phantom-related files)
- Projections (the result of the simulation phase using CatSim)
- Reconstructed image files

## Input data files

### Phantom material density files

The phantoms are specified in each phantom's .json file. For example, see [CatSim_logo.density_1](https://github.com/xcist/CatSim/blob/master/catsim/data/phantom/CatSim_logo.density_1):

Here, two materials are specified (water & bone), which means that there are two material data files required to read the **relative** density of each material, at each voxel. (The _absolute_ density is specified in the material file.) The specified density files are therefore images, which must be of the data type and size specified later.

	"n_materials":2,
	"mat_name":[
		"water",
		"bone"
	],
	"volumefractionmap_filename":[
		"CatSim_logo.density_1",
		"CatSim_logo.density_2"
	],

The data type is "float", which in Python defaults to 32 bits.

	"volumefractionmap_datatype":[
		"float",
		"float"
	],


The (X, Y, Z) dimensions of the phantom are 512 x 512 x 1 pixels (the Z dimension is often called "slices"):

	"cols":[
		512,
		512
	],
	"rows":[
		512,
		512
	],
	"slices":[
		1,
		1


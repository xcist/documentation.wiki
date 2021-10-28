>For this phantom type, specify the following projector in your experiment-specific **Phantom\__DescriptiveLabel_.cfg** file:  
**phantom.callback = “Phantom_Voxelized”**

The following describes the file format for voxelized phantom files. For details about visualizing these using ImageJ, see
[Viewing image files using ImageJ](https://github.com/xcist/documentation/wiki/Viewing-XCIST-image-files-using-ImageJ).

### Voxelized phantom "material volume fraction" files (also called "density" files)

>Please forgive the potentially-confusing terminology here. Ultimately, we need the "relative density" that's present for each material in each phantom voxel. By this we mean the **absolute density** of each material (specified in the material files) multiplied by the **volume fraction** of each material (specified in the "density" files described below). We recognize that these "density" files don't represent densities, but rather material volume fractions. However, in the file names and the discussion below, we use "density" to be succinct. In the code, we use the variable name "volumefractionmap", to avoid confusion.

#### File format

Voxelized phantoms are comprised of one or more images for each material found in the phantom, where the voxel dimensions are variable for each image. Therefore, each image needs to be considered separately when viewing. At the highest level, the phantoms themselves are specified in each phantom's .json file. For example, see [CatSim_logo.json](https://github.com/xcist/CatSim/blob/master/catsim/data/phantom/CatSim_logo.json).

In that file, two materials are specified (water & bone), which means that there are two "density" files required to determine the _**relative**_ density of each material, at each voxel. (The _**absolute**_ density is specified in the material file.) The specified "density" files are therefore images, which must be of the data type and size specified later.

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

> Note that there are two data types given - the "density" files can have different data types.

The (NumRows, NumColumns, NumSlices) dimensions of the phantom are 512 x 512 x 1 voxels:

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

> Note that there are two values given for each parameter - the "density" files can have different dimensions, and different voxel sizes (below). So an argument is required for each "density" file.

The (X, Y, Z) size of each voxel is specified in millimeters (XCIST's standard spatial unit):

	"x_size":[
		0.429688,
		0.429688
	],
	"y_size":[
		0.429688,
		0.429688
	],
	"z_size":[
		42.9688,
		42.9688
	],

>Note that the phantom is 43 mm thick in the Z direction. Therefore, for one axial rotation on 64-slice scanners (~40-mm Z coverage per rotation), the phantom will produce identical images (except noise) for each slice.

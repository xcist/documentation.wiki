# ImageJ

ImageJ is a widely-used image viewer. This page is intended for users who are unfamiliar with ImageJ, and to help all users understand the specifics related to XCIST image files. ImageJ can be downloaded from [here](https://imagej.nih.gov/ij/download.html).

# XCIST's image files

In XCIST, there are several types of image files:
* [Input data files (e.g. some phantom-related files)](https://github.com/xcist/documentation/wiki/Viewing-XCIST-image-files-using-ImageJ/#Input-image-files)
* [Projections (the result of the simulation phase using CatSim)](https://github.com/xcist/documentation/wiki/Viewing-XCIST-image-files-using-ImageJ/#Projections)
* [Reconstructed image files (the result of the reconstruction phase)](https://github.com/xcist/documentation/wiki/Viewing-XCIST-image-files-using-ImageJ/#Reconstructed-images)

## Input image files

### Phantom files

The phantom used for a particular simulation is specified in Phantom.cfg. For example, see [Phantom.cfg](https://github.com/xcist/CatSim/blob/master/EXE/cfg/Phantom.cfg).

There are several different phantom types, including voxelized, analytic, polygonal, and NURBS. The latter three are specified in text files, and are not applicable to this discussion.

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

#### Viewing the file

In ImageJ,

1. Select File -> Import -> Raw, browse to one of the "density" files (location depends on your installation of XCIST, but they will be under CatSim\catsim\data\phantom), and click Open. For this example, we'll view **CatSim_logo.density_1**.

1. In the dialog box, enter the data (which you learned from the .json file above) as shown, and click OK.

![](https://github.com/xcist/documentation/blob/master/images/ImageJ_dialog_001.PNG)

1. You should see an image that looks like this:

![](https://github.com/xcist/documentation/blob/master/images/ImageJ_image_001.PNG)

>Note that the image is rotated and flipped - that's because CatSim's image file format (row, column) is different from ImageJ's expectation.

1. Select Image -> Transform -> Rotate 90 degrees Right.

1. Select Image -> Transform -> Flip Horizontally. The image should now look like this:

![](https://github.com/xcist/documentation/blob/master/images/ImageJ_image_002.PNG)

>Note: So that you can quickly do this rotate/flip when you load XCIST images, you can add shortcuts to ImageJ:
>
>Plugins -> Shortcuts -> Add Shortcut, Dropdown F1, Dropdown "Rotate 90 Degrees Right", OK.
>
>Plugins -> Shortcuts -> Add Shortcut, Dropdown F2, Dropdown "Flip Horizontally", OK.

1. Select File -> Import -> Raw, browse to CatSim_logo.density_2 (location depends on your installation of XCIST), and click Open.

1. In the dialog box, the same data should be there - click OK.

1. Press F1, then F2. You should see this image:

![](https://github.com/xcist/documentation/blob/master/images/ImageJ_image_003.PNG)

You have now viewed the phantom files for input to CatSim. If you ran the example simulation that uses these, you can now view the results.

## Output files

### Projections

#### File format

The output format depends on parameters that are specified in several configuration files (*.cfg). Four output files are produced by a typical scan:  *.offset, *.air, *.scan, and *.prep, where * is the resultsName specified in Protocol.cfg, example [here](https://github.com/xcist/CatSim/blob/master/EXE/cfg/Protocol.cfg).

*.offset and *.air are usually relatively simple, so we will focus on *.scan and *.prep. These files are "sinograms" - three-dimensional files of dimensions (NumRows, NumColumns, NumViews). *.scan files can have a very wide dynamic range, so they're generally difficult to visualize. *.prep files are usually "post-log", i.e., contain the log of the data from *.scan files. Therefore, they're easier to visualize.

Assuming that you've run the example simulation, you should find the output files in CatSim-master\catsim\data\phantom (below wherever you installed the code).

In [Scanner.cfg](https://github.com/xcist/CatSim/blob/master/EXE/cfg/Scanner.cfg), you can find the number of rows and columns:

    scanner.detectorColsPerMod = 1                            # number of detector columns per module
    scanner.detectorRowsPerMod = 16                           # number of detector rows per module
    scanner.detectorColSize = 1.0                             # detector column pitch or size (in mm)
    scanner.detectorRowSize = 1.0                             # detector row pitch or size (in mm)
    scanner.detectorColCount = 900                            # total number of detector columns
    scanner.detectorRowCount = scanner.detectorRowsPerMod     # total number of detector rows

In [Protocol.cfg](https://github.com/xcist/CatSim/blob/master/EXE/cfg/Protocol.cfg), you can find the number of views per rotation, and the total number of views (which implies number of rotations):

    protocol.viewsPerRotation = 100		              # total numbers of view per rotation
    protocol.viewCount = 100                                  # total number of views in scan

So for this example, the file dimensions (NumRows, NumColumns, NumViews) = (16, 900, 100).

#### Viewing the file

In ImageJ,

1. Select File -> Import -> Raw, browse to the *.prep file (location depends on your installation of XCIST, but it will be under CatSim\catsim\data\phantom), and click Open. For this example, we'll view simulation_test.prep.

1. In the dialog box, enter the data (which you learned from the .json file above) as shown [here](https://github.com/xcist/documentation/blob/master/images/ImageJ_dialog_001.PNG), and click OK.

1. You should see an image that looks like [this](https://github.com/xcist/documentation/blob/master/images/ImageJ_image_001.PNG). Note that the image is rotated and flipped - that's because CatSim's image file format (row, column) is different from ImageJ's expectation.

1. Select Image -> Transform -> Rotate 90 degrees Right.

1. Select Image -> Transform -> Flip Horizontally. The image should now look like [this](https://github.com/xcist/documentation/blob/master/images/ImageJ_image_002.PNG).

>Note: So that you can quickly do this rotate/flip when you load XCIST images, you can add shortcuts to ImageJ:
>
>Plugins -> Shortcuts -> Add Shortcut, Dropdown F1, Dropdown "Rotate 90 Degrees Right", OK.
>
>Plugins -> Shortcuts -> Add Shortcut, Dropdown F2, Dropdown "Flip Horizontally", OK.

1. Select File -> Import -> Raw, browse to CatSim_logo.density_2 (location depends on your installation of XCIST), and click Open.

1. In the dialog box, the same data should be there - click OK.

1. Press F1, then F2. You should see [this image](https://github.com/xcist/documentation/blob/master/images/ImageJ_image_003.PNG).

You have now viewed the phantom files for input to CatSim. If you ran the example simulation that uses these, you can now view the results.



### Reconstructed images

#### File format

#### Viewing the file






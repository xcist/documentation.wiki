Bowtie filters are specified by the thickness (in cm) of Al, graphite, Cu, and Ti, as a function of alpha (the fan-angle of a detector column relative to the center channels).<br>

<code>cfg.bowtie_filename = '<i>BowtieFilename</i>';</code><br>


specifies the file that defines the bowtie.<br>

Bowtie definition files are text files located in the directory bowtie. Each file contains one row for each alpha, and each row contains 5 numbers: alpha, Al thickness (cm), graphite thickness (cm), Cu thickness (cm), and Ti thickness (mm). <code>VCTlarge.txt</code> and <code>VCTsmall.txt</code> represent approximations of the GE LightSpeed bowtie filters. If no bowtie is needed, specify <code>none.txt</code>.<br>

<code>cfg.callback_bowtie = 'Bowtie';</code><br>

specifies the function that gets the bowtie definition from <i>BowtieFilename</i> and converts into the format desired by CatSim. <code>GetBowtie</code> does not support variations in z such as the Heel effect.<br>

<code>cfg.enable_dynamic_bowtie</code> is a flag that enables dynamic bowties.<br>

For most accurate results, the “VCT” bowties should be used. The older bowtie files (<code>bodybow.txt</code>, <code>headbow.txt</code>, and <code>none.txt</code>) have been moved to the <code>obsolete/bowtie</code> directory. If you would like to use these files, (e.g. for compatibility with older experiments) you will need to revise your configuration file to point to the <code>obsolete/bowtie</code> directory. Please <u>do not</u> move them into another bowtie directory in your local copy of CatSim, because then if you inadvertently <code>svn</code> commit these back into the CatSim code repository, they will be in the wrong place.<br>

Note: The bowtie file does <b>not</b> specify a “solid model” of the bowtie – it specifies the <i>path</i> length through the different materials of a bowtie. The only bowtie files implemented are for the LightSpeed VCT. For the 750HD, the bowtie is the same physical design, but it’s located at a slightly different position with respect to the source focal spot. Therefore, the bowtie files for the 750HD would have to be different, but they have not been updated to reflect this change.<br>

Flat filters can also be placed between the source and the subject. <code>cfg.flat_filters</code> can specify a series of materials and thicknesses to define flat pre-patient filters. The material of the filter has to correspond to material files in materials/. See the Materials section of the Wiki. For example:<br>

```
cfg.callback_filtration = 'Filter_Flat';
cfg.flat_filters = {'al' 1.5 'cu' 0.075};
```
<br>
specifies a filter stack of 1.5 mm aluminum and 75 microns of copper.<br>
<br>
Note: CatSim applies a cosine factor to compute the path length through these filters across alpha (in-plane angle). Because the filters are flat, there is no dependence on the filter position with respect to the source focal spot. CatSim does <b>not</b> apply a cosine factor across gamma (angle in the cone beam (z) direction), unless the spectrum is also defined as a function of cone angle, in which case a cosine factor in the gamma direction is also applied.

<br>

<br>

[Back to Main menu](https://github.com/xcist/documentation/wiki)
# Detector and detector modules

The detector is defined by a callback function. In principle, there can be multiple callback functions available, each with its own features and configuration variables. In practice, there is currently only one released callback function, which is specified by the following line in CatSim’s configuration file.<br>

<code>cfg.callback_detector = 'Detector_ThirdgenCurved';</code><br>

This computes the entire detector structure, including the module definitions, module coordinates, cell coordinates, sample coordinates and weights. This routine uses the parameters discussed below.

## Third generation/Curved CT detector
The detector is built as a set of planar detector modules, which can but do not have to represent actual (manufactured) detector modules. These modules are arranged side by side in an arc such that columns in the detector modules are parallel, and rows in the detector modules form a piecewise linear arc. The radius of the arc (in mm), from the nominal center of the source to the center of each detector module, is given by<br>

<code>cfg.sdd = <i>Source-to-Detector Distance</i>;</code><br>

Only one row of modules is permitted (i.e. modules can be replicated laterally – in the row direction – but not longitudinally). The number of modules in the detector, i.e. replicates in the row direction,  is specified by<br>

<code>cfg.n_modules = <i>number of detector modules</i>;</code><br>

There will be typically only one module type, but many modules. However, it is possible to model a planar detector by specifying a single module. One disadvantage to this is that some of the projectors are multi-threaded. This is accomplished by distributing the projection task on a per-module basis. Therefore, the performance improvement of multi-threading would not be realized if a single detector module were specified.<br>

The numbers of columns and rows per module are specified by<br>

<code>cfg.cols_per_mod = <i>number of columns per module</i>;</code><br>
<code>cfg.rows_per_mod = <i>number of rows per module</i>;</code><br>

The total number of rows in the detector is given by <br>
<code>cfg.row_count = cfg.rows_per_mod;</code><br>

The total number of columns in the detector (sum for all modules) is given by <br>
<code>cfg.col_count = <i>number of detector columns</i>;</code><br>

If this is specified as a constant that is less than <code>cfg.cols_per_mod*cfg.n_modules</code>, then the size of the “edge” modules is reduced accordingly.<br>

The total number of cells in the detector (sum for all modules) is given by <br>
<code>cfg.total_n_cells = cfg.col_count*cfg.row_count; </code><br>

The detector column size and row size, or the u and v dimensions of a single detector cell (in mm) are specified by<br>
<code>cfg.col_size = <i>detector pixel u dimension (mm)</i>; </code><br>
<code>cfg.row_size = <i>detector pixel v dimension (mm)</i>; </code><br>

The detector fill fraction is specified by<br>
<code>cfg.col_fillfraction = <i>detector pixel fill fraction in u direction</i>; </code><br>
<code>cfg.row_fillfraction = <i>detector pixel fill fraction in v direction</i>; </code><br>

This models the fact that there is a small dead zone between detector columns and rows respectively. A fill fraction of 1.0 means that the detector has no dead space. A fill fraction of 0.0 means that the detector is completely inactive.<br>

Note: In order to take full advantage of the focal spot and detector models, and correctly model spatial resolution, appropriate oversampling must be utilized. See section 23: Sampling.<br>

The number of samples to use per detector cell in the column and row direction is specified by<br>
<code>cfg.col_oversample = <i>detector pixel oversampling in u direction</i>; </code><br>
<code>cfg.row_oversample = <i>detector pixel oversampling in v direction</i>; </code><br>

The sample locations are distributed uniformly inside the active area of the detector. Some additional samples are placed at the edge of the neighboring detector cells to model x-ray crosstalk. X-ray crosstalk (not including optical crosstalk) is specified by <br>
<code>cfg.col_crosstalk = <i>detector pixel crosstalk fraction in u direction</i>; </code><br>
<code>cfg.row_crosstalk = <i>detector pixel crosstalk fraction in v direction</i>; </code><br>

which is the fraction of the signal that is detected as cross-talk in neighboring detector columns/rows. For example 0.05 means that each column/row receives 5% of the x-rays from both neighboring columns/rows.<br>

If a CatSim user defines his own <code>detector_callback</code> routine, some additional parameters may be required.<br>

In the detector callback function, the detector is defined as a structure <code>det</code> containing the following fields: (see Detector definition figure below)

<table>
<tr>
<td><code>det.n_modules</code></td>
<td>number of detector modules</td>
</tr>

<tr>
<td><code>det.modtypes</code></td>
<td>vector of size [<code>det.n_modules</code>] specifying the module types; this is one-based in Matlab and will automatically be converted to zero-based when passing to C. So if all modules are of the same type, this should be an [<code>det.n_modules</code>] array of all ones.</td>
</tr>

<tr>
<td><code>det.modcoords</code></td>
<td>[<code>3 * det.n_modules</code>] array of module centers (x,y,z) in mm.</td></tr>


<tr>
<td><code>det.uvecs</code></td>
<td>[<code>3 * det.n_modules</code>] array of unit vectors defining a u-direction (x,y,z) for each module. The u-vector is typically perpendicular to the rotation axis.</td></tr>


<tr>
<td><code>det.vvecs</code></td>
<td>[<code>3 * det.n_modules</code>] array of unit vectors defining a v-direction (x,y,z) for each module. The v-vector is typically parallel to the rotation axis.</td></tr><br> 


<tr>
<td><code>det.total_n_cells</code></td>
<td>total number of detector cells, i.e., the sum of the number of cells in all modules.</td></tr>


<tr>
<td><code>det.n_moddefs</code></td>
<td>number of different module definitions; often this will be one, assuming all modules are of the same type. </td></tr>


<tr>
<td><code>det.n_cells</code></td>
<td>[<code>det.n_moddefs</code>] array with the number of cells in each module type</td></tr>


<tr>
<td><code>det.cellcoords</code></td>
<td>[<code>2 * max(n_cells) * det.n_moddefs</code>] array with the cell (u,v) coordinates for each module type. The cell coordinates are defined relative to the module center, along the u and v coordinates, in mm.</td></tr>


<tr>
<td><code>det.n_samples</code></td>
<td>[<code>det.n_moddefs</code>] vector with the number of samples per cell.</td></tr>


<tr>
<td><code>det.samplecoords</code></td>
<td>[<code>2 x max(det.n_samples) * det.n_moddefs</code>] array of sample centers for each module type. All cells in a module type have the same sampling pattern. The sample coordinates are defined relative to the cell centers, along the u and v coordinates, and in mm. The samples may include x-ray crosstalk samples in neighboring cells.</td></tr>


<tr>
<td><code>det.weights</code></td>
<td>[<code>max(det.n_samples) * det.n_moddefs</code>] array of relative sample weights for each module type. The weights have to sum up to one!</td></tr>


<tr>
<td><code>det.activearea</code></td>
<td>[<code>det.n_moddefs</code>] array of the cell active area for a given module type. </td></tr>


<tr>
<td><code>det.width</code></td>
<td>[<code>det.n_moddefs</code>] array of module widths. This serves as bounding box for all cell samples.</td></tr>


<tr>
<td><code>det.height</code></td>
<td>[<code>det.n_moddefs</code>] array of module heights. This serves as bounding box for all cell samples.</td>
</tr>
</table>


<p align="center" width=100%>
<img width=100% src="https://github.com/xcist/documentation/blob/master/images/CatSim_Manual_Figure_15.png"><br>
<b>Detector definition</b>
</p>



## Pack-Module structure and Multi-Z-Module <br>

Pack-Module structure and Multi-Z-Module are the new design of detector in Release 6.0. The detector is built as 2D arrays of modules, and a module is a 2D array of packs, a pack is a 2D array of cells, as shown in Figure 16, the detector is defined with 4 by 3 modules, the module is defined with 2 by 2 packs and the pack is defined with 3 by 3 cells.<br>

* Kerf size<br>
<ul>For each cell, the pitch size and kerf size are defined along both column and row direction. The kerf size is the width of the kerf between two cells, which is filled with reflector material, so that the active area (fill fraction) is defined.</ul><br>

* Pack gap and module gap<br>
<ul>Pack gap/module gap are the gaps between two packs or two modules along u/v vector. This module allows defining different pack/module gap values for all the gaps.</ul><br>

* Module rotation around u vector and position offset along w vector<br><br>


All the modules can have a rotation around u vector, and a position offset along w vector (w vector is the orthogonal vector of u and v vector). With that we can define the “chiclet” detector.<br>

<p align="center" width=90%>
<img width=100% src="https://github.com/xcist/documentation/blob/master/images/CatSim_Manual_Figure_16.png"><br>
<b>Figure 16: Detector defined with Pack-Module structure</b>
</p>

<br>


The <code>cfg</code> variables are:<br>

```
% DEFINE PACK
cfg.col_size = 1.0;		                    % Detector column size or x-pitch (mm)
cfg.row_size = 1.0;			            % Detector row size or z-pitch (mm)
cfg.col_cast = 0.1;			            % Reflector thickness at column direction (mm)
cfg.row_cast = 0.1;			            % Reflector thickness at raw direction (mm)
cfg.cols_per_pack = 8;			            % Number of detector columns per pack
cfg.rows_per_pack = 16;			            % Number of detector rows per pack

% DEFINE MODULE
cfg.col_packs_per_mod = 2;		            % Number of column packs per module
cfg.row_packs_per_mod = 2;		            % Number of row packs per module
cfg.col_pack_gap = 0;			            % Inter-pack gap at column direction (mm)
cfg.row_pack_gap = 0.12;		            % Inter-pack gap at row direction (mm) 

% DEFINE DETECTOR
cfg.mods_per_det_x = 52;                            % Number of modules per detector along X axis
cfg.mods_per_det_z = 8;			            % Number of modules per detector along Z axis
cfg.mod_gap_u = 0.;			            % Inter-module gap at column direction (mm)
cfg.mod_gap_v = 0.1;			            % Inter-module gap at column direction (mm)
cfg.col_offset = -4.25;			            % In-plane detector offset (in mm)
cfg.mod_offset_w = zeros(1,cfg.mods_per_det_z);	    % module position offset along w vector
cfg.mod_rotation_u = ones(1,cfg.mods_per_det_z)*0;  % module rotation around u vector
cfg.mod_row_offset = zeros(1,cfg.mods_per_det_x);   % module position offset along row direction

```

<br>

[Back to Main menu](https://github.com/xcist/documentation/wiki)
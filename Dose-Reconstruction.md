Dose Reconstruction is a new method for volumetrically reconstructing absorbed dose on a per-voxel basis, directly from the actual CT images.<br>

The interface of Dose Recon function is very similar as CatDose.<br>

The main function is <code>catdoserecon.m</code>:<br>
```
function [dosevol] = catdoserecon(configfilename, cfg, adjust, preadjust, silent)
```

The <code>cfg</code> variables are:
```
cfg.doserecon_n_voxel = cfg.recon_size;		  % size of the volume for dose recon
cfg.doserecon_xoffset = 0;			  % patient x offset from iso-center
cfg.doserecon_yoffset = 0; 			  % patient x offset from iso-center
cfg.doserecon_zoffset = 0; 			  % patient x offset from iso-center
cfg.doserecon_Mu_water = 0.2; 			  % effective Mu according to spectral cal
cfg.doserecon_Mu_bone = 0.75; 			  % effective Mu according to spectral cal
cfg.doserecon_do_convol = 0; 			  % do convolution or not (1/0)
cfg.doserecon_phantom_material = 'polyethylene';  % if phantom material is known ...
```

* How to use:<br>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;I. Generate the CT image. <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;II. Call <code>catdoserecon</code> function.<br>

For example, with catsim and catsimrecon:
```
catsim xxx.cfg;
catsimrecon xxx.cfg;
catdoserecon xxx.cfg;
```


<br>

[Back to Main menu](https://github.com/xcist/documentation/wiki)
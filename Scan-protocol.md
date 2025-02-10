The gantry rotation and table translation are defined by the gantry callback function:<br>
<code>cfg.callback_gantry = 'Gantry_Helical';</code><br>
The same function can be used to compute vibration, multi-source acquisitions, focal spot wobble, etc. The number of views per 360 degrees of rotation is defined by<br>
<code>cfg.views_per_rotation = <i>NumberOfViews</i>;</code><br>

The tube current (without mA modulation) is given by<br>
<code>cfg.mA = <i>XrayTubeCUrrent_mA</i>;</code>

The X-ray quantum noise can be disabled by setting<br>
<code>cfg.disable_xray_noise = <i>XrayNoiseDisableFlag</i>;</code>

The seed of the random generators can be set by<br>
<code>cfg.seed = [];</code>
or<br>
<code>cfg.seed = <i>SeedInteger</i>;</code><br>
If the seed is empty, every run has a different noise realization. If it is set to a particular (integer) value, the same random realization will be used every time.<br>

The mA modulation callback routine and level are set using<br>
<code>cfg.callback_mA_modulation = [];</code>
or<br>
<code>cfg.callback_mA_modulation = 'mA_modulation_sin';</code><br>
<code>cfg.mA_modulation = 0;</code><br>
If the callback function field is empty, no mA modulation is applied. Otherwise, a level of 0.0 means NO modulation and 1.0 means modulation between 0% and 200%.<br>

The gantry rotation speed is defined by<br>
<code>cfg.rotation_period = <i>GantryRotationPeriod_Seconds</i></code><br>

The initial time (in s, usually 0s), the initial table position (in mm) and the initial rotation angle (in degrees) of the simulation are defined by<br>
<code>cfg.start_time = <i>ScanStartTime</i>;</code><br>
<code>cfg.start_z = <i>ScanStartZ_Millimeters</i>;</code><br>
<code>cfg.start_angle = <i>ScanStartAngle_Degrees</i>;</code><br>

For example, if an object is positioned at -100mm, it will be at the center of the gantry for a table z-position of +100mm. The table speed (in mm/s) is defined along the positive z-axis by<br>
<code>cfg.table_speed = <i>TableSpeed_MillimetersPerSecond</i>;</code><br>
which is zero for axial acquisitions.<br>

The rotation direction is defined by<br>
<code>cfg.rotation_direction = <i>GantryRotationDirecton</i>;</code><br>
where 1 means counterclockwise and –1 means clockwise (as viewed from the back) of the gantry.<br>

The total scan length can be defined by the total number of views (always integer) or by the total number of rotations (can be non-integer):<br>
<code>cfg.total_n_views = 5*cfg.views_per_rotation;</code><br>
or<br>
<code>cfg.n_rotations = 5;</code><br>

The gantry tilt angle (in degrees) is defined by<br>
<code>cfg.tilt_angle = <i>GantryTiltAngle_Degrees</i>;</code><br>
The gantry is tilted around the x-axis: positive tilt angle means that for positive y, the mid-plane is tilted away in the negative z-direction (left-handed convention).<br>

It is possible to break up simulations into a number of sub-simulations by defining particular start and stop views:<br>
<code>cfg.start_view = <i>StartViewNumber</i>;</code><br>
<code>cfg.stop_view = <i>StopViewNumber</i>;</code><br>
Normally a simulation would start at view 1 and stop at view <code>cfg.total_n_views</code>.<br>

Air and offset scans typically consist of a single noise-free view (in simulations):<br>
<code>cfg.airscan_total_n_views = <i>AirScan_NumberOfViews</i>;</code><br>
<code>cfg.offsetscan_total_n_views = <i>OffsetScan_NumberOfViews</i>;</code><br>
except for multi-source simulations in which each source produces a different air flux at the detector.<br>

<br>

[Back to Main menu](https://github.com/xcist/documentation/wiki)
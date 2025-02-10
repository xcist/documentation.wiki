The following variables specify the detector performance.<br>

## Detection efficiency<br>

<table>

<tr>
<td><code>cfg.callback_detresponse</code></td>	
<td>callback for detector behavior.
</td>
</tr>

<tr>
<td><code>cfg.detector_prefilter</code></td>	
<td>series of materials and thicknesses to define pre-detector filtration.
</td>
</tr>

<tr>
<td><code>cfg.callback_dqe</code></td>	
<td>callback for DQE.
</td>
</tr>

<td><code>cfg.scintillator_material</code></td>	
<td>name of the scintillator material. Default: <code>cfg.scintillator_material = 'cesiumiodide';</code>
</td>
</tr>

<tr>
<td><code>cfg.scintillator_depth</code></td>	
<td>depth of the scintillator (mm). This impacts the detector efficiency. Use 1000 for 100% efficiency.</td>
</tr>

</table>

## Noise<br>

## Energy weighting<br>

## Lag<br>

<table>

<tr>
<td><code>cfg.callback_lag</code></td>
<td>computes lag. Default:<code>cfg.callback_lag='Detection_Lag';</code></td>
<tr>

<tr>
<td><code>cfg.lag_constant</code></td>	
<td>fraction of each view that is added to the next view due to lag, afterglow, or other memory effects. Use 0.0 to eliminate lag.
</td>
</tr>

<tr>
<td><code>cfg.lag_compute</code></td>	
<td>boolean that specifies whether or not to include lag in the simulations
</td>
</tr>

</table>

## Optical crosstalk<br>
<table>
<tr>

<td><code>cfg.col_crosstalk_opt</code></td>	
<td>fraction of the signal that is detected as optical cross-talk in neighboring detector columns. For example 0.05 means that each channel receives 5% of the x-rays from each of its neighboring channels. No longer used.
<tr>

<td><code>cfg.row_crosstalk_opt</code></td>	
<td>fraction of the signal that is detected as optical cross-talk in neighboring detector rows.

</tr>

</table>

## DAS

The following variables specify the DAS performance.<br>

<table>
<tr>
<td><code>cfg.callback_DAS</code></td>
<td>callback function for DAS.
</td>
</tr>

<tr>
<td><code>cfg.callback_DAS_air</code></td>
<td>callback function for DAS during air scans.
</td>
</tr>

<tr>
<td><code>cfg.callback_DAS_offset</code></td>
<td>callback function for DAS during offset scans.
</td>
</tr>

<tr>
<td><code>cfg.das_offset</code></td>
<td>offset for DAS.
</td>
</tr>

<tr>
<td><code>cfg.das_enoise</code></td>
<td>	sigma of the electronic noise (in number of electrons) ; 0 means no electronic noise.
</td>
</tr>

<tr>
<td><code>cfg.das_gain</code></td>
<td>number of electrons collected for each 1 keV X-ray detected.
</td>
</tr>

<tr>
<td><code>cfg.das_lsb</code></td>
<td>least significant bit. The DAS will quantize the output based on this number. Use 0 to eliminate quantization.
</td>
</tr>

<tr><td><code>cfg.das_minvalue</code></td>
<td>Minimum value to truncate the DAS output. Use 0 to enforce positive numbers. Use for example -1e12 to avoid truncation.
</td>
</tr>

</table>



<br>

[Back to Main menu](https://github.com/xcist/documentation/wiki)

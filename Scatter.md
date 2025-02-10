# Scatter (convolution model)

The routine to add scatter to the simulation is defined by <br>
```
cfg.callback_scatter = 'Scatter_ConvolutionModel';
```

If <code>cfg.callback_scatter</code> is empty (<code>[]</code>), no scatter will be simulated. <code>ScatterConvolutionModel</code> uses a simple sinogram-based scatter estimation and requires the following parameters :
```
cfg.scatter_level = 0.001;
cfg.scatter_smoothing = 10;
```

<code>cfg.scatter_level</code> is the scatter fraction relative to the airscan, i.e., scatter-to-air ratio (SAR), NOT scatter-to-primary ratio (SPR). Using 0.0 will eliminate scatter.<br>

SAR should be on the order of 0.001 or so. The reason it was not defined by SPR is that it was not completely obvious how to define the primary level.<br>

<code>cfg.grid_height</code> specifies the height of anti-scatter grid. This is only used for Monte Carlo reconstruction.

<br>

[Back to Main menu](https://github.com/xcist/documentation/wiki)
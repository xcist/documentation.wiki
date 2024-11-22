The output/results of CatSim are binary data in float32. <br>
cfg.resultsName defines the basename of the result files, which can be full path and name or just the name. <br>
The result files are:
> [basename].air - air scan data, dim: [Ebin, column, row, view_air] <br>
> [basename].offset - offset scan data (X-ray off), dim: [Ebin, column, row, view_offset] <br>
> [basename].scan - phantom scan data, dim: [Ebin, column, row, view] <br>
> [basename].prep - prep data, dim: [Ebin, column, row, view] <br>
> [basename]_512x512x4.raw - reconstructed image, dim: [recon.imageSize, recon.imageSize, recon.sliceCount], here is 512x512x4 <br>


where
> Ebin is the energy bin, for energy integration CT, it's 1. <br>
> Column and row are detector pixels in x and z direction. <br>
> View is the scan views, view_air and view_offset are 1 by default. <br>
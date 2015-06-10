###### Table of contents
[1. Overview](wiki/Home/#1-overview)  
[2. Requirements](wiki/Home/#2-requirements)  
[3. Installation](wiki/Home/#3-installation)  
[4. Transform Cuda](wiki/Home/#4-transform-cuda)  
[5. Extract PSF Planes](wiki/Home/#5-extract-psf-planes)  
[6. Deconvolve Cuda](wiki/Home/#6-deconvolve-cuda)  
[7. Deconvolve Cuda (Advanced)](wiki/Home/#7-deconvolve-cuda-advanced)  
[8. Deconvolve Cuda (Interactive)](wiki/Home/#8-deconvolve-cuda-interactive)  

# 1. Overview

The Cuda-based SPIM Reconstruction plugin uses CUDA for GPU-based multi-view deconvolution of SPIM data. The key idea is to process planes orthogonal to the rotation axis independantly, which reduces memory requirements, so that the entire deconvolution fits into GPU memory. This requires, that

* Multi-view data is registered.
* PSFs are available, also as planes orthogonal to the rotation axis.

This suite of plugins assumes that registration has been performed using Stephan Preibisch's Bead-based Registration Fiji plugin <http://fiji.sc/SPIM\_Bead\_Registration>. We then provide the tools to align the data, extract the PSF planes and deconvolve it. A typical workflow therefore looks like this:

1. Acquire multi-view data.
2. Register it using the Bead-based registration plugin.
3. Use the **Transform Cuda** plugin to apply the transformation matrices (see below).
4. Use the **Extract PSF Planes** plugin to extract PSF planes (see below).
5. Use the **Plane-wise deconvolve Cuda** plugin to do the deconvolution (see below).

There are 3 plugins for the actual deconvolution:

* **Plane-wise deconvolve Cuda** is the plugin which should normally be used to process the results of the 'Transform Cuda' plugin.
* **Plane-wise deconvolve Cuda (Advanced)** allows to specify all required files (e.g. input files, kernel files, etc) explicitly instead of inferring it from the output folder of 'Transform Cuda'.
* **Plane-wise deconvolve Cuda (Interactive)** allows to perform deconvolution interactively to estimate the number of iterations needed, by processing single planes and displaying the result immediately.



# 2. Requirements
* A 64-bit operating system (and Fiji version).
* A CUDA capable (i.e. Nvidia) graphics card.
* The newest drivers for your graphics card.



# 3. Installation
assuming the Fiji installation directory FIJI\_INSTALL\_DIR:


#### Windows
1. Create a folder FIJI\_INSTALL\_DIR\lib\win64
2. Unzip the contents of the zip file to a convenient location
3. Copy the DLLs to FIJI\_INSTALL\_DIR\lib\win64
4. Copy the jar files to FIJI\_INSTALL\_DIR\plugins
5. Restart Fiji


#### Mac OS X
1. Create a folder FIJI\_INSTALL\_DIR/lib/macosx
2. Unzip the contents of the zip file to a convenient location
3. Copy libNativeSPIMReconstruction.jnilib and libcufft.6.5.dylib to FIJI\_INSTALL\_DIR/lib/macosx
4. Copy the jar files to FIJI\_INSTALL\_DIR/plugins
5. Restart Fiji.


#### Linux
1. Create a folder FIJI\_INSTALL\_DIR/lib/linux64
2. Unzip the contents of the zip file to a convenient location
3. Copy libNativeSPIMReconstruction.so and libcufft.so.6.5 to FIJI\_INSTALL\_DIR/lib/linux64
4. Copy the jar files to FIJI\_INSTALL\_DIR/plugins
5. Restart Fiji.



# 4. Transform Cuda

[[images/TransformCuda.png|align=center]]

This plugin uses CUDA to apply the transformation matrices (obtained by the Bead-based registration plugin) to the original data. It creates an 'output' folder within the specified SPIM directory. In that folder, aligned data are saved in 16-bit raw format (Intel byte order), together with a file 'dims.txt' specifying width, height and depth of the output stacks. Also, a folder 'masks' within the output folder is created containing the weights needed for the deconvolution.

| Parameters            | Description |
------------------------|--------------
| SPIM directory        | The directory containing the SPIM data.
| offset x/y/z          | The offset of the cropping area (bounding box) in the x/y/z-dimension of the output image relative to the uncropped image. A value of 0 refers to the top-front-left corner of the bounding box surrounding all views. |
| size x/y/z            | The size of the cropping area (bounding box) in the x/y/z-dimension of the output image relative to the uncropped image. A value of 0 means no cropping.
| spacing x/y/z         | Pixel width/height/depth in the output image.
| Create weights        | Create weights which will determine how much every view contributes to the deconvolution.
| Reslice result        | Plane-wise deconvolution requires data to be stored on disk as planes orthogonal to the rotation axis. So if the rotation axis is the y-axis, for example, you need to use 'From top' here. If it's the x-axis, you'll need 'From right', otherwise no reslicing is needed.
| Device                | The Cuda device to compute on.




# 5. Extract PSF Planes

[[images/ExtractPSFPlanes.png|align=center]]

This plugin uses Stephan Preibisch's Multi-view deconvolution Fiji plugin to obtain the PSFs for each view and then extracts the middle plane. It creates an output folder called 'psfs' within the specified SPIM directory. In the PSF directory, it saves one PSF plane per view, in raw 32-bit format (Intel byte order), and a file called 'dims.txt' specifying the spatial extent (width and height) of the PSF planes.


| Parameters            | Description |
------------------------|--------------
| SPIM directory        | The directory containing the SPIM data. |
| Pattern of SPIM files | This is the same as for the Bead-based registration (see <http://fiji.sc/SPIM\_Bead\_Registration>) |
| Angles to process     | This is the same as for the Bead-based registration (see <http://fiji.sc/SPIM\_Bead\_Registration>) |
| Reslice result        | This should be set to the rotation axis of the multi-view data. E.g. if the rotation axis is the y-axis, the plugin will extract the middle plane along the y-axis for plane-wise deconvolution. |



# 6. Deconvolve Cuda

[[images/DeconvolveCuda.png|align=center]]

This plugin uses CUDA to deconvolve multi-view data plane-wise. It saves the result as raw 16-bit data. In contrast to the advanced version (see below), it searches itself for all files to be processed by scanning the folder structure of the SPIM directory. It requires that **Transform Cuda** has been executed before.

| Parameters            | Description |
------------------------|--------------
| SPIM Folder           | The directory containing the SPIM data.
| PSF Folder            | The directory containing the PSFs (i.e. the output folder of the **Extract PSF Planes** plugin).
| Iteration type        | The type of iteration. See <http://fiji.sc/Multi-View\_Deconvolution> for details.
| iterations            | The number of iterations to perform.




# 7. Deconvolve Cuda (Advanced)

[[images/DeconvolveCudaAdvanced.png|align=center]]

This plugin uses CUDA to deconvolve multi-view data plane-wise. It saves the result as raw 16-bit data. This is the 'advanced' version which allows to specify all required files explicitly.

| Parameters            | Description |
------------------------|--------------
| data view X           | The acquired data for each view, resliced and saved as planes orthogonal to the rotation axis, as raw unsigned 16-bit data (Intel byte order).
| weight view X         | The weights for each view, which define how much each view contributes to the deconvolution. Saved as a single plane in raw unsigned 16-bit format.
| kernel view X         | The kernel (PSF) for each view, as 32-bit raw data.
| output file           | The path to the output file. The output will be saved in raw unsigned 16-bit format.
| width                 | The width of the input data.
| height                | The height of the input data.
| depth                 | The depth of the input data.
| kernel width          | The width of the kernel.
| kernel height         | The height of the kernel.
| iteration type        | The type of iteration. See <http://fiji.sc/Multi-View\_Deconvolution> for details.
| iterations            | The number of iterations to perform.



# 8. Deconvolve Cuda (Interactive)

[[images/DeconvolveCudaInteractive_1.png|align=center]]

This plugin allows to perform deconvolution interactively to estimate the number of iterations needed, by processing single planes and displaying the result immediately.

| Parameters            | Description |
------------------------|--------------
| SPIM Folder           | The directory containing the SPIM data.
| PSF Folder            | The directory containing the PSFs (i.e. the output folder of the **Extract PSF Planes** plugin).
| Iteration type        | The type of iteration. See <http://fiji.sc/Multi-View\_Deconvolution> for details.

[[images/DeconvolveCudaInteractive.png|align=center]]

It then shows a preview image with a dialog that contains sliders for the current plane (which is processed and displayed) and the number of iterations. As the user moves these sliders, the deconvolution result gets immediately calculated and the preview image is updated.
In fact, the preview window displays a stack, whose first slice is the deconvolution result and whose other slides are the raw data from all used views.


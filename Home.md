<!-- # Welcome to the OPS wiki! 

This will be a placeholder to document various issues (e.g. compiler flags, build issues and other platform issues, etc.) for future reference. Currently this is not a well organised page/wiki and will simply be a place to note things down so we do not forget.

### 1. Compiling and Running OPS CloverLeaf OpenCL on the Xeon Phi

Need to link with -lintelocl 
Otherwise `clGetDeviceIDs()` in ops_opencl_rt_support.c will return `CL_DEVICE_NOT_FOUND`

### 2. NVCC and FMAs 

By default nvcc compiler generates fused-multiply-add (FMAs) instructions. This results in the OPS Cloverleaf CUDA versions to give slightly different results compared to Intel CPU (e.g Xeon Sandy bridge) results. Switching off FMAs with `--fmad false` solves this issue. But Performance on the GPU may be affected. The same issue occurs with the OpenCL version on the GPU.
-->


# Welcome to the OPS wiki! 

This will be a placeholder to document various issues (e.g. compiler flags, build issues and other platform issues, etc.) for future referance. Currently this is not a well organised page/wiki and will simply be a place to note things down so we do not forget.

### 1. Compiling and Running OPS CloverLeaf OpenCL on the Xeon Phi

Need to link with -lintelocl 
Otherwise `clGetDeviceIDs()` in ops_opencl_rt_support.c will return `CL_DEVICE_NOT_FOUND`


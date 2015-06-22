### CUDACORE

CUDACORE is a replaceble module that is responsible for wrapping all cuda-specific code. 

Main API entry point is ```RTCube``` struct. It represents single data cube stored on one GPU. To create ```RTCube``` user have to call ```InitCube``` function with parameters:

* ```cardMemoryPartToFill``` - float value between 0 and 1. It tells how much of currently free memory is filled with cube. For example value of 0.2 means, that 20% of currently free GPU memory will be allocated for cube

* ```dimensionsCount``` - number of cube dimensions

* ```dimensionsSizes``` - array of dimensions sizes

* ```measuresCount``` - number od measures

* ```blocks``` - number of blocks used in all kernels

* ```threads``` - number of threads used in all kernels

